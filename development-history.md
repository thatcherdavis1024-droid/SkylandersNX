# Development history

This is the history of my attempts to bring Skylanders to Switch. The early milestones are grouped because the original record has gaps. Windows testing and physical Switch testing are separate milestones.

## Era 1 — My original Dante-derived Switch port

### M1–M26 · Runtime and boot

I brought the recompiled game to the Switch runtime, working through guest memory setup, executable loading, audio and early graphics. Shader translation and native compilation were tested on the development PC.

### M27–M41 · Native graphics and interaction

The renderer progressed from first presentation to interactive menus and visible 3D scenes. Cutscenes, text and portal prompts became testable before reliable playable Level 1 gameplay.

### M42–M59 · Rendering baseline

Render-target and compositing work improved texture sampling, geometry and lighting. M57 established an unshadowed lighting pass after shader packaging was corrected. M58 used a scoped stencil workaround to improve visible lighting. M59 regressed textures while attempting more lighting variants, so I restored M58 and used it for subsequent hardware testing.

### M60–M65 · Stencil investigation

M60 diagnostics showed two guest texture interpretations sharing a native depth view. M61 and M62 modeled possible stencil effects. M63 verified scratch stencil-byte readback, but not live scene stencil contents. M64 bound a narrow correction on hardware without visible improvement with stencil enforced. M65 was inconclusive; surviving logs contained faults and no completed stencil captures.

### M66–M67 · First playable hardware milestone

I finally played Level 1 on my Switch using Stealth Elf through the software portal. Controls worked and achievements unlocked. The portal scene and story scrolls remained incomplete, and the game stopped at the Ruins transition.

M67 preserved that build. The hardware logs recorded low frame rates and a memory allocation failure before the transition crash. I also reviewed the PC achievement interface and persistence support for future Switch work.

### M68 · Isolated lighting experiment

An optional lighting pair was built separately while preserving the baseline shader package. Both hardware test logs recorded it as disabled, so I can't attribute the reported visual or performance differences to the experiment.

## Era 2 — Attempted ReNUT migration (R1–R44)

I tried connecting the old low-level graphics command path to ReNUT. It added complexity without getting recognizable native game imagery. I decided to stop that approach rather than keep building on it.

## Era 3 — Fresh ReNUT Ultimate port

### December 9, 2026 — Native Vulkan bring-up

After ChanseyIsTheBest recommended ReNUT, I started again from the clean upstream foundation using [the original porting guide](https://github.com/ChanseyIsTheBest/renut_nx_ultimate_base/blob/main/docs/porting-a-360-game-prompt.md). The first goal was a playable Windows reference with an emulated Xbox 360 GPU, followed by native Vulkan rendering.

I completed Level 1 in the emulated reference and reached the Ruins. Native Vulkan initially had a black framebuffer, distorted geometry and missing textures. Fixing function mappings, shader registration, vertex declarations, immediate-mode allocation and indexed draws eventually restored recognizable menus and environments. Restoring the original color and depth clears eliminated severe white clipping.

Native gameplay later exposed missing compiled material-state submission, which prevented important lighting passes from contributing. Correcting the original state handling restored world lighting. Further work addressed specular lighting, terrain seams and a deferred index-buffer header lifetime problem. Earlier native gameplay reached Level 2.

### December 10, 2026 — Shadows, audio and the Windows baseline

The missing shadows turned out to depend on the game's CPU-side tile classification. The native renderer needed to copy the packed scene-depth resolve back into guest memory before that work ran. With that dependency restored, all three tested shadowed lighting passes wrote pixels and shadows became visible during gameplay.

Audio was also validated during ordinary gameplay. The shadow-corrected runtime passed a 610-second endurance test at about 30 FPS, along with the prescribed technical validation checks and conservative numerical settings. Full final-runtime cross-level coverage was still missing.

When I compared the game with original Xbox 360 gameplay videos, the colors still felt a little washed out. A matched Xenos comparison confirmed that the native output was brighter on several surfaces. The investigation found that the renderer skipped the guest gamma ramp by default and that a swap counter was corrupting an entry in the ramp. Fixing the counter restored exact agreement with the Xenos table. Applying the game's original ramp brought the colors and contrast closer to the reference.

The gamma-enabled build passed a separate 195-second regression, and I'm now happy with the visuals in my manual test. There are still small measured differences and a rare material warning, so I am not claiming pixel-perfect retail accuracy or complete campaign coverage.

The new ReNUT version is still a Windows build. My original M66 footage remains the verified physical Switch gameplay milestone. At this checkpoint, final manual progression testing and upstream integration were still pending.

### December 11, 2026 — Upstream integration and level-transition stability

The first two upstream integration gates brought 72 changes into the fresh port. During regression testing, rapidly pressing A through the end of Shattered Island repeatedly exposed a billboard use-after-free. A render worker could still reference an action when the game thread returned it to the object pool, leaving an invalid dispatch target.

Several smaller experiments helped isolate the problem. Correcting scheduler idle-read ordering was insufficient, even when the process was restricted to a single logical processor. An earlier correction also incorrectly restricted a legitimate loading-worker submission path and was withdrawn. The emulated Xenos comparison reached the hub, but had visual differences and did not establish equivalent callback coverage.

The final correction waits through the existing guest scheduler before the two identified array-teardown routines begin destroying objects. This is a targeted lifetime correction rather than a general renderer redesign. I wanted to resolve the crash before porting to ARM64 because players should be able to skip dialogue and cinematics without changing how they play the game.

Three manual runs of the corrected native Vulkan build completed Level 1 and entered the Ruins without the original crash, including the single-logical-processor configuration. In the final run, the trace recorded 117 destruction boundaries and two waits on outstanding render work, both returning with zero queued and active work. The applicable final-artifact checks reproduced the accepted validation results, including 19,961 draw comparisons with no differences.

Gate 2 was formally closed after visual, audio, portal and persistence acceptance. The accepted runtime and exact correction are preserved with verified rollback evidence. Remaining potential lifetime hazards and the material-variant rejection are documented rather than treated as resolved. The campaign beyond the tested progression is still unverified.

Step 1 is complete. Calling-convention preparation has accounted for all 90 reported exit-census sites, and the build plan now requires verification of the correction after code regeneration. Final ABI verification is the next checkpoint before native deko3d work. Fresh ReNUT has not yet been tested on Switch.

### December 11, 2026 — Native deko3d and first Fresh hardware gameplay

The final calling-convention checks were completed before native ARM64 bring-up. With the game-specific renderer hooks enabled, the first NRO reached startup cinematics and later playable Shattered Island in Ryujinx.

A purple scene-compositing regression was isolated to the fast draw path's field classification. A pixel-shader pointer write was treated as index state, leaving stale shader and texture bindings active. Correcting that classification restored the post-processing passes and passed repeated cold-cache and warm-cache tests.

The missing shadows had a separate cause. The CPU-visible depth resolve was restricted to a 1.0x render scale, so docked 1.5x rendering left the guest depth destination empty. Mapping the scaled depth samples back to native guest texels restored the readback and visible shadows in manual Ryujinx gameplay without changing the game's shadow classification. The added synchronous readback also made performance substantially worse. A separate upload-cache setting experiment did not demonstrate a safe improvement, and the existing enabled setting was retained.

I then launched the corrected Fresh build on my physical Switch. Opening cinematics, menus, level selection and Spyro gameplay worked. The graphics looked correct in the scenes I tested. The initial loading icon briefly froze and recovered; menu and gameplay frame rates were noticeably low. No crash was observed during that initial session. I have not yet completed the first level or verified the Ruins transition on this build.

This is the first physical gameplay milestone for the fresh ReNUT implementation, separate from M66. The working hardware build is the baseline for further validation, shader preparation, controller improvements and the prescribed optimization sequence. Stable 30 FPS at stock clocks remains the target, not a measured result.

### December 12, 2026 — Hardware progression, depth optimization and PGO/LTO

The first physical Fresh build was only running around 4.8–5.8 FPS in the initial tested workload. The required packed-depth readback was expensive. Cached staging reduced the measured readback time from 95.28 to 36.60 ms, then a block-based copy reduced it to 11.86 ms. These were accepted because the guest data remained correct. The resulting hardware performance improved, though the different gameplay workloads prevent treating every historical FPS figure as a controlled benchmark.

I also integrated the applicable later upstream ReNUT changes. Regression testing uncovered a packaged input script, missing cinematic shader keys and a generated-code postprocessing problem that broke audio. The corrected upstream build restored input, cinematics and sound. Machine-copy and near-exact experiments did not establish sufficient benefit or safety to enable them, and media conversion was deferred.

During the first physical PGO training run, the old level-completion crash returned. The original fix had been staged but not applied to the generated files actually compiled by the updated build. I restored the correction and added checks on the real build inputs and linked executable, including a negative test that rejects missing overlay code. The next normal build loaded my existing save in the Ruins, replayed Shattered Island and returned to the hub successfully. The profiling build repeated that progression; I collected a fresh compatible profile rather than mixing it with the pre-correction run.

The optimized PGO/LTO build loaded its external 1,121-shader GLSL package and completed the first chapter again on physical Switch. The saved progress was updated and the game returned to the Ruins without the original error. All measurements were at stock handheld clocks. The optimized session had a fully warm shader cache, so I excluded compile/blocking and warm-up windows from the comparison.

In the comparable heavy band of 2,800–3,400 draws per frame, median FPS improved from 9.84 to 12.63 (+28.4%), render time dropped from 66.30 to 42.06 ms and GPU time remained close (40.15 to 39.01 ms). The three control and five optimized windows have similar median draw counts, and their render-time ranges do not overlap. The broader heavy sample improved 19.7%, and the smaller-area sample improved 14.3%, reaching a 21.77 FPS median. The smaller-area maximum clean window was 28.19 FPS. These are workload-specific measurements from limited samples; the Ruins comparison remains inconclusive.

Item 9 is accepted. The next stages are packaging and technical handoff, followed by broader performance, portal and campaign work. This is not a release announcement, and sustained 30 FPS is still a goal.
