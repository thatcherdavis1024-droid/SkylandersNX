# Changelog

Milestone numbers identify development checkpoints. Test outcomes apply to the configurations described.

## December 9, 2026 · Fresh ReNUT development (Windows)

- Restarted development from a clean ReNUT Ultimate foundation after an unsuccessful hybrid renderer migration. The historical M66 hardware milestone remains preserved.
- Established a working Windows emulated-GPU reference; manually completed Level 1 and reached the Ruins with software portal support and achievement unlocks.
- Brought up native Vulkan presentation and manually verified opening cinematics.
- Corrected game-specific device state and shader registration, immediate-mode vertex allocation and submission, dynamic vertex declarations, and indexed drawing. These changes restored recognizable title screens and 3D geometry in scripted tests.
- Restored the game's original color/depth clear operations, eliminating severe white clipping caused by accumulated scene color in the tested island scene.
- Remaining work includes portal beam intensity, menu alpha and animation accuracy, capture-sensitive guest faults and manual native gameplay verification.
- No ReNUT Switch build or performance claim is made at this stage.

## Historical Dante-derived Switch milestones

### M68 · Optional lighting pair

- Built one additional lighting pair in a separate optional shader package. The baseline shader ordering and matching behavior were preserved.
- Both supplied Switch test logs recorded the pair as disabled. Neither run verified experimental draw submission, so the reported highlight and frame-rate differences remain unattributed. The logs did confirm the baseline stencil workaround and software portal queries.

### M67 · Playable baseline review

- Preserved M66 and summarized its hardware evidence. The Ruins transition error followed a memory allocation failure.
- Documented sustained low performance and identified graphics work, copies, and synchronization as areas to measure separately.
- Documented the existing PC achievement viewer and persistence support as references for future Switch work.

### M66 · First playable Level 1 milestone

- On physical Switch hardware, the software portal recognized Stealth Elf, character controls worked in Level 1, and achievements unlocked.
- Progress reached the Ruins transition before encountering an error. The portal prompt appeared while the associated scene remained missing.

### M60–M65 · Stencil experiments

- M60–M62 identified a texture interpretation problem in the stencil path and described its possible effect on lighting. The host model demonstrated possible stencil-test changes on synthetic inputs.
- M63 verified exact stencil-byte readback on a scratch surface. A separate color sentinel caused the aggregate test to report failure. Live scene measurements remained pending.
- M64 verified on Switch that the corrected input was bound. With stencil enforced, the tested scene showed no visible lighting improvement.
- M65 was inconclusive. Surviving logs recorded application faults and contained no completed stencil captures.

### M58–M59 · Rendering baseline and regression

- M58 established the rendering configuration later used by M66. A scoped stencil workaround improved lighting, with shadows still incomplete.
- M59 introduced a texture regression during an attempt to restore more lighting variants. The earlier rendering configuration was restored. The regression’s root cause remained open.

See the [development history](development-history.md) for earlier work.
