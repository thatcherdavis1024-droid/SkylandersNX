# Roadmap

I'm following [ChanseyIsTheBest's ReNUT porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). Preserving the validation sequence takes priority over setting a release date.

## 1. Windows validation (complete)

The native Windows Vulkan reference is accepted as of December 11, 2026. Lighting, terrain, shadows, gamma, audio, basic software portal support and save/reload have been validated in the tested scenes. The corrected build consistently completed Shattered Island and entered the Ruins in three manual runs. Representative endurance testing passed on the earlier baseline; extended campaign coverage remains deferred.

The remaining visual differences, material-variant rejection and potential lifetime risks are tracked in [known issues](known-issues.md).

## Between Steps 1 and 2: upstream integration (Gates 1 and 2 complete)

72 upstream changes have been integrated and validated. The final corrected Windows runtime, regression evidence and rollback inputs are preserved. The later upstream batch remains separate from this accepted checkpoint.

## 2. Calling conventions (complete)

The final ABI census was completed with documented dispositions for all 90 reported exit sites. The accepted render-lifetime correction is verified after regeneration and before builds. Conservative numerical settings remain in effect.

## 3. Native Switch backend (working; final validation pending)

Native ARM64/deko3d compilation and gameplay are established. Shader-state classification and scaled packed-depth readback corrections are preserved. Further fidelity and stability checks remain necessary.

## 4. Emulator and physical Switch testing (initial gameplay reached)

- Initial Ryujinx cold/warm gameplay validation passed. Visible shadows were confirmed after correcting scaled depth readback.
- The Fresh build now launches and reaches gameplay on physical Switch. Graphics look correct in the tested scenes; frame rates are low, including in menus.
- Preserve the hardware baseline and establish measured frame times, clock/mode and cold/warm behavior. Check the remaining prescribed validation criteria before closing the stage.
- Complete outstanding progression, audio, portal and save/reload coverage; verify the Ruins transition rather than assuming the original M66 failure is resolved on hardware.

## 5. Enhancements (next prescribed stage, subject to validation)

- Improve Switch controller mappings and prompts.
- Verify and use upstream shader preparation tools to reduce runtime compilation.
- Profile hardware performance and investigate demonstrated bottlenecks within the prescribed scope without sacrificing established visual correctness.

## Later work

- Follow the prescribed optimization sequence after the applicable validation and enhancement work: hot functions and machine copies, not-exact switches, media compression, then PGO/LTO. Apply the required validation at each stage.
- Profile CPU, GPU, memory and synchronization on Switch, verifying changes against the accepted Windows reference and hardware behavior.
- Aim for reliable 30 FPS at stock clocks. Explore 60 FPS if timing and measured performance permit.
- Full virtual portal menu for figure selection and swapping, with persistent figure data. The basic software portal is already working on Windows.
- Investigate optional physical USB portal support. This is a future possibility, not a confirmed feature.
- Test more chapters, achievements, multiplayer and save persistence before considering a release.

## Original Switch roadmap (archived)

My old Dante-derived build reached playable Level 1 at M66. Its remaining work included improving the M58 lighting baseline, measuring the optional M68 shader pair, fixing missing portal scenes and black story scrolls, improving performance, resolving the Ruins allocation failure and adding figure selection. Those are historical goals, not instructions to revive the old renderer. The current port follows the fresh ReNUT approach.
