# Rendering Domain

This page is the authoritative reference for the ZEngine rendering domain. Update it whenever a significant change lands in `develop`.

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

```
┌───────────────────────────────────────────────────────┐
│                    EngineContext                       │
│                                                       │
│  ECS::Scene   ActorManager   WorldTick                │
│       │                                               │
│       │ (bridge not yet wired — issue #604)           │
│       ▼                                               │
│  RenderScene::MeshInstance[]                          │
│       │                                               │
│       ▼                                               │
│  AppRenderPipeline                                    │
│       │  builds SubMeshAllocation[] + DrawIndirect    │
│       ▼                                               │
│  RenderResourceManager ◄── AssetRegistry callbacks   │
│       │  global VB / global IB / image slots         │
│       ▼                                               │
│  RenderGraph ── pass DAG ── VulkanDevice              │
└───────────────────────────────────────────────────────┘
```

**Key design rule:** Neither `AssetManager` nor `ECS` know about GPU resources directly. All GPU lifetime flows through `RenderResourceManager`.

---

## Thread Model

| Thread | Responsibilities |
|---|---|
| Main thread | Fixed-timestep ECS simulation, builds FramePacket, posts to render thread |
| Render thread | `AppRenderPipeline::BeginFrame` → `RRM::BeginFrame` → `FlushPendingUploads` → `RenderGraph::Execute` → present → `RRM::EndFrame` |
| Asset/import thread | `AssetManager::IngestMesh` / `IngestTextures` → pushes `PendingUpload` entries via `m_pending_mutex` |

`FlushPendingUploads` is the only point where GPU uploads happen. The asset thread never touches Vulkan directly.

---

## Per-Frame Flow

```
Main thread                          Render thread
──────────────────────────────────   ──────────────────────────────────
WorldTick::Tick (ECS)                Swapchain::AcquireNextImage
ActorManager::Tick                   RRM::BeginFrame(frame_index)
Scene::SnapshotTransforms              └─ FlushPendingUploads
Build FramePacket              ──►       └─ ResetGeometryBuffersInternal (if flagged)
                                         └─ BeginBatchUpload
                                         └─ DoUploadMesh × N  (all meshes)
                                         └─ EndBatchUpload     (1 GPU submission)
                                         └─ DoUploadTexture × M (per-texture)
                                   AppRenderPipeline::Tick (if InstancesDirty)
                                     └─ Rebuild SubMeshAllocation[]
                                     └─ Upload TransformSB + DrawDataSB
                                     └─ Upload VkDrawIndirectCommand[]
                                   RenderGraph::Execute
                                     └─ DepthPrePass
                                     └─ SkyboxPass
                                     └─ GridPass
                                     └─ GbufferPass
                                     └─ LightingPass
                                   Swapchain::Present
                                   RRM::EndFrame(frame_index)
                                     └─ Drain deferred deletions
```

---

## RenderResourceManager (RRM)

**File:** `ZEngine/ZEngine/Rendering/RenderResourceManager.h/.cpp`

Single authority over GPU buffer and image lifetime. Sits between the asset layer and the GPU layer.

### Responsibilities

| Area | What RRM does |
|---|---|
| Geometry | Owns `m_global_vertex_buf` (256 MB) and `m_global_index_buf` (256 MB); appends mesh data via `DoUploadMesh`; tracks byte cursors |
| Textures | Allocates VkImages; manages per-frame timeline semaphores for upload synchronisation |
| Pending queue | Thread-safe `m_pending[MAX_PENDING]` array drained in `FlushPendingUploads` |
| Deferred deletion | `DeferredFreeQueue` ensures GPU resources are not freed while in-flight frames still reference them |
| Hot-reload | `ScheduleSwap` stubs exist; not yet implemented |
| Fallback texture | `GetOrCreateFallbackTexture` writes a 4×4 (255, 20, 147) hot-pink PNG and uploads on first call |

### Key public API

```cpp
void         Initialize(VulkanDevice*, AssetRegistry*);
void         BeginFrame(uint32_t frame_index);   // flushes pending uploads
void         EndFrame(uint32_t frame_index);     // drains deferred deletions

BufferHandle UploadMesh(AssetHandle);            // enqueues; actual upload in BeginFrame
ImageHandle  UploadTexture(AssetHandle);         // enqueues; actual upload in BeginFrame

bool         GetMeshOffsets(BufferHandle, uint32_t& vtx_offset, uint32_t& idx_offset) const;
BufferHandle FindMeshBuffer(const uuids::uuid&) const;

const BufferView* GetGlobalVertexBuffer() const;
const BufferView* GetGlobalIndexBuffer()  const;

void RegisterBuiltinGeometry(const void* vtx_data, size_t vtx_bytes,
                              const uint32_t* idx_data, uint32_t idx_count,
                              uint32_t& out_vtx_offset, uint32_t& out_idx_offset);

void ResetGeometryBuffers();  // thread-safe; compacts global buffers on next BeginFrame
```

### Upload command buffer

RRM owns a dedicated upload command pool (`m_upload_pool`, `m_upload_cmd`, `m_upload_fence`) isolated from the swapchain timeline. This prevents geometry uploads from entering the swapchain semaphore chain.

In batch mode (`BeginBatchUpload` / `EndBatchUpload`) all `vkCmdCopyBuffer` calls are recorded into one command buffer and submitted in a single `vkQueueSubmit + vkWaitForFences`.

---

## Global Geometry Buffers

All scene geometry — including builtin passes — lives in two device-local packed buffers:

| Buffer | Size | Usage flags |
|---|---|---|
| `m_global_vertex_buf` | 256 MB | `STORAGE_BUFFER \| VERTEX_BUFFER \| TRANSFER_DST` |
| `m_global_index_buf` | 256 MB | `STORAGE_BUFFER \| INDEX_BUFFER \| TRANSFER_DST` |

### Layout (example after scene load)

```
m_global_vertex_buf  (256 MB)
  [0 .. skybox_end)      SkyboxPass  — 8 DrawVertex  (registered at Setup)
  [skybox_end .. grid_end)  GridPass — 4 DrawVertex  (registered at Setup)
  [grid_end .. cursor)   Scene mesh data — uploaded per asset by DoUploadMesh

m_global_index_buf   (256 MB)
  [0 .. skybox_idx_end)    36 uint32 (skybox cube)
  [skybox_idx_end .. grid_idx_end)   6 uint32 (grid quad)
  [grid_idx_end .. cursor)  Scene mesh indices
```

### DrawVertex format (8 floats = 32 bytes)

```
offset  0 : float x, y, z      (position)
offset 12 : float nx, ny, nz   (normal)
offset 24 : float u, v          (UV)
```

All passes use stride = 32 (`sizeof(float) * 8`). Passes that only need position (skybox, grid) zero out the unused fields.

### Cursor mechanics

- `m_vtx_cursor` and `m_idx_cursor` are append-only byte offsets.
- `MeshSlot { VtxOffset, IdxOffset, VtxCount, IdxCount }` stores element-count (not byte) offsets.
- `GetMeshOffsets(handle, vtx_out, idx_out)` returns element offsets for `DrawIndexed` calls.

### Compaction on scene reload

When `EditorScene::ExtractAsync` begins, it calls `RRM::ResetGeometryBuffers()` (atomic flag). On the next `BeginFrame`, `FlushPendingUploads` executes `ResetGeometryBuffersInternal()` before processing uploads:

1. `m_vtx_cursor = 0`, `m_idx_cursor = 0`
2. All `MeshSlot` entries cleared (Generation = 0 → old handles fail validation)
3. `m_uuid_to_buffer` map cleared (old `BufferHandle`s not reachable via `FindMeshBuffer`)
4. New scene meshes upload from offset 0 in a single batched submission

**Note:** Builtin geometry (skybox, grid) is registered at pass `Setup()` time, which runs before scene loads. Their offsets are stable for the lifetime of the pass; compaction does not affect them since `RegisterBuiltinGeometry` runs independently of `DoUploadMesh`.

---

## Render Graph and Passes

**Files:** `ZEngine/ZEngine/Rendering/Renderers/RendererPasses.h/.cpp`

The render graph is a DAG of `IRenderGraphCallbackPass` nodes. Each pass implements `Setup`, `Compile`, and `Execute`. The graph visits them in dependency order on the render thread.

### Pass summary

| Pass | Shader | Geometry source | Draw call |
|---|---|---|---|
| `DepthPrePass` | `depth_prepass_scene` | global VB/IB via `DrawIndirect` | `vkCmdDrawIndirect` |
| `SkyboxPass` | `skybox` | global VB/IB — 8 vertices, 36 indices | `DrawIndexed(36, 1, idx_off, vtx_off, 0)` |
| `GridPass` | `infinite_grid` | global VB/IB — 4 vertices, 6 indices | `DrawIndexed(6, 1, idx_off, vtx_off, 0)` |
| `GbufferPass` | `g_buffer` | global VB/IB via `DrawIndirect` | `vkCmdDrawIndirect` |
| `LightingPass` | `deferred_lighting` | full-screen triangle (no VB) | `Draw(3, 1, 0, 0)` |

### Scene passes (DepthPrePass, GbufferPass)

These use `vkCmdDrawIndirect` with a pre-built `VkDrawIndirectCommand[]` array uploaded into the per-frame `FrameHeap`. `AppRenderPipeline::Tick` rebuilds the array whenever `InstancesDirty` is set, from the `SubMeshAllocation[]` built by iterating `RenderScene::MeshInstance[]`.

### SkyboxPass

Enabled only when `EnvMapPath` is set. Disabled (`Execute` early-returns) when the env map texture is invalid.

### GridPass

Always draws. `GridPushConstantData` controls cell size, fade radius, line width, axis colours, and `GroundY` offset.

---

## Builtin Geometry

`SkyboxPass` and `GridPass` call `RRM::RegisterBuiltinGeometry` during `Setup()`, before any scene is loaded. Vertices are pre-padded to the 32-byte DrawVertex layout:

- **Skybox:** 8 vertices (unit cube), normals and UVs zeroed
- **Grid:** 4 vertices (flat quad ±1000 units at Y=0), up-normal (0,1,0), UVs mapped to XZ

The returned element offsets are stored as `m_vtx_offset` / `m_idx_offset` on the pass and passed directly to `DrawIndexed`.

---

## Scene Mesh Pipeline

```
Source file (.glb / .fbx)
    │
    ▼  ImportFile  (GltfImporter / AssimpImporter)
Cooked artifacts  (.zemesh  /  .zematerial  /  Assets/Textures/…)
    │
    ▼  EditorScene::ExtractAsync
AssetCodec::DeserializeMeshAssetFile  →  AssetMesh + AssetNodeHierarchy (CPU RAM)
    │
    ▼  AssetManager::IngestMesh
AssetRegistry::SetState(Loaded)  →  RRM::OnAssetReady  →  m_pending[]
    │
    ▼  RRM::FlushPendingUploads (render thread, next BeginFrame)
DoUploadMesh  →  AppendToGlobalBuffer (vtx + idx)  →  MeshSlot registered
    │
    ▼  AppRenderPipeline::Tick (when InstancesDirty)
GetMeshOffsets  →  SubMeshAllocation  →  VkDrawIndirectCommand  →  DrawIndirect
```

### SubMeshAllocation

Each submesh of each mesh instance produces one draw command:

```cpp
struct SubMeshAllocation {
    uint32_t VertexOffset;   // first DrawVertex element in global VB
    uint32_t IndexOffset;    // first uint32 element in global IB
    uint32_t VertexCount;
    uint32_t IndexCount;
    uint32_t InstanceCount;
    uint32_t TransformId;    // index into TransformSB
    uint32_t MaterialId;     // index into material descriptor (currently stale — issue #603)
};
```

---

## Material and Texture Pipeline

`.zematerial` files are JSON (nlohmann/json). Each file holds:
- Material UUID
- Per-slot texture VFS paths (albedo, emissive, normal, opacity, specular)
- Colour vectors (ambient, albedo, emissive, roughness, specular, factors)

On scene load, `EditorScene::ExtractAsync` processes materials **before** meshes so texture handles are available when mesh submeshes reference them.

`.zetextures` files are eliminated — texture paths are inline in `.zematerial`.

---

## Shutdown and Teardown

**File:** `ZEngine/ZEngine/Engine.cpp` — `Engine::Deinitialize()` + `Engine::Dispose()`

### Shutdown sequence

```
1.  Signal render loop to terminate
2.  Join render thread
3.  ECS::ActorManager::Shutdown() → ECS::Scene::Shutdown()
4.  RRM::Shutdown()                    — QueueWaitAll, destroy upload/transfer pools, free global buffers
5.  AssetManager::Shutdown()
6.  AppRenderPipeline::Shutdown()      — GraphicRenderer::Deinitialize() → RenderGraph::Dispose()
                                       — ImGUIRenderer::Deinitialize()   → RenderGraph::Dispose() + UIPass->Dispose()
7.  VFS::Shutdown()
8.  VulkanDevice::Deinitialize()       — QueueWaitAll, first PendingFree drain,
                                         SwapchainPtr->Dispose() (semaphores/fences),
                                         CommandBufferMgr::Deinitialize() (command pools),
                                         second PendingFree drain
9.  Window::Deinitialize()
10. VulkanDevice::Dispose()            — final PendingFree drain, GpuMem::Shutdown(), vkDestroyDevice
```

### Arena-allocation rule for Vulkan objects

All rendering objects (`CommandPool`, `Semaphore`, `Fence`, `FramebufferVNext`, `GraphicPipeline`, etc.) are arena-allocated via `ZPushStructCtorArgs`. Arena release frees raw memory pages — **C++ destructors are never called automatically**.

Every subsystem must therefore call destructors **explicitly** at shutdown for any object that owns a Vulkan handle. The pattern depends on whether the class uses direct or deferred destroy:

| Class | Destroy strategy | Reason |
|---|---|---|
| `CommandPool` | Direct — `vkDestroyCommandPool` in `~CommandPool()` | Always freed at GPU-idle points |
| `Semaphore` / `Fence` | Deferred — `Device->DeferFree()` in destructor | Can be signalled mid-frame; deferred ensures no in-flight use |
| `FramebufferVNext` | Direct — `vkDestroyFramebuffer` in `Dispose()` | Always called after `QueueWaitAll` or `vkDeviceWaitIdle` |
| `GraphicPipeline` | Direct — `vkDestroyPipeline[Layout]` in `Dispose()` | Same — only disposed at known GPU-idle points |

### DeferredFreeQueue

`VulkanDevice::PendingFree` is a 2048-slot circular buffer. Entries are stamped with `SwapchainPtr->RenderTimelineNextValue` and drained when `completed_value >= entry.TimelineValue`. Two drains happen in `Deinitialize()` — one before and one after `SwapchainPtr->Dispose()` — and a third safety drain fires in `Dispose()` just before `vkDestroyDevice`.

### RenderGraph::Resize framebuffer lifecycle

On window resize, each render graph node's `Framebuffer` is disposed (`node.Framebuffer->Dispose()`) **before** a new `FramebufferVNext` is created and stored. Skipping the dispose would leak one VkFramebuffer per pass per resize.

---

## Known Gaps and Open Issues

| Issue | Area | Description |
|---|---|---|
| [#603](https://github.com/JeanPhilippeKernel/RendererEngine/issues/603) | Rendering | `MaterialId` in `SubMeshAllocation` is populated but the shader does not yet sample the albedo texture; meshes render dark |
| [#604](https://github.com/JeanPhilippeKernel/RendererEngine/issues/604) | ECS bridge | `ECS::Scene::FillRenderableTransforms` exists but is never called; ECS `TransformComponent` changes do not propagate to `TransformSB` or `MeshInstance::Transform` |
| [#599](https://github.com/JeanPhilippeKernel/RendererEngine/issues/599) | Importer | Import options (scale, axis, normals) in the importer panel are cosmetic — not passed to `ImportFile` |
| [#600](https://github.com/JeanPhilippeKernel/RendererEngine/issues/600) | Importer | `GltfImporter`: `sources::URI` embedded textures silently skipped |
| [#601](https://github.com/JeanPhilippeKernel/RendererEngine/issues/601) | Importer | `ImportProgressCallback` never called; progress bar stays at 0% |
| [#606](https://github.com/JeanPhilippeKernel/RendererEngine/issues/606) | ECS | `WorldCommands` passed by reference to parallel-wave systems — non-thread-safe `Array::push()` |

### Planned but not started

- Draw call sorting by material (reduces descriptor set switches)
- GPU frustum culling via compute pre-pass (tracked in `draw-call-sorting.md`, `culling-system.md`)
- Hot-reload geometry swap (`RRM::ScheduleSwap` stub exists, not implemented)
- Texture batching in `FlushPendingUploads` (mesh uploads are batched; textures still per-upload)

### Recently fixed

| PR | Area | What was fixed |
|---|---|---|
| [#612](https://github.com/JeanPhilippeKernel/RendererEngine/pull/612) | Vulkan shutdown | All `vkDestroyDevice` validation errors eliminated — `CommandPool`, `Semaphore`, `Fence`, `FramebufferVNext`, and `GraphicPipeline` arena-allocated objects now have explicit teardown; `RenderGraph::Resize` framebuffer leak fixed |
| [#611](https://github.com/JeanPhilippeKernel/RendererEngine/pull/611) | Rendering | SkyboxPass/GridPass geometry migrated into RRM global buffers; mesh upload batching (N submissions → 1); geometry compaction on scene reload |
