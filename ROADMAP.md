# Roadmap

I'm following [ChanseyIsTheBest's ReNUT porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). The order matters more to me than setting a release date.

## 1. Finish Windows validation (current)

The major rendering work is done for the scenes I've tested. I still need to finish the manual playthrough on the gamma-enabled build, verify the transition from Shattered Island through the Ruins into the next chapter, and check saving and reloading. Then I'll preserve the final working runtime and complete Step 1 acceptance.

The remaining minor visual differences and rare material warning are tracked in [known issues](known-issues.md).

## Between Steps 1 and 2: upstream integration

Review newer ReNUT changes, integrate them carefully and repeat the necessary Windows regression tests against the preserved baseline. I want to keep the working lighting, shadows, audio and gameplay intact before changing platforms.

## 2. Calling conventions

Complete the calling convention and ABI checks required by the upstream guide. Keep the conservative numerical settings unless evidence supports changing them.

## 3. Native Switch backend

- Build for ARM64 with the native deko3d renderer.
- Carry over the verified game-specific rendering behavior, including the packed depth resolve needed by the shadow system.
- Check shader variants, resource management, synchronization and presentation.

## 4. Emulator and physical Switch testing

- Test the new build in Ryujinx, then on my Switch.
- Check boot, cinematics, menus, gameplay, audio, portal recognition, saves and chapter transitions.
- Verify progression beyond the original M66 failure instead of assuming the new implementation resolves it.

## Later work

- Full virtual portal menu for figure selection and swapping, with persistent figure data. The basic software portal is already working on Windows.
- Investigate optional physical USB portal support. This is a future possibility, not a confirmed feature.
- Profile CPU, GPU, memory and synchronization on Switch; apply upstream shader prediction and optimization steps at the prescribed stages.
- Aim for reliable 30 FPS at stock clocks. Explore 60 FPS if timing and measured performance permit.
- Test more chapters, achievements, multiplayer and save persistence before considering a release.

## Original Switch roadmap (archived)

My old Dante-derived build reached playable Level 1 at M66. Its remaining work included improving the M58 lighting baseline, measuring the optional M68 shader pair, fixing missing portal scenes and black story scrolls, improving performance, resolving the Ruins allocation failure and adding figure selection. Those are historical goals, not instructions to revive the old renderer. The current port follows the fresh ReNUT approach.
