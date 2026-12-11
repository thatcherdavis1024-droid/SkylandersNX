# Roadmap

I'm following [ChanseyIsTheBest's ReNUT porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). Preserving the validation sequence takes priority over setting a release date.

## 1. Windows validation (complete)

The native Windows Vulkan reference is accepted as of December 11, 2026. Lighting, terrain, shadows, gamma, audio, basic software portal support and save/reload have been validated in the tested scenes. The corrected build consistently completed Shattered Island and entered the Ruins in three manual runs. Representative endurance testing passed on the earlier baseline; extended campaign coverage remains deferred.

The remaining visual differences, material-variant rejection and potential lifetime risks are tracked in [known issues](known-issues.md).

## Between Steps 1 and 2: upstream integration (Gates 1 and 2 complete)

72 upstream changes have been integrated and validated. The final corrected Windows runtime, regression evidence and rollback inputs are preserved. The later upstream batch remains separate from this accepted checkpoint.

## 2. Calling conventions (current)

- Complete final entry/exit ABI census checks on the exact working tree. All 90 reported exit sites have documented dispositions; final confirmation remains pending.
- Require the accepted render-lifetime correction to be reapplied and verified after regeneration and before builds.
- Preserve the conservative numerical settings and use the methodology's conservative ABI configuration if future census results cannot be justified.
- Establish the native renderer prerequisites before advancing.

## 3. Native Switch backend

- Build for ARM64 with the native deko3d renderer.
- Carry over the verified game-specific rendering behavior, including the packed depth resolve needed by the shadow system.
- Check shader variants, resource management, synchronization and presentation.

## 4. Emulator and physical Switch testing

- Establish initial Ryujinx validation with the new native backend.
- Perform subsequent physical Switch validation at the prescribed stage, after the applicable implementation and enhancement work.
- Check boot, cinematics, menus, gameplay, audio, portal recognition, saves and chapter transitions.
- Verify progression beyond the original M66 failure instead of assuming the new implementation resolves it.

## Later work

- Follow the prescribed optimization sequence after native rendering and initial Ryujinx bring-up: enhancements, hot functions and machine copies, not-exact switches, media compression, then PGO/LTO. Apply the required validation at each stage.
- Profile CPU, GPU, memory and synchronization on Switch, verifying changes against the accepted Windows reference and hardware behavior.
- Aim for reliable 30 FPS at stock clocks. Explore 60 FPS if timing and measured performance permit.
- Full virtual portal menu for figure selection and swapping, with persistent figure data. The basic software portal is already working on Windows.
- Investigate optional physical USB portal support. This is a future possibility, not a confirmed feature.
- Test more chapters, achievements, multiplayer and save persistence before considering a release.

## Original Switch roadmap (archived)

My old Dante-derived build reached playable Level 1 at M66. Its remaining work included improving the M58 lighting baseline, measuring the optional M68 shader pair, fixing missing portal scenes and black story scrolls, improving performance, resolving the Ruins allocation failure and adding figure selection. Those are historical goals, not instructions to revive the old renderer. The current port follows the fresh ReNUT approach.
