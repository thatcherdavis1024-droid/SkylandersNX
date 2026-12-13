# Roadmap

I'm following [ChanseyIsTheBest's ReNUT porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). Preserving the validation sequence takes priority over setting a release date.

## Current status — December 12, 2026

Items 1–9 in the current integration and optimization plan are closed. Item 10 (packaging) and Item 11 (technical handoff) remain. This is not a percentage of campaign or release readiness.

## 1. Windows validation (complete)

The native Windows Vulkan reference is accepted as of December 11, 2026. Lighting, terrain, shadows, gamma, audio, basic software portal support and save/reload were validated in the tested scenes. Three manual runs completed Shattered Island and entered the Ruins. Broader coverage remains outstanding.

## Between Steps 1 and 2: upstream integration (complete for the assessed scope)

The first 72 upstream changes were integrated and validated across Gates 1 and 2. A subsequent upstream batch was integrated and assessed on December 12, with inapplicable or unproven optional paths documented rather than enabled indiscriminately.

## 2–4. ABI, native backend and hardware verification (closed for the tested scope)

The ABI census, native ARM64/deko3d bring-up, rendering corrections and emulator checks are complete for the current methodology. Physical tests have verified first-chapter completion, saves, replay, return to the Ruins, audio and basic single-player input. A permanent generated-unit check protects the restored level-transition fix. Later chapters and full feature coverage remain unverified.

## 5–9. Enhancements and prescribed optimization stages (closed)

- Cached and block depth readback accepted, preserving shadows.
- Machine-copy experiments deferred; conservative numerical behavior retained.
- Near-exact switches and media compression assessed and closed without adopting unproven alternatives.
- PGO/LTO accepted after fresh physical training and a workload-filtered comparison. Median FPS increased 19.7% in heavy gameplay, 28.4% in the narrower comparable heavy band and 14.3% in smaller scenes. These are limited measured results, not campaign-wide gains.

## 10–11. Packaging and technical handoff (pending)

- Verify external shader resources, cache compatibility, packaging and reproducibility.
- Preserve accepted runtime provenance, validation records and rollback instructions.
- Keep copyrighted game inputs and private figure data out of public packages. Technical handoff does not imply public release readiness.

## Beyond the current methodology

- Profile the remaining CPU/GPU bottlenecks and pursue stable 30 FPS at stock clocks without sacrificing fidelity. 60 FPS is a stretch goal, not a commitment.
- Add a complete virtual portal figure-selection and swapping menu, with persistent figure data and verified progression across swaps and restarts.
- Configure Xbox-style and Switch-style controls with matching prompts.
- Investigate optional physical USB portal support separately.
- Expand campaign, achievement, multiplayer, save and figure persistence testing before considering a release.

## Original Switch roadmap (archived)

My old Dante-derived build reached playable Level 1 at M66. Its remaining work included improving the M58 lighting baseline, measuring the optional M68 shader pair, fixing missing portal scenes and black story scrolls, improving performance, resolving the Ruins allocation failure and adding figure selection. Those are historical goals, not instructions to revive the old renderer. The current port follows the fresh ReNUT approach.
