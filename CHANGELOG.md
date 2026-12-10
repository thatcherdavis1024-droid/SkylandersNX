# Changelog

## December 10, 2026 — Windows gameplay and visual fidelity

- Restored missing material state, diffuse and specular lighting, and corrected terrain seams.
- Fixed deferred index-buffer header lifetime problems that could crash gameplay.
- Restored the game's CPU-visible packed depth resolve so the original shadow tile classification works. Shadows are now visible in the tested gameplay scenes.
- Verified gameplay audio, including signal on all six channels during gameplay.
- Completed a 610-second native Vulkan endurance run on the shadow-corrected baseline: 18,014 frames, about 30 FPS, no crash, guest access violation or device loss. A rare material-state rejection still needs investigation.
- Completed the prescribed Step 1 technical checks with conservative floating-point settings retained.
- Fixed a swap counter that was overwriting part of the game's gamma table. The corrected table matches all 768 values in the Xenos reference. Applying the original game ramp improved warmth and contrast without an artificial color filter.
- Tested the gamma-enabled build through cinematics, menus, dialogue, shadows and gameplay HUD in a separate 195-second regression. I'm happy with how the game looks in my manual test.
- Final progression and save/reload testing on the gamma-enabled build remain pending. No new Switch build yet.

## December 9, 2026 — Fresh ReNUT development

- Restarted from a clean ReNUT foundation after the unsuccessful hybrid renderer migration.
- Established a playable Windows emulated-GPU reference; completed Level 1 and reached the Ruins with software portal and achievements.
- Brought up native Vulkan presentation and opening cinematics.
- Corrected Direct3D hook mappings, device state, shader registration, immediate-mode vertex submission, active vertex declarations and indexed drawing.
- Restored the game's original render-target clear operations to eliminate severe white clipping.
- Progressed from distorted geometry and dark environments to playable native Windows scenes. Earlier native gameplay reached Level 2.

## Original Dante-derived Switch milestones

### M68 · Optional lighting pair

- Built an additional lighting pair in a separate optional shader package, keeping the baseline shader ordering intact.
- Both hardware test logs recorded the pair as disabled, so its visual and performance effects remain unverified.

### M67 · Playable baseline review

- Preserved M66 and recorded the memory allocation failure at the Ruins transition.
- Identified graphics work, copies and synchronization as separate areas for performance measurement.
- Reviewed the existing PC achievement and persistence support.

### M66 · First playable Level 1 milestone

- Played Level 1 on physical Switch hardware. The software portal recognized Stealth Elf, controls worked and achievements unlocked.
- Reached the Ruins transition before a game error. The portal prompt appeared without its accompanying scene.

### M60–M65 · Stencil experiments

- M60–M62 identified a texture interpretation problem and modeled possible stencil-test changes.
- M63 verified exact stencil-byte readback on a scratch surface; a separate color sentinel failed the aggregate test. Live scene contents remained unverified.
- M64 verified the corrected input was bound on Switch, but the scene showed no improvement with stencil enforced.
- M65 was inconclusive; surviving logs recorded faults without completed stencil captures.

### M58–M59 · Rendering baseline and regression

- M58 improved lighting with a narrowly scoped stencil workaround, with shadows still incomplete.
- M59 regressed textures during an attempt to restore more lighting variants. I restored M58, which later became the graphics baseline for M66.

See [development history](development-history.md) for earlier work.
