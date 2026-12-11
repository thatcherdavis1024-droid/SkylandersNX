# SkylandersNX

Unofficial native Nintendo Switch port of the Xbox 360 version of *Skylanders: Spyro's Adventure*.

## December 11, 2026 — Native Switch rendering and first playable Ryujinx build

The fresh ReNUT port has successfully transitioned from Windows to native ARM64 execution using the deko3d graphics backend.

Initial Ryujinx testing has confirmed working startup cinematics, menus, software Portal of Power recognition and playable Shattered Island gameplay.

A significant rendering defect affecting scene compositing was traced to incorrect shader-state classification in the renderer's fast draw path. The correction has passed multiple cold-cache and warm-cache tests without relying on shader-cache workarounds.

I'm currently focusing on restoring shadow fidelity and completing graphical validation before testing the new build on physical Switch hardware.

The performance target remains a stable 30 FPS at stock clocks. Actual hardware performance has not yet been measured, and dedicated optimization has not begun.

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

Calling-convention and ABI preparation is now underway. All 90 reported register-liveness census sites have documented dispositions, with final verification on the Step 2 tree remaining before native deko3d implementation.

The fresh ReNUT version is still a Windows build. The original M66 demonstration below remains the verified physical Switch milestone. Neither full-campaign stability nor Switch performance has been established for the new port.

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
