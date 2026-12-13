# Changelog

## December 12, 2026 — Physical progression and accepted PGO/LTO

- Verified native Switch lighting and shadows. Cached depth staging reduced measured depth readback time from 95.28 to 36.60 ms; block-based readback reduced it further to 11.86 ms in the tested windows.
- Integrated the applicable subsequent upstream changes. Corrected a packaged test-input script, missing cinematic shaders and a repeated generated-code optimization that had regressed gameplay audio.
- Deferred machine-copy experiments, non-exact numerical switches and media conversion where the available evidence did not justify adopting them. Kept conservative settings and rollback artifacts.
- Identified why the earlier level-transition fix had been omitted from the actual compiled generated units. Restored it, added a fail-closed build dependency and linked-artifact verification, and tested that removing the correction stops the build.
- Verified save/reload, first-chapter replay, completion and return to the Ruins on physical Switch with the corrected control. Repeated successful progression on the instrumented build and collected fresh profiling data (592 merged profile files).
- Built and validated the PGO/LTO optimized runtime and external GLSL package. The final optimized physical run completed Shattered Island, rewrote the completion save and returned to the Ruins with audio and no reported fatal dispatch error.
- Accepted clean-window median FPS gains of 19.7% in heavy gameplay, 28.4% in the comparable heavy draw band and 14.3% in smaller scenes. Matched render time fell 36.6%; GPU time was nearly unchanged. Ruins performance remains inconclusive, and 30 FPS is not yet sustained.
- Closed Item 9; final packaging and technical handoff remain pending. No public build released.

## December 11, 2026 — Native Switch gameplay and first Fresh hardware test

- Completed the calling-convention census and preserved the validated render-lifetime correction across regeneration.
- Built the native ARM64 NRO with deko3d; confirmed startup, menus, cinematics and Shattered Island gameplay in Ryujinx.
- Corrected the fast draw path's shader-state classification, which had reused a stale pixel shader and texture bindings. Cold-cache and warm-cache validation passed.
- Restored the CPU-visible packed depth resolve at scaled resolutions. The previous 1.0x-only gate left the docked 1.5x guest depth destination empty; the correction maps scaled host samples to guest texels. Visible shadows were confirmed manually in Ryujinx.
- Preserved the corrected native build and rollback artifacts. A separate upload-cache experiment did not establish a safe improvement; the existing enabled setting remains.
- Launched the Fresh build on physical Switch and reached gameplay with Spyro. Cinematics, menus and level selection work, with visually correct graphics in the tested scenes.
- Recorded low menu and gameplay frame rates and a recoverable startup stall. Hardware FPS, full-level completion and Ruins progression remain unverified. Controller mappings and native shader preparation are upcoming work.

## December 11, 2026 — Step 1 complete; upstream integration validated

- Integrated and preserved 72 upstream changes across Gates 1 and 2, retaining the accepted Windows rendering, gamma and audio corrections.
- Diagnosed a reproducible billboard use-after-free during rapid-A Level 1 completion. Correcting scheduler idle-read ordering alone did not resolve the fault; it also reproduced on a single logical processor.
- Corrected the affected array-destruction paths to wait for outstanding render jobs using the guest scheduler. No input restrictions, arbitrary delays or dropped render work were introduced.
- Completed three manual validation runs of the corrected build, including unrestricted and single-logical-processor execution. All reached the Ruins without the original crash. Drain traces confirmed actual outstanding work was completed.
- Accepted visuals, shadows, gamma, audio, basic software portal support and save/reload behavior for the final PC artifact.
- Repeated the applicable technical validation on the final code state: 19,961 draw snapshots with zero differences, clean applicable routing and indirect-call checks, and healthy audio/threading results. Preserved the accepted runtime, rollback checkpoint and validation evidence.
- Closed Gate 2. The rare material-variant rejection and broader lifetime/campaign coverage remain documented limitations.
- Completed preparation of the Step 2 calling-convention plan, including dispositions for all 90 reported exit-census sites and a mandatory regeneration check to retain the lifetime correction. Final ABI confirmation is next; no new Switch build yet.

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
