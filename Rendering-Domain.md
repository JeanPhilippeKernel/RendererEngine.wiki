# Rendering Domain

Authoritative reference for the ZEngine rendering domain. Update it whenever a significant change lands in `develop`.

See also: [Engine Architecture](Engine-Architecture) · [Asset Manager](Asset-Manager) · [Memory Management](Memory-Management)

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Thread Model](#thread-model)
- [Per-Frame Flow](#per-frame-flow)
- [RenderResourceManager (RRM)](#renderresourcemanager-rrm)
- [Global Geometry Buffers](#global-geometry-buffers)
- [Render Graph and Passes](#render-graph-and-passes)
- [Builtin Geometry](#builtin-geometry)
- [Scene Mesh Pipeline](#scene-mesh-pipeline)
- [Material and Texture Pipeline](#material-and-texture-pipeline)
- [Shutdown and Teardown](#shutdown-and-teardown)
- [Known Gaps and Open Issues](#known-gaps-and-open-issues)

---

## Architecture Overview

```mermaid
flowchart TD
    ecs["ECS::Scene\nActorManager\nWorldTick"]
    bridge["ECS → Render bridge\nnot yet wired — issue #604"]
    rs["RenderScene::MeshInstance[]"]
    arp["AppRenderPipeline\nbuilds SubMeshAllocation[]\nVkDrawIndirectCommand[]"]
    rrm["RenderResourceManager\nglobal VB / global IB\nbindless TextureArray\nMatSB upload"]
    registry["AssetRegistry callbacks\nOnAssetReady → m_pending"]
    rg["RenderGraph\npass DAG"]
    dev["VulkanDevice\nVMA, command pools\nswapchain, semaphores"]

    ecs -->|bridge not wired| bridge -.-> rs
    rs --> arp
    arp --> rrm
    registry --> rrm
    rrm --> rg
    rg --> dev
```

**Key design rule:** Neither `AssetManager` nor `ECS` know about GPU resources directly. All GPU lifetime flows through `RenderResourceManager`.

---

## Thread Model

| Thread | Responsibilities |
|---|---|
| Main thread | Fixed-timestep ECS simulation, builds FramePacket, posts to render thread |
| Render thread | `BeginFrame` → `FlushPendingUploads` → `RenderGraph::Execute` → present → `EndFrame` |
| Asset/import thread | `AssetManager::IngestMesh` / `IngestTextures` → pushes `PendingUpload` via `m_pending_mutex` |

`FlushPendingUploads` is the only point where GPU uploads happen. The asset thread never touches Vulkan directly.

---

## Per-Frame Flow

```mermaid
sequenceDiagram
    participant Main as Main Thread
    participant Render as Render Thread

    Main->>Main: WorldTick::Tick (ECS)
    Main->>Main: ActorManager::Tick
    Main->>Main: Scene::SnapshotTransforms
    Main->>Render: Build FramePacket → Mailbox write

    Render->>Render: Swapchain::AcquireNextImage
    Render->>Render: RRM::BeginFrame(frame_index)
    Note over Render: FlushPendingUploads
    Render->>Render: ResetGeometryBuffersInternal (if scene reload)
    Render->>Render: BeginBatchUpload
    Render->>Render: DoUploadMesh × N — ONE GPU submission
    Render->>Render: EndBatchUpload
    Render->>Render: DoUploadTexture × M (per-texture timeline)

    Render->>Render: AppRenderPipeline::Tick (if InstancesDirty)
    Note over Render: Rebuild SubMeshAllocation[]
    Render->>Render: Upload TransformSB + DrawDataSB + DrawIndirect[]

    Render->>Render: RenderGraph::Execute
    Note over Render: DepthPrePass → SkyboxPass → GridPass → GbufferPass → LightingPass

    Render->>Render: ImGuiRenderer::Render
    Render->>Render: Swapchain::Present
    Render->>Render: RRM::EndFrame — drain DeferredFreeQueue
```

---

## RenderResourceManager (RRM)

**File:** `ZEngine/ZEngine/Rendering/RenderResourceManager.h/.cpp`

Single authority over GPU buffer and image lifetime.

### Responsibilities

```mermaid
graph LR
    geo["Geometry\nOwns global_vertex_buf (256 MB)\nglobal_index_buf (256 MB)\nappends via DoUploadMesh\ntracks byte cursors"]
    tex["Textures\nAllocates VkImages\nper-frame timeline semaphores\nbindless TextureArray"]
    pending["Pending queue\nthread-safe m_pending[256]\ndrained in FlushPendingUploads"]
    deferred["Deferred deletion\nDeferredFreeQueue (2048 slots)\nstamped with timeline value\ndrains when GPU completes"]
    fallback["Fallback texture\n4×4 hot-pink (255,20,147)\nGetOrCreateFallbackTexture()"]
```

### Upload command buffer

RRM owns a dedicated upload command pool (`m_upload_pool`, `m_upload_cmd`, `m_upload_fence`) isolated from the swapchain timeline. In batch mode all `vkCmdCopyBuffer` calls are recorded into one command buffer and submitted in a single `vkQueueSubmit + vkWaitForFences`.

---

## Global Geometry Buffers

All scene geometry lives in two device-local packed buffers:

| Buffer | Size | Usage flags |
|---|---|---|
| `m_global_vertex_buf` | 256 MB | `STORAGE_BUFFER \| VERTEX_BUFFER \| TRANSFER_DST` |
| `m_global_index_buf` | 256 MB | `STORAGE_BUFFER \| INDEX_BUFFER \| TRANSFER_DST` |

```mermaid
graph LR
    subgraph VB["global_vertex_buf (256 MB)"]
        SkyV["SkyboxPass\n8 DrawVertex\nregistered at Setup"]
        GridV["GridPass\n4 DrawVertex\nregistered at Setup"]
        SceneV["Scene mesh data\nDoUploadMesh per asset →"]
        CurV["vtx_cursor →"]
    end
    subgraph IB["global_index_buf (256 MB)"]
        SkyI["SkyboxPass\n36 uint32"]
        GridI["GridPass\n6 uint32"]
        SceneI["Scene mesh indices\nDoUploadMesh per asset →"]
        CurI["idx_cursor →"]
    end
```

**DrawVertex format (32 bytes):**
```
offset  0 : float x, y, z      (position)
offset 12 : float nx, ny, nz   (normal)
offset 24 : float u, v          (UV)
```

Passes that only need position (skybox, grid) zero out the unused fields. All passes use stride = 32 (`sizeof(float) * 8`).

### Compaction on scene reload

```mermaid
sequenceDiagram
    participant Editor as EditorScene::ExtractAsync
    participant RRM as RenderResourceManager
    participant GPU as GPU

    Editor->>RRM: ResetGeometryBuffers() — atomic flag
    Note over RRM: Next BeginFrame
    RRM->>RRM: ResetGeometryBuffersInternal()
    RRM->>RRM: vtx_cursor = 0, idx_cursor = 0
    RRM->>RRM: all MeshSlots cleared (Generation = 0)
    RRM->>RRM: uuid_to_buffer map cleared
    RRM->>GPU: new scene meshes upload from offset 0 (single batched submit)
```

Builtin geometry (skybox, grid) is registered at pass `Setup()` before any scene loads — their offsets are stable and unaffected by compaction.

---

## Render Graph and Passes

**Files:** `ZEngine/ZEngine/Rendering/Renderers/RendererPasses.h/.cpp`

```mermaid
flowchart LR
    DP["DepthPrePass\ndepth_prepass_scene shader\nDrawIndirect — all scene meshes\ndepth only"]
    SP["SkyboxPass\nskybox shader\nDrawIndexed(36)\nbuiltin cube"]
    GP["GridPass\ninfinite_grid shader\nDrawIndexed(6)\nbuiltin quad"]
    GBP["GbufferPass\ng_buffer shader\nDrawIndirect — all scene meshes\nfull G-buffer"]
    LP["LightingPass\ndeferred_lighting shader\nDraw(3)\nfull-screen triangle"]

    DP --> SP --> GP --> GBP --> LP
```

### Scene passes (DepthPrePass, GbufferPass)

Use `vkCmdDrawIndirect` with a pre-built `VkDrawIndirectCommand[]` array uploaded into the per-frame `FrameHeap`. `AppRenderPipeline::Tick` rebuilds the array whenever `InstancesDirty` is set.

---

## Builtin Geometry

`SkyboxPass` and `GridPass` call `RRM::RegisterBuiltinGeometry` during `Setup()`, before any scene is loaded. Vertices are pre-padded to the 32-byte DrawVertex layout:

- **Skybox:** 8 vertices (unit cube), normals and UVs zeroed
- **Grid:** 4 vertices (flat quad ±1000 units at Y=0), up-normal (0,1,0), UVs mapped to XZ

---

## Scene Mesh Pipeline

```mermaid
flowchart TD
    src["Source file\n.glb / .fbx"]
    cook["GltfImporter / AssimpImporter\n(ThreadPool via ImportCoordinator)\nCook → .zemesh + .zematerial + textures"]
    ingest["AssetManager::IngestMesh\nAssetManager::IngestTextures\nAssetManager::IngestMaterial"]
    setLoaded["AssetRegistry::SetState(Loaded)\n→ RRM::OnAssetReady → m_pending.push"]
    flush["RRM::FlushPendingUploads\n(render thread, next BeginFrame)\nDoUploadMesh → AppendToGlobalBuffer\nMeshSlot registered"]
    pipeline["AppRenderPipeline::Tick\n(when InstancesDirty)\nGetMeshOffsets → SubMeshAllocation\nVkDrawIndirectCommand → DrawIndirect"]

    src --> cook --> ingest --> setLoaded --> flush --> pipeline
```

### SubMeshAllocation

Each submesh of each mesh instance produces one draw command:

```cpp
struct SubMeshAllocation {
    uint32_t VertexOffset;    // first DrawVertex element in global VB
    uint32_t IndexOffset;     // first uint32 element in global IB
    uint32_t VertexCount;
    uint32_t IndexCount;
    uint32_t InstanceCount;
    uint32_t TransformId;     // index into TransformSB
    uint32_t MaterialId;      // index into GPUMeshMaterials / MatSB
};
```

---

## Material and Texture Pipeline

```mermaid
flowchart TD
    zematerial[".zematerial (JSON)\nMaterial UUID\nPer-slot texture VFS paths\nColour vectors"]
    ingestMat["AssetManager::IngestMaterial\nCopy colours → GPUMeshMaterials[slot]\ntex_handle per slot:\n  1. UUID lookup → TextureHandle.Index\n  2. path fallback → IngestTexture → upload"]
    gpuMat["GPUMeshMaterials[slot]\nMeshMaterial struct\nAlbedoMap = bindless index K\nor INVALID_MAP_HANDLE (0xFFFFFFFF)"]
    update["GraphicRenderer::DrawScene\nevery frame:\nRRM::UpdateBuffer(MaterialBuffer, GPUMeshMaterials)"]
    matSB["MatSB (set 0, binding 5)\nGPU storage buffer\nread by g_buffer.frag"]
    shader["g_buffer.frag\nmat = FetchMaterial(MaterialIdx)\nif mat.AlbedoMap < 0xFFFFFFFF:\n  sample TextureArray[mat.AlbedoMap]"]

    zematerial --> ingestMat --> gpuMat --> update --> matSB --> shader
```

`.zematerial` files are JSON (nlohmann/json). Texture paths are inline in `.zematerial` — `.zetextures` files are eliminated.

On scene load, `EditorScene::ExtractAsync` processes materials **before** meshes so texture handles are available when mesh submeshes reference them.

---

## Shutdown and Teardown

```mermaid
flowchart TD
    T1["Signal render loop to terminate"]
    T2["Join render thread\nNO GPU work after this"]
    T3["ECS::ActorManager::Shutdown\nECS::Scene::Shutdown"]
    T4["RRM::Shutdown\nQueueWaitAll\ndestroy upload/transfer pools\nfree global buffers"]
    T5["AssetManager::Shutdown"]
    T6["AppRenderPipeline::Shutdown\nRenderGraph::Dispose (pipelines, framebuffers)\nImGuiRenderer::Deinitialize"]
    T7["VFS::Shutdown"]
    T8["VulkanDevice::Deinitialize\nQueueWaitAll\n1st PendingFree drain\nSwapchainPtr→Dispose\nCommandBufferMgr::Deinit\n2nd PendingFree drain"]
    T9["Window::Deinitialize"]
    T10["VulkanDevice::Dispose\nfinal PendingFree drain\nGpuMem::Shutdown\nvkDestroyDevice"]

    T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7 --> T8 --> T9 --> T10
```

### Arena-allocation rule for Vulkan objects

All rendering objects are arena-allocated. Arena release frees raw memory pages without calling C++ destructors — every subsystem must call destructors **explicitly**.

| Class | Strategy | Reason |
|---|---|---|
| `CommandPool` | Direct — `vkDestroyCommandPool` in `~CommandPool()` | Always freed at GPU-idle |
| `Semaphore` / `Fence` | Deferred — `Device->DeferFree()` in destructor | Can be signalled mid-frame |
| `FramebufferVNext` | Direct — `vkDestroyFramebuffer` in `Dispose()` | Called after `QueueWaitAll` |
| `GraphicPipeline` | Direct — `vkDestroyPipeline[Layout]` in `Dispose()` | Same |

See [Memory Management — Arena-Allocated Vulkan Objects](Memory-Management#arena-allocated-vulkan-objects) for the full rules.

---

## Known Gaps and Open Issues

| Issue | Area | Description |
|---|---|---|
| [#604](https://github.com/JeanPhilippeKernel/RendererEngine/issues/604) | ECS bridge | `ECS::Scene::FillRenderableTransforms` exists but is never called; ECS `TransformComponent` changes do not propagate to `TransformSB` or `MeshInstance::Transform` |
| [#599](https://github.com/JeanPhilippeKernel/RendererEngine/issues/599) | Importer | Import options (scale, axis, normals) in the importer panel are cosmetic — not passed to `ImportFile` |
| [#600](https://github.com/JeanPhilippeKernel/RendererEngine/issues/600) | Importer | `GltfImporter`: `sources::URI` embedded textures silently skipped |
| [#601](https://github.com/JeanPhilippeKernel/RendererEngine/issues/601) | Importer | `ImportProgressCallback` never called; progress bar stays at 0% |

### Planned but not started

- Draw call sorting by material (reduces descriptor set switches)
- GPU frustum culling via compute pre-pass (`draw-call-sorting.md`, `culling-system.md`)
- Hot-reload geometry swap (`RRM::ScheduleSwap` stub exists)
- Texture batching in `FlushPendingUploads` (mesh uploads batched; textures still per-upload)

### Recently fixed

| PR | Area | What was fixed |
|---|---|---|
| [#634](https://github.com/JeanPhilippeKernel/RendererEngine/pull/634) | Material/texture | Material texture handles now bound to mesh submeshes at draw time; `IngestMaterial` self-heals missing texture handles via path fallback; `.zmesh` drag-drop loads associated `.zematerial` files |
| [#633](https://github.com/JeanPhilippeKernel/RendererEngine/pull/633) | Importer | GLB texture extraction fixed: `fastgltf::visitor` + `std::visit` dispatch failure replaced with explicit `std::get_if` chains; texture loop optimized (pre-resolved buffer ptrs, `fopen`/`fwrite`, no heap in hot path) |
| [#632](https://github.com/JeanPhilippeKernel/RendererEngine/pull/632) | Importer | Dangling path pointers in `AssetImporterUIComponent`; `.zematerial` routing to wrong directory; GltfImporter texture `dest_dir` dropped workspace; codec writes migrated to VFS atomic rename |
| [#612](https://github.com/JeanPhilippeKernel/RendererEngine/pull/612) | Vulkan shutdown | All `vkDestroyDevice` validation errors eliminated |
| [#611](https://github.com/JeanPhilippeKernel/RendererEngine/pull/611) | Rendering | SkyboxPass/GridPass geometry migrated into RRM global buffers; mesh upload batching (N submissions → 1); geometry compaction on scene reload |
