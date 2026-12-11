# Known issues

## Current ReNUT version — physical Switch

The fresh native ARM64/deko3d build reaches Spyro gameplay on physical hardware. Graphics look correct in the initial manually tested scenes; this does not establish complete retail parity or campaign coverage.

| Issue | Current status |
| --- | --- |
| Low frame rate | Menus, level selection and gameplay are noticeably slow. Exact hardware FPS, clocks and mode have not been recorded. |
| Depth readback cost | Corrected scaled readback restored visible shadows in Ryujinx but substantially reduced emulated performance. Actual console readback cost is not yet measured. |
| Startup and shader stutter | Initial loading icon briefly stalls and recovers. Runtime shader compilation was observed in Ryujinx; native first-launch preparation remains to be evaluated. |
| Controller bindings | Switch-specific mappings and prompts need adjustment. |
| Hardware progression | Initial gameplay works; full-level completion, rapid dialogue skipping, Ruins transition, save/reload and later chapters remain unverified. |
| Hardware feature coverage | Audio, portal scene and figure swapping, achievements and multiplayer require further testing. |

## Accepted ReNUT Windows reference

The accepted December 11 build completes Shattered Island and loads the Ruins, with tested visual fidelity, audio, portal functionality and save/reload behavior. The remaining limitations are tracked separately from the completed Step 1 acceptance.

| Issue | Current status |
| --- | --- |
| Broader chapter progression and endurance | The corrected final build reached the Ruins in three manual runs. Extended cross-level endurance and the remainder of the campaign are not yet validated. |
| Rare material-state rejection | The existing guarded material-variant rejection remains an accepted, non-blocking coverage limitation. Its root cause and complete visual impact are not established. |
| Exact retail color and shadow fidelity | The corrected guest gamma ramp matches the Xenos table and improves the tested scenes. Small residual brightness differences remain. The capture chain of retail gameplay videos is unknown. |
| Render-object lifetime coverage | The reproduced billboard crash is corrected in the tested array-teardown paths. Prebuilt but not yet queued work, other destruction paths and object reuse remain potential risks outside the correction. |
| Instrumented capture stability | Some earlier combined or RenderDoc-instrumented runs lost the Vulkan device. The final normal validation run reported no device loss or port-specific renderer fault. |
| Campaign and feature coverage | Later chapters, full achievement and figure persistence, multiplayer and other untested mechanics still need broader testing. Virtual figure selection UI and physical USB portal support are not implemented features. |
| Switch integration and performance | Initial native Switch gameplay is established separately above. Windows frame times do not establish Switch performance. |

### Windows stability evidence

The preserved shadow-corrected baseline completed 610 seconds at approximately 30 FPS without a crash, guest access violation or device loss; the subsequent gamma-enabled regression lasted 195 seconds. The final corrected runtime passed three manual Level 1 completion tests, including single-logical-processor execution, and its render-drain trace confirmed waits on outstanding work. These results address the demonstrated failure, not all possible lifetime issues or the full campaign.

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
