# Known issues

## Active ReNUT implementation — Windows

| Issue | Observed behavior | Status |
| --- | --- | --- |
| Portal beam effects | Additive portal beam mesh saturates over a larger area than the reference in a tested scene. | Comparing equivalent shader inputs, state and output. |
| Menu transparency | Some button icons have square backgrounds; dark rectangular backgrounds appear around certain menu artwork. | Owner-observed; exact alpha/blend cause unverified. |
| Title-screen animations | Owner reports incorrect animations. | Requires equivalent-scene comparison; cause unverified. |
| Capture-sensitive guest faults | Some native RenderDoc capture runs encounter guest read access violations; ordinary scripted runs have also succeeded. | Open runtime stability issue; not proven harmless or exclusive to capture. |
| Debugging-tool stability | External emulated-Vulkan capture triggering has caused RenderDoc crashes. Native in-app capture has succeeded. | Known failing external method avoided; distinct from guest faults. |
| Rendering coverage | Severe overexposure and major geometry corruption corrected in tested scenes. Full lighting, shadow, effects and animation accuracy are not established. | Broader visual validation pending. |
| Gameplay and platform coverage | Manual native Vulkan gameplay and required upstream validation are incomplete. | ReNUT Switch integration has not begun. |

### Coverage limits

The working Windows emulated-GPU reference verifies Level 1 progression, portal recognition and achievement unlocks. Native Vulkan opening cinematics are manually verified; recent 3D rendering results come from scripted tests. Full campaign, save and achievement persistence, and final performance remain unverified. The shader variant predictor has not yet been applied.

## Historical issues — Dante-derived M66/M68 (archived)

The following issues refer to the original physical Switch build. They are preserved for historical accuracy; they are not confirmed defects of the fresh ReNUT implementation. The statuses below describe the legacy development period.

| Issue | Observed behavior | Status |
| --- | --- | --- |
| Ruins transition | The first playable hardware run reached the transition, then encountered a game error after a memory allocation failure. | Progression blocker. The cause of the allocation failure remains open. |
| Low gameplay performance | Physical Switch testing showed sustained low frame rates in Level 1. | GPU work, copies and synchronization were under investigation. The effect of the M68 lighting pair is unmeasured. |
| Missing portal scene | The prompt text appears while the associated scene is missing. The virtual figure still allowed entry into Level 1 in M66. | Open rendering issue. |
| Black story scrolls | Story scrolls appeared solid black in playable Level 1 testing. | Open rendering issue, tracked separately from the portal scene. |
| Incomplete lighting and shadows | The M58 workaround improves lighting, with dark surfaces and missing shadows remaining. | M64 showed no visible improvement with stencil enforced. The additional M68 pair has yet to be verified active on hardware. |
| Intermittent startup and presentation issues | Testers reported occasional startup closures, brief recovered stalls and initial cutscene flicker. | Cause and frequency are unverified. |

### Legacy coverage limits

M66 verifies Level 1 controls, virtual figure recognition and achievement unlocks during play. Campaign completion, save persistence and achievement persistence across relaunches remain unverified. The Switch achievement viewer and interactive figure selection menu were planned.
