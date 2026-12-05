# SkylandersNX

## Development Approach

SkylandersNX is developed with substantial AI assistance through ChatGPT and Codex. Project direction, physical hardware testing, regression testing, and milestone validation are performed by me.

Experimental changes are evaluated against previously verified builds, with unsuccessful attempts documented alongside successful milestones.

SkylandersNX documents an unofficial native Nintendo Switch port of the Xbox 360 version of *Skylanders: Spyro’s Adventure*. This repository contains development notes and hardware test results through M68.

## Current status



**M66 is the first verified playable milestone on physical Switch hardware.** The software portal recognized Stealth Elf, Level 1 character controls worked, and achievements unlocked during play. The run reached the transition to the Ruins, where a game error blocked further progression.

**M58 is the rendering baseline used by M66.** Menus and environment textures rendered, and a narrowly scoped stencil workaround improved lighting. Lighting and shadows remain incomplete. Gameplay performance is low, story scrolls render black, and the portal prompt appears without its accompanying scene.

**M68 is an opt-in lighting experiment.** The test build passed host validation. Both supplied hardware logs recorded the experimental pair as disabled, so its visual and performance effects are unverified. M66 remains the playable reference.

## Verified Features

- Native ARM64 execution on Nintendo Switch
- Playable Level 1 gameplay
- Character movement and combat
- Software Portal of Power
- Virtual Skylander recognition
- Audio playback
- Achievement unlocks
- Partial lighting and texture rendering

Performance, graphical accuracy, stability, and full campaign progression remain under development.

## Gameplay Showcase

### M66 — First Playable Character

The first successful demonstration of playable Level 1 gameplay
on physical Nintendo Switch hardware.

Stealth Elf is recognized through the software Portal of Power,
with functional movement, combat, audio, and achievement unlocks.

Lighting, shadows, and performance remain under development.

[Watch the first playable gameplay demonstration](https://drive.google.com/file/d/1LTQyBs0L3jQDep2NEzmyzbf35_92w2wf/view?usp=drivesdk)

## Documentation

- [Changelog](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Known issues](known-issues.md)
- [Development history](development-history.md)

## Upstream credits

- Windows port and game-specific recompilation groundwork. [SSARecomp](https://github.com/tsapZ/SSARecomp)
- Xbox 360 recompilation runtime and tooling. [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk)
- Switch runtime and native graphics integration. [ReXGlue SDK for Switch](https://github.com/nx-mod/rexglue-sdk-nx)
- Reference implementation for adapting the runtime and graphics stack to Switch. [Dante’s Inferno NX](https://github.com/VasilkovND/dantes-inferno-nx)
- Software Portal of Power backend used for virtual figure support. [Skylanders Portal](https://github.com/tsapZ/skylanders-portal)
- Native Switch graphics API. [deko3d](https://github.com/devkitPro/deko3d)

SkylandersNX is a fan project. This documentation repository contains no game files, figure data, generated game code, or executable downloads.
