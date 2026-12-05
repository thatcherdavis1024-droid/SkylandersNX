# Development history

Hardware observations come from physical Switch tests. Host validation refers to work checked on a development PC. The early milestone record has gaps, so those milestones are summarized in ranges.

## M1–M26 · Runtime and boot

Early work brought the recompiled game to the Switch runtime. It progressed through guest memory setup, executable loading and early audio and graphics bring-up. Shader translation and native compilation were also tested on the host.

## M27–M41 · Native graphics and interaction

The native renderer progressed from first presentation to interactive menus and visible 3D scenes. Cutscene, text and portal prompt rendering became testable before a reliable path into playable Level 1 was established.

## M42–M59 · Rendering baseline

Render-target and compositing investigations improved texture sampling, visible geometry and lighting. M57 established a working unshadowed lighting pass after shader packaging was corrected. In M58, a stencil workaround limited to that pass produced a visible lighting improvement. M59 attempted additional lighting variants and regressed textures. M58 was restored and later used as the graphics baseline for playable hardware testing.

## M60–M65 · Stencil investigation

M60 hardware diagnostics showed that two guest texture interpretations used the same native depth view. M61 and M62 examined how that could change stencil values and demonstrated possible consequences on the host. M63 hardware testing verified stencil-byte readback on a scratch image. That did not validate the live scene’s stencil contents.

M64 bound a narrow correction on hardware. The tested scene looked unchanged when comparing corrected and uncorrected inputs with stencil enforced. M65 attempted live stencil measurements at several draw boundaries. The surviving logs provide no verified measurements and the milestone remains inconclusive.

## M66–M67 · First playable hardware milestone

M66 reused the existing software portal backend to place a single virtual figure without a selection menu. With Stealth Elf recognized, players could control the character in Level 1 and unlock achievements. The portal scene and story scroll rendering remained incomplete. Testing reached the Ruins transition and stopped at a game error.

M67 preserved the playable configuration. Hardware logs confirmed the portal activity and M58 stencil workaround. They also recorded sustained low frame rates and a memory allocation failure at the transition. The PC achievement interface and the runtime’s persistence support were reviewed for possible reuse on Switch.

## M68 · Isolated lighting experiment

M68 built and validated one optional lighting pair on the host while keeping the baseline shader package and its indices intact. The controlled approach followed M59’s texture regression with broader shader changes.

Both supplied Switch logs recorded the optional pair as disabled, including the run intended to enable it. The baseline portal and lighting draw were still exercised. The reported highlight and cutscene changes remain observations without a verified connection to the new pair.
