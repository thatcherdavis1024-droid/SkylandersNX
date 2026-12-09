# SkylandersNX

An unofficial project to bring the Xbox 360 version of *Skylanders: Spyro’s Adventure* to Nintendo Switch through native recompilation. Maintained by AgentTable.

**Current development: ReNUT Ultimate — Windows validation.** The original Dante’s Inferno-derived Switch implementation is preserved as a historical proof of concept. Active development has restarted from a clean ReNUT foundation.

## Development update — December 9, 2026

The project now follows [ChanseyIsTheBest’s original ReNUT porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md), with native Vulkan rendering and gameplay validation on Windows before Nintendo Switch integration.

| Area | Current status |
| --- | --- |
| Windows recompilation with emulated GPU | Level 1 manually completed; reached the Ruins. |
| Native ReNUT Vulkan on Windows | Opening cinematics manually verified; recognizable menus, characters and environments in scripted tests. |
| Geometry and shaders | Major vertex declaration, immediate-mode drawing, indexed drawing and shader-binding defects corrected. |
| Scene lighting | Severe white clipping corrected by restoring the original render-target clear operations. The tested base scene is substantially closer to the reference. |
| Remaining visual issues | Portal beam intensity, menu transparency and title-screen animation accuracy. Broader lighting, shadows and effects still require validation. |
| Runtime stability | Short scripted native runs have succeeded; capture-sensitive guest access violations remain under investigation. |
| ReNUT on Nintendo Switch | Integration and hardware testing have not begun. |

Manual native Vulkan gameplay validation and the prescribed upstream checks remain outstanding. No playable ReNUT Switch release or final performance claim is being made.

## Why the change to ReNUT?

The original Dante-derived renderer established that the game could run on physical Switch hardware. However, graphical accuracy, performance and stability remained incomplete.

An intermediate attempt to migrate that renderer to ReNUT while retaining a low-level GPU command translation path introduced additional complexity without achieving recognizable native game imagery. That approach was discontinued.

The current implementation starts independently from the upstream ReNUT Ultimate base and integrates the game's Direct3D functions with its existing native renderer. A working emulated-GPU reference, RenderDoc captures and original game behavior provide the basis for checking each correction. This approach prioritizes accuracy and maintainability before hardware-specific optimization.

## Development approach

SkylandersNX is developed with substantial AI assistance through ChatGPT, Codex and DeepSeek (via OpenCode). Project direction, environment configuration, physical hardware testing, regression testing and milestone validation are performed by the maintainer. Implementation and technical investigations are substantially AI-assisted, with findings evaluated against test evidence.

Experimental changes are evaluated against previously verified builds, with unsuccessful attempts documented alongside successful milestones. The initial performance goal is reliable 30 FPS gameplay on stock Switch hardware, with 60 FPS an eventual enhancement goal subject to timing correctness and measured performance. Current Windows tests use a 30 FPS baseline; these results do not establish Switch performance.

## Historical Switch milestone — Dante-derived renderer

**M66 is the first verified playable milestone on physical Switch hardware.** The software portal recognized Stealth Elf, Level 1 character controls worked, and achievements unlocked during play. The run reached the transition to the Ruins, where a game error blocked further progression.

**M58 is the rendering baseline used by M66.** Menus and environment textures rendered, and a narrowly scoped stencil workaround improved lighting. Lighting and shadows remain incomplete in this legacy build. Gameplay performance is low, story scrolls render black, and the portal prompt appears without its accompanying scene.

**M68 is an opt-in lighting experiment.** The test build passed host validation. Both supplied hardware logs recorded the experimental pair as disabled, so its visual and performance effects are unverified. M66 remains the historical playable reference.

### Verified legacy features

- Native ARM64 execution on Nintendo Switch
- Playable Level 1 gameplay
- Character movement and combat
- Software Portal of Power
- Virtual Skylander recognition
- Audio playback
- Achievement unlocks
- Partial lighting and texture rendering

These are achievements of the original renderer, not claims about the current ReNUT implementation.

### Gameplay showcase — M66

The first successful demonstration of playable Level 1 gameplay on physical Nintendo Switch hardware uses the original renderer. Stealth Elf is recognized through the software Portal of Power, with functional movement, combat, audio and achievement unlocks. Lighting, shadows and performance remained incomplete.

[Watch the first playable gameplay demonstration](https://drive.google.com/file/d/1LTQyBs0L3jQDep2NEzmyzbf35_92w2wf/view?usp=drivesdk)

## Documentation

- [Changelog](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Known issues](known-issues.md)
- [Development history](development-history.md)

## Upstream credits

- Current foundation and porting methodology. [ReNUT Ultimate base](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base) and [ReNUT NX](https://github.com/ChanseyIsTheBest/renut-nx). Special thanks to ChanseyIsTheBest.
- Windows port and game-specific recompilation groundwork. [SSARecomp](https://github.com/tsapZ/SSARecomp)
- Xbox 360 recompilation runtime and tooling. [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk)
- Switch runtime and native graphics integration. [ReXGlue SDK for Switch](https://github.com/nx-mod/rexglue-sdk-nx)
- Reference implementation for the original Switch renderer. [Dante’s Inferno NX](https://github.com/VasilkovND/dantes-inferno-nx)
- Software Portal of Power backend used for virtual figure support. [Skylanders Portal](https://github.com/tsapZ/skylanders-portal)
- Native Switch graphics API. [deko3d](https://github.com/devkitPro/deko3d)

SkylandersNX is a fan project. This documentation repository contains no game files, figure data, generated game code, or executable downloads.
