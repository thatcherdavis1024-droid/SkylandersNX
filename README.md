# SkylandersNX — Skylanders: Spyro's Adventure for Nintendo Switch

Unofficial native Nintendo Switch port of the Xbox 360 version of *Skylanders: Spyro's Adventure*.

## December 12, 2026 — First chapter completed on Switch; PGO/LTO accepted

The fresh native ReNUT build now completes Shattered Island on physical Nintendo Switch, saves chapter progress, returns to the Ruins and supports replaying the first chapter. I tested the corrected normal build, the profiling build and the final optimized build through the level transition. The original render-object lifetime crash is corrected in these tests, and the build now checks that the correction survives code regeneration.

Performance work included cached and block-based depth readback, further upstream ReNUT integration, and profile-guided optimization (PGO) with link-time optimization (LTO). I collected the profiling data by playing on the Switch itself.

### Measured physical Switch performance

Stock handheld clocks: CPU 1020 MHz, GPU 460.8 MHz, memory 1331.2 MHz. The comparison is between the corrected normal build and accepted PGO/LTO build, excluding shader compilation, blocking and warm-up windows.

| Gameplay workload | Control median FPS | Optimized median FPS | Change |
| --- | ---: | ---: | ---: |
| Heavy (at least 2,500 draws/frame) | 9.66 | 11.56 | +19.7% |
| Comparable heavy band (2,800–3,400 draws/frame) | 9.84 | 12.63 | +28.4% |
| Smaller scenes (below 1,500 draws/frame) | 19.04 | 21.77 | +14.3% |

In the comparable heavy band, median render-thread time fell from 66.30 to 42.06 ms (−36.6%), while GPU time changed from 40.15 to 39.01 ms. The sample contains three control and five optimized ten-second windows, with similar median draw counts (3,089 versus 3,050). These are measured workload-specific results, not a guarantee of improvement throughout the campaign. Some smaller scenes reached 28.19 FPS in a clean gameplay window.

The final optimized run completed the chapter, rewrote the completion save and returned to the Ruins with working audio and external shader loading, without a reported fatal error. The Ruins-specific performance comparison remains inconclusive due to different workloads.

### Current status

Nine of eleven items in the current integration and optimization plan are closed. Packaging and final technical handoff are next. Stable 30 FPS at stock clocks remains the target; heavy scenes are still substantially below it. Full campaign testing, persistent figure selection/swapping, controller prompt configuration and broader feature validation remain outstanding.

This is a development milestone, not a public build or release announcement. No game files, binaries or private evidence are being distributed.

## Latest Gameplay Footage

### The Ruins — December 12, 2026

Gameplay recorded on physical Nintendo Switch hardware
using the new ReNUT-based port with PGO/LTO optimizations.

This footage demonstrates successful progression beyond
Shattered Island and playable gameplay in the Ruins.

- Native ARM64 execution with deko3d rendering
- Stock handheld clock speeds
- Working lighting, shadows and audio
- Successful chapter completion and save progression
- PGO/LTO-optimized executable

[Watch the Ruins gameplay demonstration](https://drive.google.com/file/d/1DegdWM-PFeBJnpUTak9LquvmMwGGk7En/view?usp=sharing)

*Development footage. Performance optimization and broader
campaign testing are ongoing.*

## December 11, 2026 — First playable Fresh ReNUT build on physical Switch

At this initial checkpoint, the fresh native ARM64/deko3d build first ran on my Nintendo Switch. Opening cinematics, title menus, level selection and 3D gameplay with Spyro are working. Graphics look correct in the scenes I tested.

At that checkpoint, this was not a release-ready build. Frame rates were noticeably low in menus and gameplay, and the initial loading icon briefly stalls before recovering. No crash was observed during the initial session; full-level completion, the Ruins transition and save/reload on Switch were not yet verified.

The focus at that point was preserving this hardware baseline, completing the remaining validation requirements and following ReNUT's prescribed enhancement and optimization stages. The target remains stable 30 FPS at stock clocks; exact hardware FPS had not yet been measured. Switch controller mappings and shader preparation also needed attention.

## December 11, 2026 — Native Switch rendering and first playable Ryujinx build

The fresh ReNUT port has successfully transitioned from Windows to native ARM64 execution using the deko3d graphics backend.

Initial Ryujinx testing has confirmed working startup cinematics, menus, software Portal of Power recognition and playable Shattered Island gameplay.

A significant rendering defect affecting scene compositing was traced to incorrect shader-state classification in the renderer's fast draw path. The correction has passed multiple cold-cache and warm-cache tests without relying on shader-cache workarounds.

The subsequent shadow correction restored the CPU-visible packed-depth resolve at scaled resolutions, enabling visible shadows in Ryujinx. The corrected build became the baseline for the first physical Switch session.

The performance target remains a stable 30 FPS at stock clocks. At that checkpoint, actual hardware performance had not yet been measured, and dedicated optimization had not begun.

## December 11, 2026 — Windows foundation complete

Step 1 of the fresh ReNUT port is complete. The native Windows Vulkan build has passed final gameplay and technical validation, and the first two upstream integration gates are closed with 72 upstream changes integrated.

### Verified progress

- Working cinematics, menus, controls, combat, audio and basic software Portal of Power support.
- Corrected material handling, world lighting, terrain seams, dynamic shadows and guest gamma processing in the tested scenes.
- Successful completion of Shattered Island, including save progression, the Ruins transition and save/reload testing.
- Three successful manual runs of the corrected level-transition build, including a single-logical-processor test that previously reproduced the crash.
- Final rendering snapshot validation: 19,961 draws checked with no differences in the tested comparison. The accepted Windows runtime and its build inputs are preserved for regression testing.

### Level-transition stability

Rapidly pressing A near the end of the first level exposed a render-thread lifetime issue: billboard objects could be destroyed while outstanding render work still referenced them. I chose to resolve this before moving to Switch development because skipping dialogue and completion screens is normal gameplay, particularly for returning players.

The correction uses the game's existing render-job completion wait before the affected destruction routines. Gameplay traces confirmed that outstanding work was drained before destruction. The original crash no longer reproduces in the tested configurations; broader campaign and object-lifetime coverage remains outstanding.

### Current development focus

Calling-convention and ABI verification was subsequently completed, preserving the documented dispositions for all 90 reported exit-census sites.

This Windows checkpoint remains the reference for the fresh Switch implementation. The original M66 demonstration below is retained as a separate historical milestone.

## Why I switched to ReNUT

The original Dante's Inferno NX-derived renderer reached playable Level 1 on physical Switch hardware, but significant lighting and performance limitations remained, along with a crash at the Ruins transition. An attempted hybrid migration to ReNUT increased complexity without restoring native game imagery.

I decided to start fresh using [ChanseyIsTheBest's ReNUT porting guide](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). Establishing a validated Windows reference before implementing the native Switch graphics backend provides a more reliable foundation for distinguishing game-specific defects from platform-specific issues.

My initial performance target is a stable 30 FPS on stock Switch hardware. Reaching 60 FPS remains a stretch goal, subject to hardware measurements and game timing.

## First playable Switch build — M66

This footage is from the original Dante-derived build, not the new ReNUT version. Level 1 was playable using Stealth Elf through a software Portal of Power, with working controls, combat, audio and achievement unlocks. Lighting and performance were still incomplete, and the run stopped at the Ruins transition.

[Watch the first playable Switch gameplay demonstration](https://drive.google.com/file/d/1LTQyBs0L3jQDep2NEzmyzbf35_92w2wf/view?usp=drivesdk)

## About the project

This is my first recompilation project. I use ChatGPT, Codex and DeepSeek to assist with reverse engineering, implementation and debugging. Project direction, setup, hands-on gameplay and physical hardware testing remain my responsibility. Changes are evaluated against the original game and recorded validation results rather than treating a successful build as proof of correctness.

## Documentation

- [Changelog](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Known issues](known-issues.md)
- [Development history](development-history.md)

## Credits

- [ReNUT Ultimate base](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base) and [ReNUT NX](https://github.com/ChanseyIsTheBest/renut-nx) — the current foundation. Special thanks to ChanseyIsTheBest for recommending ReNUT and sharing the porting methodology.
- [SSARecomp](https://github.com/tsapZ/SSARecomp) — Windows port and game-specific recompilation groundwork.
- [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) and [ReXGlue SDK for Switch](https://github.com/nx-mod/rexglue-sdk-nx) — recompilation runtime and Switch support.
- [Dante's Inferno NX](https://github.com/VasilkovND/dantes-inferno-nx) — the reference for my original Switch build.
- [Skylanders Portal](https://github.com/tsapZ/skylanders-portal) — software Portal of Power backend.
- [deko3d](https://github.com/devkitPro/deko3d) — native Switch graphics API.

This is a fan project. This repository is for development documentation and does not include game files, figure data, generated game code or executable downloads.
