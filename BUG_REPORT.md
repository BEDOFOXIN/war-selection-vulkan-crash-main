# War Selection: fatal `Allocate draw descriptors: Vulkan error -2` on an 8 GB GPU

## Summary

On an 8 GB NVIDIA GPU the Vulkan renderer dies after a long session. The game was
minimized in fullscreen for about 24 minutes before the crash.

The driver starts returning `VK_ERROR_OUT_OF_DEVICE_MEMORY` (`-2`) for every
`vkAllocateMemory` call. Even for 1 MiB host-visible buffers. At that moment the
heap has about 15.8 GiB free and the engine prints `overBudgetBytes = 0`.

The engine only treats `VK_ERROR_DEVICE_LOST` (`-4`) as a recoverable failure. So
`-2` goes straight to the fatal path: a dialog is shown and the process exits
with `-1`.

> The video device stopped responding at `Allocate draw descriptors: Vulkan error -2`.
> The game has to close.

## Environment

| Component | Version |
|---|---|
| Game | War Selection, Steam appid `1022450` |
| Engine | `297`, build `20261208-213345-efc7` |
| OS | Windows 11 `10.0.26300` |
| GPU | NVIDIA GeForce RTX 5060 Ti, 8 GB |
| Driver | NVIDIA **610.88**, `32.0.16.1088`, 2026-07-22 |
| CPU / RAM | AMD Ryzen 5 9600X / 32 GB, pagefile 3 GB |
| API | Vulkan 1.3, `renderPlatform = 3` |
| Display | fullscreen 1920×1080 |

## Steps to reproduce

There is no deterministic recipe yet. This is what happened:

1. Play on Vulkan in fullscreen for 1.5–2 hours.
2. Minimize the game and leave it in the background for 20–30 minutes.
3. Watch `gen/render.log`. When `allocation failure ... result=-2` appears, the
   crash follows within seconds.

The full log is in [`logs/render.log`](logs/render.log).

## Evidence

Last healthy memory dump, 18:47:17 UTC:

```
VMA budget heap=0 usageBytes=5174239232 budgetBytes=6597988352 overBudgetBytes=0
VMA budget heap=1 usageBytes=92065792   budgetBytes=15883489280 overBudgetBytes=0
```

First failure, 18:48:12 UTC:

```
Vulkan staging allocation failed: destination=image payloadBytes=671744 capacityBytes=1048576
Vulkan allocation failure: resource=buffer result=-2 requestedBytes=1048576 owner=uploads
Vulkan allocation trace: attempt=1 operation=vkAllocateMemory result=-2 memoryType=2 bytes=4194304
Vulkan allocation trace: attempt=1 operation=vkAllocateMemory result=-2 memoryType=2 bytes=1048576
Vulkan allocation trace: attempt=2 operation=vkAllocateMemory result=-2 memoryType=3 ...
```

Memory state at the failure, 18:48:21 UTC:

```
heap=0 heapBytes=8274313216  usageBytes=5174239232 budgetBytes=6982795264  overBudgetBytes=0
heap=1 heapBytes=16688795648 usageBytes=79482880   budgetBytes=15883489280 overBudgetBytes=0
windowsCommitAvailableBytes=7406428160
```

Sixty identical failure cycles in nine seconds. Then:

```
Error (Billboard::Rectangular::renderAll): got SEH
Error: video device failed at Allocate draw descriptors: Vulkan error -2
```

The Windows event log shows no TDR (`Event 4101`), no `nvlddmkm` or `Display`
events, no bugcheck, and no crash dump. The pagefile did not grow.

## Root cause

There are two layers.

**Driver or device state.** Every `vkAllocateMemory` returns `-2`, for all memory
types and all sizes, while both heaps have plenty of free budget. The host-visible
heap has 79 MB used out of 15.88 GB. This is not an application OOM. The device is
in a failed state, but Windows did not record a TDR.

**Engine recovery is gated on one error code.** In build `20261208-213345-efc7`
the result check at RVA `0x022db730` does this:

```
0x022db747  cmp  edx, -4          ; VK_ERROR_DEVICE_LOST?
0x022db74a  je   0x022db762       ; yes -> mark lost, run recovery
0x022db75d  jmp  0x022db1f0       ; anything else -> fatal
```

So only `-4` starts device recovery. `-2` is treated as an ordinary fatal error,
even when the device is already gone. The fatal path builds the message
`"<operation>: Vulkan error -2"` and throws. The top-level handler shows the
dialog and calls `ExitProcess(-1)`.

One more thing: the staging upload has no retry limit. Each failed upload throws,
is caught, and is retried on the next frame. That is how 60 attempts happened in
nine seconds before the descriptor allocation failed and the exception escaped.

Details and addresses: [REVERSE_ENGINEERING.md](REVERSE_ENGINEERING.md).

## Suggested fix

Treat `VK_ERROR_OUT_OF_DEVICE_MEMORY` from device allocations as a possible device
loss. Probe the device first, then decide.

```cpp
void Device::check(VkResult result, const char* operation) {
    if (result == VK_SUCCESS) return;

    if (result == VK_ERROR_DEVICE_LOST) {
        markDeviceLost();
        throw VideoDeviceFailure(result, operation);
    }

    // NVIDIA on 8 GB cards returns OUT_OF_DEVICE_MEMORY when the context is
    // already gone. Probe the device before declaring a plain OOM.
    if (result == VK_ERROR_OUT_OF_DEVICE_MEMORY && !isProbeAllocationPossible()) {
        markDeviceLost();
        throw VideoDeviceFailure(VK_ERROR_DEVICE_LOST, operation);
    }

    throw VideoDeviceFailure(result, operation);
}
```

`isProbeAllocationPossible()` can be `vkDeviceWaitIdle` plus a 1 MiB probe
allocation and free. Or `vkGetDeviceFaultInfoEXT` if `VK_EXT_device_fault` is on.

After that, the existing recovery path runs. If recovery fails, the player should
see a clear "adapter unavailable" message instead of "Video device failure".

Also worth doing:

* limit the number of staging retries, currently unlimited;
* reuse an idle staging block from a submitted pool after waiting on its fence,
  instead of allocating a new 1 MiB block every frame;
* if recovery is impossible, switch to the OpenGL renderer at runtime.

## Workaround

Switch the game to OpenGL. Close the game, open `gen/st_<steamid>.storage` in a
text editor, find `"renderPlatform":"3"`, change it to `"renderPlatform":"2"`,
save as UTF-8.

Verified: the game starts with `Requested renderer: 2; active renderer: 2`,
creates an OpenGL 4.6 context, and runs the lobby and a demo session with no
errors. The setting survives restarts.

Also update the NVIDIA driver with a clean install. 610.88 is dated 2026-07-22.
