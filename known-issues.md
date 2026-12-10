# Known issues

## Current ReNUT version (Windows)

The game looks right to me in the scenes I've played on the gamma-enabled build. These are the things that still need verification:

| Issue | Current status |
| --- | --- |
| Final-runtime chapter progression | Earlier native gameplay reached Level 2. The final gamma-enabled build still needs a complete Shattered Island/Ruins/next-chapter transition test and save/reload check. |
| Rare material-state rejection | A guarded compiled-material submission was rejected in two test processes. The game continued, but the packet and effect on the next draw have not been captured. A gated diagnostic is ready; the warning is not confirmed harmless. |
| Exact retail color and shadow fidelity | The corrected guest gamma ramp matches the Xenos table and improves the tested scenes. Small residual brightness differences remain. The capture chain of retail gameplay videos is unknown. |
| Instrumented capture stability | Some combined or RenderDoc-instrumented runs have lost the Vulkan device. Normal tests have succeeded. The exact cause remains unverified. |
| Campaign and feature coverage | Later chapters, full achievement and figure persistence, multiplayer and other untested mechanics still need broader testing. The virtual figure selection UI and physical USB portal are not implemented features. |
| Switch integration and performance | The new ReNUT version has not yet been built and validated on physical Switch hardware. Windows frame times do not establish Switch performance. |

### Windows stability evidence

The preserved shadow-corrected baseline completed 610 seconds of gameplay testing at about 30 FPS with no crash, guest access violation or device loss. The subsequent gamma-enabled regression lasted 195 seconds. The earlier deferred index-buffer header fault was corrected; this does not prove the absence of all future lifetime defects. The test results apply to those specific workloads, not the full campaign.

## Original Dante-derived M66/M68 (archived)

These problems belong to my first Switch renderer, not necessarily the fresh ReNUT version:

| Issue | Legacy status |
| --- | --- |
| Ruins transition | Game error following a memory allocation failure. |
| Low gameplay performance | Sustained low frame rates in Level 1. The optional M68 pair was never verified active. |
| Missing portal scene | Prompt text appeared, but the accompanying scene was missing. |
| Black story scrolls | Story scrolls rendered solid black. |
| Incomplete lighting and shadows | M58 improved lighting with a scoped stencil workaround; shadows were still missing. M64 did not improve the tested scene with stencil enforced. |
| Startup and presentation issues | Occasional startup closures, recovered stalls and initial cutscene flicker were reported. |

M66 verified Level 1 controls, virtual figure recognition and achievement unlocks on physical Switch hardware. Campaign completion and persistence across relaunches remained unverified.
