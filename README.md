# SkylandersNX

I'm working on an unofficial native Nintendo Switch port of the Xbox 360 version of *Skylanders: Spyro's Adventure*.

## December 10, 2026 — Windows gameplay update

The new ReNUT version is finally looking the way I remember the game. I've been playing it on Windows with native Vulkan rendering, and I'm happy with the lighting, shadows and colors in the scenes I've tested.

The last thing that bothered me was that the grass and dirt looked a little too bright compared with footage of the original game. Comparing the same scene against the emulated Xbox 360 renderer revealed a difference in gamma processing. There was also a swap counter writing into the game's gamma table. Fixing the counter and applying the game's own gamma ramp made the colors and contrast much closer to the reference.

Here's where things stand:

- Native Windows gameplay, including earlier testing into Level 2.
- Working textures, lighting and dynamic shadows in the scenes tested.
- Opening cinematics, menus, audio, controls and basic software portal support.
- A ten-minute Windows endurance test held about 30 FPS without crashing on the preserved pre-gamma checkpoint. The corrected gamma-enabled build also passed a separate regression test.
- Final level-transition and save/reload testing on the gamma-enabled build is still pending.

The next step is to finish that playthrough, preserve the working Windows build, and integrate newer upstream changes before moving on to native Switch development. The new ReNUT version has not been tested on Switch yet.

## Why I switched to ReNUT

My first version used a renderer based on Dante's Inferno NX. I got it running on a real Switch and played through the first level, but it still had major lighting problems, low frame rates and a crash at the Ruins transition.

I tried adapting that renderer to ReNUT, but the hybrid approach became unnecessarily complicated. Instead, I started fresh using [ChanseyIsTheBest's ReNUT porting guide](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). I'm getting the game working correctly on Windows first so I have a reliable reference when I start using the native Switch graphics backend.

My initial goal is a stable 30 FPS on stock Switch hardware. I'd love to reach 60 FPS if the hardware and game timing allow it, but I won't know what is realistic until I test the new renderer on the console.

## First playable Switch build — M66

This is footage from my original Dante-derived build, not the new ReNUT version. I was able to play Level 1 using Stealth Elf through a software Portal of Power, with working controls, combat, audio and achievement unlocks. Lighting and performance were still incomplete, and the run stopped at the Ruins transition.

[Watch the first playable Switch gameplay demonstration](https://drive.google.com/file/d/1LTQyBs0L3jQDep2NEzmyzbf35_92w2wf/view?usp=drivesdk)

## About the project

This is my first recompilation project. I use ChatGPT, Codex and DeepSeek to help with reverse engineering, implementation and debugging. I handle the project direction, setup, hands-on gameplay and hardware testing. I try to verify changes against the original game instead of assuming that a successful build means everything works.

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
