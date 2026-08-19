# ZEngine Roadmap

This page tracks milestones, what has shipped, and what comes next. For detailed technical status see [Engine Architecture](Engine-Architecture), [Rendering Domain](Rendering-Domain), and the [design documents](https://github.com/JeanPhilippeKernel/RendererEngine/tree/develop/ZEngine/docs).

---

## Milestone: First steps (0.4.0)

**Target:** 2026-09-30 · [GitHub milestone](https://github.com/JeanPhilippeKernel/RendererEngine/milestone/4)

This milestone establishes the editor foundation, the asset pipeline, and the rendering plumbing needed to build scene-authoring workflows. It includes all the architectural work required before higher-level features (physics, scripting, animation) can land safely.

### Shipped in 0.4.x

| Area | What shipped |
|---|---|
| **ECS** | Custom sparse-set ECS: generational entity handles, `ComponentStorage<T>`, `WorldTick` DAG scheduler, `ActorManager`, `WorldCommands` deferred mutations — replaced EnTT |
| **Memory** | 3 GB arena allocator, sub-arena budgets, scratch arena pair, `PaddedAtomic<T>`, `MemoryBudgetConfig`; `Array<T>` made move-only (copy deleted — unsafe with arena ownership); `ArrayView<T>` non-owning view; `HashMap`/`UnorderedHashMap` move-only value support (PR [#615](https://github.com/JeanPhilippeKernel/RendererEngine/pull/615), closes #534) |
| **VFS** | Full VFS stack (tickets 1–6): `VFSPath`, mount table, `VFSDiskBackend`, `VFSZipBackend`, `VFSScanner`, `VFSFileWatcher` (FSEvents / inotify / RDCW), `.meta` sidecars, `AssetRegistry` |
| **Asset pipeline** | `GltfImporter` (fastgltf), `AssimpImporter`, `EnvironmentMapImporter`; `ImportCoordinator` (priority queue, dependency graph); permanent cook to `.zemesh` + `.zematerial` (JSON); `.zetextures` eliminated |
| **Rendering** | Deferred rendering pipeline (depth pre-pass, G-buffer, lighting); global packed vertex/index buffers (256 MB each); batched mesh uploads (N submissions → 1); geometry compaction on scene reload; SkyboxPass + GridPass migrated to global buffers |
| **Editor UI** | Dark theme; dockable layout system (save/load `.zlayout`); content browser (VFS-backed, icons); three-state asset importer panel; status bar with panel toggles |
| **Engine** | Main + render thread split; `MainThreadScheduler` (lock-free MPSC); `ImportCoordinator::Tick()` per frame; `FixedTimestepAccumulator`; `FrameRateCap` |
| **Platform** | macOS Dock icon (`NSApplication`), Windows taskbar icon (PE resource via `.rc`), Linux window icon (GLFW); app icon badge design |
| **Stability** | Zero `vkDestroyDevice` validation errors on shutdown; `VFSFileWatcher` debounce; arena-allocated Vulkan object teardown pattern |
| **ECS** | 7 component headers: `MeshComponent`, `NameComponent`, `UUIDComponent`, `MaterialComponent`, `LightComponent`, `CameraComponent`, `RigidBodyComponent` (PR [#619](https://github.com/JeanPhilippeKernel/RendererEngine/pull/619)); `ActorTest.cpp` + duplicate-EntityID guard (PR [#620](https://github.com/JeanPhilippeKernel/RendererEngine/pull/620)); `WorldCommands` per-system staging buffers — eliminates parallel-wave data race (PR [#628](https://github.com/JeanPhilippeKernel/RendererEngine/pull/628), closes [#606](https://github.com/JeanPhilippeKernel/RendererEngine/issues/606)) |
| **VFS** | `VFSOpenFlags::Create` + `Truncate` for atomic-write protocol (PR [#621](https://github.com/JeanPhilippeKernel/RendererEngine/pull/621), closes [#607](https://github.com/JeanPhilippeKernel/RendererEngine/issues/607)) |
| **Swapchain** | `RecreationState` machine replaces `HasRecreationPending` bool — fixes resize hang on Linux/Mesa Intel; `vkDeviceWaitIdle` removed; `OnSwapchainResized` callback for synchronous render target resize (PR [#623](https://github.com/JeanPhilippeKernel/RendererEngine/pull/623), closes [#568](https://github.com/JeanPhilippeKernel/RendererEngine/issues/568)) |
| **CrashHandler** | Signal handler no longer clobbers `OnCrash` message when `backtrace()` triggers SIGSEGV in Release builds; `SignalOrException` copied into struct buffer (PR [#624](https://github.com/JeanPhilippeKernel/RendererEngine/pull/624), [#625](https://github.com/JeanPhilippeKernel/RendererEngine/pull/625)) |

### Open in 0.4.0

Key open items for the milestone to close:

| Issue | Area | Description |
|---|---|---|
| [#604](https://github.com/JeanPhilippeKernel/RendererEngine/issues/604) | Editor | Outliner UI wired to ECS Actor system |
| [#603](https://github.com/JeanPhilippeKernel/RendererEngine/issues/603) | Rendering | Material texture handles bound to mesh submeshes at draw time |
| [#599](https://github.com/JeanPhilippeKernel/RendererEngine/issues/599) | Importer | Wire import options (scale, axis, normals) to importer pipeline |
| [#601](https://github.com/JeanPhilippeKernel/RendererEngine/issues/601) | Importer | `ImportFile` progress callback never called |
| [#602](https://github.com/JeanPhilippeKernel/RendererEngine/issues/602) | Importer | Reimport flow via stored `SourcePath` in `.meta` |
| [#515](https://github.com/JeanPhilippeKernel/RendererEngine/issues/515) | Rendering | Cleanup RendererPasses for better RenderGraph resource management |
| [#298](https://github.com/JeanPhilippeKernel/RendererEngine/issues/298) | Editor | Scene object picking |

---

## Future

**Target:** 2027-02-01 · [GitHub milestone](https://github.com/JeanPhilippeKernel/RendererEngine/milestone/3)

Systems planned after 0.4.0 closes:

| System | Status | Notes |
|---|---|---|
| **Physics** | Planned | Jolt integration; rigid body, character controller, raycasting |
| **Animation** | Planned | Skeletal animation, `AnimationSampleSystem`, GPU skinning |
| **Scene serialization** | Planned | ECS-based YAML + binary formats, versioned with upgrade paths |
| **Scripting** | Planned | C++ DLL hot-reload, Lua 5.4 scripting |
| **Shadows** | Planned | Cascaded shadow maps, spot/point shadows |
| **Post-processing** | Planned | Bloom, ACES tone mapping, SSAO, FXAA |
| **IBL / Lighting** | Planned | Irradiance probes, specular reflection, PBR pipeline |
| **GPU culling** | Planned | Frustum culling compute pass, draw call sorting |
| **LOD** | Planned | Distance-based mesh switching |
| **Audio** | Planned | miniaudio integration, spatial 3D audio |
| **Networking** | Planned | GGPO rollback, GNS transport, replication |
| **UI system** | Planned | In-game immediate-mode UI over retained tree |
| **Text rendering** | Planned | MSDF font atlas, UTF-8 layout, localization |
| **Plugin SDK** | Planned | C++ plugin system, Python host |
| **Texture compression** | Planned | KTX2 / BCn / ASTC |
| **Deferred rendering** | Planned | Full tile/cluster-based deferred path |
| **Lightmap baking** | Planned | Offline lightmap generation |
