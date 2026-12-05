# Known issues

| Issue | Observed behavior | Status |
| --- | --- | --- |
| Ruins transition | The first playable hardware run reached the transition, then encountered a game error after a memory allocation failure. | Progression blocker. The cause of the allocation failure remains open. |
| Low gameplay performance | Physical Switch testing showed sustained low frame rates in Level 1. | GPU work, copies and synchronization are under investigation. The effect of the M68 lighting pair is unmeasured. |
| Missing portal scene | The prompt text appears while the associated scene is missing. The virtual figure still allowed entry into Level 1 in M66. | Open rendering issue. |
| Black story scrolls | Story scrolls appeared solid black in playable Level 1 testing. | Open rendering issue, tracked separately from the portal scene. |
| Incomplete lighting and shadows | The M58 workaround improves lighting, with dark surfaces and missing shadows remaining. | M64 showed no visible improvement with stencil enforced. The additional M68 pair has yet to be verified active on hardware. |
| Intermittent startup and presentation issues | Testers reported occasional startup closures, brief recovered stalls and initial cutscene flicker. | Cause and frequency are unverified. |

## Coverage limits

M66 verifies Level 1 controls, virtual figure recognition and achievement unlocks during play. Campaign completion, save persistence and achievement persistence across relaunches remain unverified. The Switch achievement viewer and interactive figure selection menu are planned.
