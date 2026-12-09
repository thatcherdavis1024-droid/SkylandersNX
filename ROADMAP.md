# Roadmap

## Active development — ReNUT Ultimate

Development follows the [upstream porting methodology](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). These are intended development stages, not release dates.

### 1. Windows native Vulkan validation (current)

- Preserve the working emulated-GPU reference and reproducible native checkpoints.
- Finish scene, portal effect, UI transparency and title animation accuracy investigations against equivalent reference scenes.
- Resolve or adequately characterize remaining runtime faults, including capture-sensitive failures.
- Manually verify native gameplay, portal behavior, audio, controls, achievements, saving and level transitions.
- Complete prescribed code generation, hook routing, runtime and gameplay validation checks at the appropriate upstream stages.

### 2. Calling conventions and integration checks

- Complete the upstream calling convention and ABI validation before advancing platform integration.

### 3. Nintendo Switch native backend

- Adapt the validated native renderer to the Switch/deko3d backend following upstream guidance.
- Establish a reproducible Switch build; validate platform resource management and presentation.

### 4. Switch emulator and physical hardware validation

- Test boot, menus, gameplay, portal support, saving and progression.
- Compare against the Windows reference. Verify behavior beyond the historical Ruins transition failure rather than assuming it is resolved.

### Later: performance, features and campaign coverage

- Apply upstream shader variant prediction and other optimization steps at the stages prescribed by the porting guide, using representative gameplay evidence.
- Profile CPU, GPU, memory and synchronization costs on target hardware; evaluate PGO/LTO and other upstream optimization methods.
- Aim for stable 30 FPS on stock Switch hardware, with 60 FPS an enhancement goal subject to timing correctness and measured performance.
- Evaluate interactive figure selection, achievement UI, persistence and full campaign coverage.

See [known issues](known-issues.md) for current limitations.

## Historical roadmap — Dante-derived renderer (archived)

The following priorities describe the original implementation, not tasks to repeat in the fresh port. The legacy build remains preserved as a historical reference.

### Immediate priorities (legacy)

1. Preserve the verified M66 Level 1 experience and M58 rendering baseline as the comparison for future changes.
2. Complete a hardware comparison with the M68 lighting pair verified active before trying another pair. Compare the same scene for texture integrity, lighting and performance.
3. Measure sustained Level 1 performance. Distinguish game and render command work, GPU rendering, copies and synchronization.
4. Diagnose black story scrolls and the missing portal scene separately.

### Rendering and progression (legacy)

- Restore additional lighting pairs one at a time with a reversible configuration. Investigate missing shadows and effects individually.
- Investigate the Ruins transition error using evidence from the failing run.
- Verify save persistence, achievement persistence, additional level transitions and campaign progression.

### Interface (legacy)

- Add an interactive virtual portal menu for figure selection.
- Evaluate reuse of the existing PC achievement viewer and controller navigation for a Switch interface.
