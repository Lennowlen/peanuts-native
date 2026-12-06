# Huawei MatePad 12X (Maleoon) and MediaTek (Mali / Immortalis) Support

This fork extends `igawa6/peanuts-native` so Switch 2 titles can run on devices without Qualcomm Adreno / Turnip drivers or Android 13+, specifically:

- **Huawei MatePad 12X** (`LRT-W09`): HarmonyOS 4.2 (Android 12 / API 31), Kirin SoC with **Maleoon 920A** GPU (Vulkan 1.3.275 driver over Android 12's Vulkan 1.1.0 instance loader).
- **MediaTek devices** (Dimensity / Helio series): stock **ARM Mali / Immortalis** Vulkan drivers (which lack `VK_EXT_map_memory_placed` and often lack `OPAQUE_FD` `mmap` or `textureCompressionBC`).

## Summary of Changes

### 1. Android 12 (API 31) & Readiness Checks
- `android/app/src/main/java/dev/nxnative/android/Readiness.java`:
  - Changed `android.sdk` `33` from `required` (`FAIL`) to `degraded` (`WARNING`), allowing Android 12 / HarmonyOS 4.2 devices to launch games without a blocking error.
  - Lowered `vk.instance` minimum to `1.1` (since Android 12's `libvulkan.so` loader reports `1.1.0` even when the GPU driver supports Vulkan 1.3) and `vk.api` minimum to `1.2`.
  - Accepted `memory.shadowFallback=1` as a passing guest-memory backend alongside `placedUsable` and `fdAlias`.
- `android/app/src/jvmtest/java/dev/nxnative/android/ReadinessJvmTest.java`:
  - Updated existing assertions for `Android 13 or newer` (`WARNING` at SDK 32) and `Vulkan 1.1+ loader`, and added a test covering Android 12 (SDK 31) + Vulkan 1.2 + `memory.shadowFallback=1`.

### 2. Vulkan 1.1 Loader & Vulkan 1.2 KHR/EXT Fallbacks
- `dm/gfx/vk_android/vka_dev.c` & `dm/gfx/vk_android/vka_readiness.c`:
  - Allowed instance creation with `VK_API_VERSION_1_1`+ and physical device `apiVersion >= VK_API_VERSION_1_2`.
  - Enabled `VK_KHR_dynamic_rendering`, `VK_KHR_synchronization2`, `VK_EXT_subgroup_size_control`, `VK_EXT_pipeline_creation_cache_control`, `VK_KHR_buffer_device_address`, `VK_KHR_timeline_semaphore`, `VK_KHR_draw_indirect_count`, `VK_EXT_extended_dynamic_state`, and `VK_EXT_extended_dynamic_state2` when the instance or device is below Vulkan 1.3.
  - Added `vkGetDeviceProcAddr` fallbacks from core 1.2/1.3 names to their `*KHR` / `*EXT` counterparts (needed because Android 12's Vulkan 1.1 loader does not dispatch core 1.2/1.3 entry points unless requested via extension).

### 3. Guest Memory Fallback: DMA-BUF Alias & Shadow-Buffer Dirty-Page Sync (`V.shadow_mem`)
- `dm/gfx/vk_android/vka_fd_alias.h`:
  - Added `VK_EXTERNAL_MEMORY_HANDLE_TYPE_DMA_BUF_BIT_EXT` (`VK_EXT_external_memory_dma_buf`) probing if `OPAQUE_FD` export/`mmap` fails.
- `dm/gfx/vk_android/vka_mem.c`, `dm/gfx/vk_android/vka.h`, `dm/gfx/vk_android/vka_dev.c`, `dm/gfx/vk_android/vka_draw.c`, `dm/gfx/vk_android/vka_exec.c`, `dm/gfx/vk_android/vka_tex.c`:
  - When neither `VK_EXT_map_memory_placed` nor `fd_alias` works, `V.shadow_mem` is enabled (`DM_VK_SHADOW_MEM=0` disables it).
  - Each guest pool segment allocates a `HOST_VISIBLE | HOST_COHERENT` shadow Vulkan buffer, write-protects writable CPU pages (`mprotect(PROT_READ)`), and tracks CPU writes via `dm_fault_hook_register(shadow_fault)`.
  - Before GPU submission (`vka_mem_sync_gpu()`), dirty 4 KiB pages are copied from CPU RAM to `s.shadow` and re-armed `PROT_READ`.
  - GPU writes (`vka_mem_mark_gpu_write()` from `vka_tex_gw_opaque`, `vka_draw.c` SSBO bindings, `buf_copy`/`buf_fill`/`buf_update`) are synced back to CPU RAM (`vka_mem_sync_cpu()`) when the submission's fence completes (`vka_exec_cur_fence()`).
- `dm/gfx/vk_android/vka_selftest.c`:
  - Calls `crash_install()` at the start of `nxhost_vk_selftest` so `shadow_fault` works during the launcher's Graphics self-test.

### 4. Software BC1–BC7 Texture Decompression
- `dm/gfx/vk_android/vka_bcn.h` & `dm/gfx/vk_android/vka_tex.c`:
  - Added a CPU block decoder for BC1, BC2, BC3, BC4 (UNORM/SNORM), BC5 (UNORM/SNORM), BC6H (UF16/SF16), and BC7 when the GPU does not report `VK_FORMAT_FEATURE_SAMPLED_IMAGE_BIT` for BCn formats, decoding into `RGBA8` (`UNORM`/`SRGB`/`SNORM`) or `RGBA16F` during texture upload.

### 5. 256-Byte Storage Buffer Alignment (`DMSH_VK_SSBO_ALIGN`)
- `dm/gfx/nvn/dmsh_abi_vk.h` & `dm/gfx/nvn/dmsh_chain_vk.h`:
  - Changed `DMSH_VK_SSBO_ALIGN` from `64` to `256` (regenerating `dmsh_chain_vk.h` via `vk_android_build.py --header`). Maleoon 920A and many ARM Mali GPUs report `minStorageBufferOffsetAlignment = 256`, which caused `vka_shader.c` to refuse 64-byte-aligned shader libraries (`sa % V.sb_align != 0`). Using `256` satisfies both 64-byte (Adreno) and 256-byte (Maleoon/Mali) devices.

### 6. Build Flexibility
- `android/app/build.gradle`:
  - `ndkVersion` reads `-PnxNdkVersion` (defaulting to `'28.2.13676358'`).

## Verification

- **Huawei MatePad 12X (`LRT-W09`, `Maleoon 920A`, Android 12 SDK 31)**:
  - `Graphics self-test` (`dev.nxnative.android.peanutsdev`): **PASSED** — 600 frames presented at ~74.9 fps, 1 graphics + 1 compute pipeline, `fence 1`, `draw`, `dispatch`, `linear checker`, and `streamed mip` all passed.
- **Unit Tests**:
  - `python dm/tools/tests/test_android_readiness.py`: 4/4 passed.
  - `python dm/tools/tests/test_auto_defaults.py`: 3/3 passed.

## Syncing Upstream Updates & Releasing

When `https://github.com/igawa6/peanuts-native` (`origin/main`) publishes new updates:

```sh
git fetch origin
git checkout main
git merge origin/main
```

Resolve any conflicts keeping the MatePad 12X / MediaTek changes documented above, run `test_android_readiness.py` and `test_auto_defaults.py`, rebuild the APK (`-PnxApp=peanuts -PnxGenericHost=true`), and attach the APK to a new GitHub Release on `Lennowlen/peanuts-native`. This is also automated in `.github/workflows/sync-upstream-and-release.yml`.
