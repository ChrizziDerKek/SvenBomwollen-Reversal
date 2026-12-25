# XXX implementation roadmap and handoff

## Continuation: integrated editor authoring

2026-11-25. The user accepted the final XXX checkpoint. The next roadmap stage
has M1 editing/export/playtest, M2 authoring properties, and M3 compact/movable
inspector, reliable cell/object picking, global themes and named multi-level
folder projects implemented. Continue from
[editor progress](../editor/PROGRESS.md) and [controls](../../EDITOR.md).
The older XXX checkpoints below are historical; do not restart their completed
research. All final Debug/Release combined and archival checks pass with editor
coverage added.

## Latest checkpoint: final XXX shipped-feature audit and card awards

2026-11-25. The user explicitly accepted the implemented features as thoroughly tested and feeling complete. Reviewed the remaining research without restarting completed investigations. The remaining shipped gap was Frigida's in-play card reveal and earned-level history; it is now integrated into LevelScene/GameSession with shared gallery metadata and portable atomic progress storage. The intentionally accessible gallery and accepted gameplay animation selection remain unchanged.

Native eligibility/count/level-bit evidence: saved 0x406E20 and 0x4357B0. New narrow original-byte evidence: ui/card-award.asm (0x41F7B0/0x41F800 timer/drawing and initial-count instruction 0x43784E), decoded constants in ui/card-award-rules.json. No new IDA/server setup, inventory/extraction, source asset edits, backup edits, dependencies or subagents.

Scope, supported features, intentional differences, remaining boundaries and the focused new acceptance test: [FINAL_AUDIT.md](FINAL_AUDIT.md). Final Debug/Release application/check builds and all four combined/archival suites pass: 234 shipped maps, 105-map Zwo co-op coverage, and archival 105-map checks. New card captures were visually inspected; runtime formatting and git diff --check pass. Exact logs, binary/evidence/capture hashes and the resolved initial visual-environment failure: [xxx-final-validation.json](xxx-final-validation.json).

This closes required feature implementation for the supplied Zwo/XXX packs, with final automated validation passed and only the new card-notification manual check remaining. No other required shipped feature was identified. The unused Dog bonus remains explicitly uncertified and is not a shipped-map blocker. Do not re-open older historical TODOs without a concrete discrepancy.

Stop after this validated checkpoint. **Next: integrated level editor**, then Sven 004 and the old-format converter. Preserve the current coding standards, shared XXX runtime, source assets and user's accepted extensions.


## Latest checkpoint: M6 weather and in-level help

2026-11-25. Implemented native snow/rain/rising-bubble flags, entry/recurring emission clocks, randomized particles/motion/lifetimes, reserved transient capacity and rendering after the world. Connected committed-cell help IDs, one-based text/layout records, player-one priority, native wrapping and pause/result suppression. Existing classes own these features; Zwo headers/assets/gameplay remain compatible.

Resolved the fourth help-layout word as **font style**, using the original draw call's implicit ECX receiver and font-vector bindings. The previous pseudocode omitted that information. The flag formerly suspected to control weather, app+33748, controls the card-award popup; actual weather comes from header bits 5..7. Reused saved evidence, adding only focused local original-byte disassembly because live 13338 still contains an unrelated BEServer_x64.dll. No server changes, source asset/backup edits, new dependencies or subagents.

Evidence, source coverage and manual instructions: [weather and level help](ui/WEATHER_AND_LEVEL_HELP.md). Final Debug/Release application/check builds and combined suites pass (234 maps, including all 105 Zwo co-op simulations); both archival Zwo-only suites pass (105 maps each). Weather/help captures were inspected, runtime formatting and git diff --check pass. Exact logs, binary/evidence/capture hashes and remaining limitations: [m6-validation.json](m6-validation.json). Weather also continues behind pause, its quit confirmation and results, while characters stay frozen.

Stop after this checkpoint. Next: a bounded **final XXX gap/acceptance audit**, including in-play card-award presentation versus the intentionally accessible collection menu and any user-reported UI differences. Weather and fourth-layout-word meanings are resolved; do not restart their research. Unused Dog bonus and original-game runtime comparison remain uncertified. Then continue to the editor and 004/converter roadmap.


## Latest checkpoint: M4 streaks and playable mermaids

2026-11-25. Connected ordinary animal completion to independent five-second player histories and native streak score/hearts/sound/reveal rules. Wired the existing Mermaid class into normal Sven actions, buffered repeats, equipped-effect rates, interruption/timeout release, exclusive multiplayer ownership, seven-cycle completion, cell transfer and the final score/time reward. Both Zwo and XXX source levels use the shared XXX engine; archival Zwo-only fallback is preserved. No source assets, authored levels or backup files were changed; no subagents were used.

Native evidence, precise comparisons/addresses, implementation boundaries and manual instructions: [streaks and mermaids](actors/STREAKS_AND_MERMAIDS.md). Reused saved exports/assembly throughout. The live server on 13338 currently points to an unrelated BEServer_x64.dll; it was not used as Sven evidence or changed. Preserve the saved research for continuation.

Validation: final Debug/Release application/check builds pass; Debug combined visual and Release combined suites pass (234 maps and 105-map co-op simulations), and both archival Zwo-only suites pass (105 maps each). Native streak/mermaid captures were inspected; runtime formatting and git diff --check pass. Exact logs, hashes and remaining limitations: [m4-validation.json](m4-validation.json). Focused checks cover all eight approach directions on v6/v7, native score buckets/particle capacity/render pass, actual animal completions, exact timer boundary, mermaid lifecycle/rewards/collision, interruptions and player-two ownership/completion. These suites remain the regression baseline.

Checkpoint complete; stop here. Next: **M6 weather/UI parity audit**, using the existing evidence and inventory; do not restart completed controller, item, multiplayer or pack research. Editor integration and the full 004 port/converter follow the completed XXX work. User acceptance should concentrate on natural streak timing and mermaid animations/audio on Garten 02, including two-player play.



## Latest checkpoint: Zwo local co-op enabled

The user authorized the proposed Zwo multiplayer extension. The combined runtime now honors 1 Spieler / 2 Spieler for Zwo as well as XXX episodes. Zwo level files still author exactly one player; a second actor is generated only for two-player play, without changing the files. This is a requested extension, not a claim that original Sven Zwo supported multiplayer.

Implementation:

- GameUi, GameSession and LevelScene choose the enabled player count from the selected mode and shared runtime availability. Archival installs with only Zwo resources retain single-player behavior.
- LevelScene.SpawnCoopPlayer performs a deterministic breadth-first search from the authored spawn using the existing eight movement directions, direction filters, collision/reservation rules and actor occupancy. It avoids water, occupied cells, items and spawners; directional walls may be traversed under the existing movement rules but are never spawn destinations.
- The generated actor is adopted through ObjectManager's existing second PlayerCharacter instance and a free world slot. Authored slots, player one's position and source record-count validation are preserved. No gameplay random draws are added. Pending/unadopted player state no longer creates a phantom occupied cell in LevelGrid.Unoccupied.
- Both players own their initial collision reservations. Existing independent input, item/animal interactions, enemy targets/catches, UFO ownership, teleport effects, result contributions and separate highscore banks are reused. Advance/restart generate the second spawn afresh.
- Impossible custom maps fail clearly if no reachable safe cell or free world slot exists; they are not overwritten and players are not stacked. All 105 supplied Zwo maps have valid placements.

Validation: focused nearest/direction/spawner/pending-player/full-world/no-space cases; generated-player item collection, enemy catch, artifact round trip, real authored teleport, joint animal completion, result contributions, level advance/restart; all 105 Zwo maps load with two players and simulate 30 seconds each, preserving authored data and initial Frigida selection. Existing combined 234-map and archival 105-map suites remain. Debug/Release builds, exact final logs and inspected captures: [zwo-coop-validation.json](zwo-coop-validation.json). No asset/backup edits, subagents or new IDA/inventory work.

Final verification also exposed and fixed an existing flaky test: moving refund icons can round to the HUD Y coordinate. The assertions now distinguish the HUD layer from animated icons; life/refund gameplay was unchanged. Final archival Debug/Release checks pass.

Manual acceptance: choose **2 Spieler**, then a Zwo episode such as **XS / Einleitung**. Check both configured control sets in Steuerung, movement/interactions/catches/teleports, and separate result rows/highscore storage. **1 Spieler** retains the authored spawn alone. Physical two-person keyboard testing remains for the user.

Next after acceptance: return to the remaining full-XXX work (M4 streak/mermaid behavior and M6 weather/UI details); the level editor and 004 port remain later roadmap stages. Stop at this validated extension rather than restarting completed controller/pack research.



## Latest correction: bonus text/clouds and multiplayer marker priority

User-tested bonus/multiplayer integration is working. Fixed three reported rendering details: bonus instruction text is submitted after the overlapping character portrait; bonus animal completion selects the shipped 16-frame anim_clouds_with_flash1 cloud and SfxExplodeFlash; an equipped effect suppresses only that player's identifier, which returns after the effect ends. Normal completion clouds retain their existing selection.

Focused checks assert instruction draw order for all three roles, lightning sprite/sound for all bonus roles/facings, marker replacement for all five equipped effects, preservation of the other player's marker and restoration after expiry. Combined Debug visual/Release checks cover all 234 maps; archival Zwo checks cover 105 maps. Updated Debug/Release application builds and captures are recorded in rendering-corrections-validation.json. No source assets or backup files changed; no new IDA queries or inventories.

**Proposed next task: local multiplayer on Zwo-authored maps.** The shared engine already supports two actors. Remove the menu/session one-player restriction for the combined runtime and generate a second player on a nearby free, walkable cell at load time, preserving source files and authored spawn-count validation. Reuse existing object adoption, owned reservations, bindings, markers, shared results and separate highscore storage. Validate spawn placement, independent movement/interactions/teleports/catches and single-player preservation across all 105 Zwo maps. This extension is not enabled by the rendering correction; it was proposed by the user as the next task. Remaining full-port M4/M6 work stays documented below.



## Latest checkpoint: M5 shipped bonus controllers and M7 playable local multiplayer

The user explicitly authorized implementing the bonus controllers and then multiplayer. This supersedes the earlier stop/wiring-disabled notes below. Both requested stages are implemented in the existing classes; no subagents, dependency replacements, asset edits/moves or backup edits.

- M5: controlled Lars, Broemse and alien movement/standing/walking, directional compound sheep actions, native frame sequences/completion phases, repeat/ownership/turning, two-point action rewards, rising mood and completion contributions. Lars/Broemse bonus actions use the fixed 15 fps for native code 138; alien code 150 uses AlienShaveFrameRate. Reused enemy walk mirroring and parameter-derived speeds (Lars has native 1.2 multiplier).
- Bonus wine/teddy distractions cost five seconds and use bonus-specific frame lists/audio. Bonus artifact starts a local beam and a 1.5-second round finish, without the ordinary UFO. Timeout ends bonus play without starting timeout animal collection. Ending a bonus with animals still present forfeits remaining-time points (0x41BAD8); clearing all targets retains them. Bonus instruction overlay uses the native strings/positions and five-second auto-dismiss or Space.
- Connected first-attempt Frigida completion to bonus unlocking. Campaign advance skips locked bonus maps, enters unlocked maps and returns to ordinary play. Mode decoding is centralized in LevelFile.GetBonusMode. Two-player bonuses force both actors to alien mode.
- M7: GameApp now starts the requested player count and polls each player's configured bindings independently. Zwo-authored episodes remain one-player. Ordinary multiplayer identifiers use native positions, metadata sequences and 20 fps. Existing per-player claims, AI targeting, combat, UFO ownership and scoped effects remain active.
- Splash source/destination pairs and animation clocks are now independent per player. Demon sheep shock the actual caught player and retain/select their pursuit target; reused the existing target/catch helpers and saved sheep controller.
- Per-player completion accounting feeds result rows and a separate multiplayer highscore bank. Shared time, score, lives and damage insurance remain shared. Shared XXX results convert time x2 / animals x10 / lives x10 for both map formats; bonus rounds omit the life bonus. Native per-player decrement ordering in 0x41BA90 is preserved, including decrementing both positive contribution counters on a shared conversion tick.

Evidence: [bonus and multiplayer implementation](modes/BONUS_AND_MULTIPLAYER.md). Reused existing controller, renderer, descriptor, session and config exports. Focused additions: 0x416f00.c (direction compatibility) and 0x407c60.c (demon pursuit). No renewed pack inventory/extraction. Native SfxLarsFoundSven is absent in the shipped XML; that optional event remains silent rather than substituting another named cue.

Validation status and exact logs/hashes are in [bonus-multiplayer-validation.json](bonus-multiplayer-validation.json). Focused checks cover all three roles/four sheep facings, frame timing, motion, distractions, artifact/timeout, bonus intro, campaign unlock/skip/return, forced two-alien mode, destination contention, identifiers, independent splashes, player-two demon shock, simultaneous combat/life insurance, shared results and separate highscore persistence. Combined suites also simulate all 234 shipped maps; archival suites protect the 105 Zwo-only maps. Captures were inspected for bonus actions/intros/artifacts and multiplayer results.

Next: user acceptance of real keyboard two-player play and original-game comparison of bonus animation offsets/mirroring, interruption/timeout edges and concurrent interactions. M4 streaks/mermaid integration and M6 weather/UI details remain separate full-port work. The unused Dog bonus mode has movement scaffolding but no shipped maps and is not certified. Passing reconstruction tests is not a native runtime parity recording. Do not restart completed inventories or normal-controller research.



## Latest checkpoint: item rendering regressions fixed; M7b enemy targeting/catches complete

2026-11-21. The user reported the second rocket launching the speed marker and artifact pickup beaming Sven without a visible UFO, then authorized continuing multiplayer. Both rendering regressions are fixed, and the next bounded multiplayer checkpoint is implemented. Source assets and the backup remain untouched; no subagents were used.

- Repeated rocket now launches the actual rocket from icons.bmp, frame 0, while retaining the existing launch trajectory and shared multiplier. The private speed marker stays above Sven. The old transient symbol_power/aFirework binding was unsuitable for the user-observed launch; its constructor reference is preserved as evidence rather than described as proof of the desired rendered image.
- XXX flag bit 0 enables UFO rendering; it does not hide the ship. Fixed v7 decoding while retaining v6 polarity. Corrected test fixtures and checked both flag values plus ship/shadow draw commands during complete v6/v7 artifact round trips. Captures now occur during beaming rather than while the arriving ship is still offscreen.
- M7b: all four enemies use their specific native idle/step-boundary selectors. Farmer notices active interactions; walking dog prefers active interactions then proximity; idle dog/girl/alien use proximity. Hunting retains the chosen player during unfinished steps; sleep/wake checks can select either player. Distractors retain priority.
- Catches select the actual neighboring player from owned occupancy, in native facing-cell order; an unavailable first occupied neighbor stops the search. Combat, interruptions, equipped-effect loss, rendering and restoration run in the caught player's scope. Concurrent fights finish independently and feed the existing shared life-hit bookkeeping.
- Native evidence: saved 0x4012A0/0x402230/0x403200/0x405D40 controllers; 0x403D60/0x403E60 selectors; 0x4044F0/0x404B00/0x418890 catch/availability helpers. New 0x4044f0.asm confirms the unusual NE fallback to west at 0x404948..0x40499C. UFO polarity follows 0x430647..0x43065D and renderer 0x412270 case 38. Focused IDA reads only; no renewed inventory or asset extraction.

Validation: Debug/Release application and check builds pass; Debug combined visual and Release combined tests pass, including all 234 maps and focused multiplayer notice/catch/ownership/concurrent-fight checks. Both archival Zwo-only suites pass, including 105 maps each. Rocket and UFO captures were visually inspected. clang-format dry-run and git diff --check pass. Exact logs/hashes: [m7b-validation.json](m7b-validation.json).

**Two-player mode is still not enabled in the normal menu.** Next checkpoint is input/session wiring and player identifiers for ordinary XXX maps, together with an explicit approach to unsupported bonus transitions. Remaining M7 work includes player collision/teleport ownership audit, shared-session simultaneous damage/refund checks, contribution/results/highscore routing, and M5 bonus controllers. Zwo-authored maps retain their single authored spawn. Do not simply pass the menu player count into GameSession and claim full multiplayer. Reuse [multiplayer status](modes/IMPLEMENTATION_STATUS.md) and existing evidence.


## Latest checkpoint: M2c complete, M3 core complete, M7a foundations started

The user's latest instruction explicitly authorized both the interaction audit and XXX items in this session, and optionally starting multiplayer after validation. Earlier single-checkpoint stop notes below are historical. No subagents were used; all source assets remain in assets/ZWO and assets/XXX without edits/moves, and the backup was not modified.

Completed:

- M2c: per-animal player ownership/claims, consistent completion/interruption release, pending completion phase versus animation advance, same-frame action-animation start, latched rates, correct ordinary XXX scores and first-attempt Frigida score, and native whistle-interruption recovery. Applied to both level formats through the shared runtime.
- M3 core: deterministic shared gift chain/pitches and damage/non-gift reset; double-rocket shared multiplier with independent timer; double-slow enemy movement/walk-rate effect; repeated stink/flower global moods (retaining the user's other-animal extension); typed native transient particles/cues; frequency-aware audio events with verified Zwo DLL ABI.
- M3 UFO review: metadata frame lists for beam/up/down, same-update beam/landing draw refresh, correct looped theme sound, owned-animal exclusion and correct player-specific return, including player two.
- M7a foundations: native proximity/activity selector APIs, per-player depth/compound/meter/equipped-effect rendering, contention and shared-score tests. **Two-player menu/session wiring remains disabled**; enemy retarget/catch timing, simultaneous collision/damage, player identifiers, results/highscores and bonus modes are not finished.

Evidence and continuation: [normal controller](player/README.md), [item/audio/UFO rules](items/README.md), [multiplayer remaining work](modes/IMPLEMENTATION_STATUS.md). Reused prior addressed exports; three focused IDA reads (one original Zwo controller export, XXX interruption jump table and matching turn table) plus a local static inspection of the existing Zwo audio DLL. No repeated inventories/extractions or DLL replacements.

Final validation: Debug/Release application and check builds pass. Debug visual/Release combined checks pass, including all 234 shipped-map simulations, interaction phases/ownership, gift pitches, repeated pickups/particles, full UFO round trips and multiplayer foundations. The pitched native sample plays successfully. Both archival Zwo-only suites pass (105 maps each), including Debug native visual/audio and looping-UFO checks. New captures were visually inspected. Formatting and git diff --check pass. Detailed logs/hashes: [extended-validation.json](extended-validation.json).

Next session: first accept/manual-test this checkpoint (gifts, repeated pickups, UFO landing and interruptions), then either continue M4 streaks/mermaid or wire M7 enemy-specific targeting/catches/input after consulting the existing native functions. M5 bonus controllers/progression and complete multiplayer results remain required before claiming the full XXX port. The existing RecordAnimalCompletion bonus-unlock hook is not yet connected to ordinary animal completion; avoid enabling unsupported bonus controllers during unrelated cleanup. Do not restart completed normal-movement/item research.


## Active extended work: M2c interaction audit, then M3 items

The user authorized continuing across these checkpoints in this session and optionally beginning multiplayer after confidence/validation. Earlier instructions to stop after a single checkpoint are superseded for this turn. No subagents; source assets/backup remain unchanged.

M2c implementation and Debug combined checks pass: explicit per-animal player claims/release; interruption clears pending completion/ownership; XXX ordinary score is 2 normally, 4 with rocket, 0 slow, 8 alien (`modes/0x417ac0.c`), not the legacy Zwo 1/3/0/10. Animation rates latch at action start (`0x417BC0`, `0x419D2E`). `actors/0x40aa10.c` changes active interaction/kick/Frigida into completion states 2/9/13/11 after resetting the frame to the sequence's first entry; the following controller update applies mood/score/release. PlayerCharacter now preserves that pending completion. Whistle/electric recovery stay immediate. `0x40CC80` is transient particles, not the primary player animation updater; use `0x40AA10`/`0x40ED30` for that boundary.

Added tests for v6/v7 lock/score/phase behavior, mid-animation equipped-effect changes without retiming, interruption of a pending completion, and simultaneous claims/release between two player objects. Existing full animation/movement/UI/repeat checks and 234-map simulation pass (`runtime/m2c-debug-checks.log`). This is not multiplayer UI/AI certification.

Next within this authorized session: verified XXX gift chain and repeat-pickup/shared effects, followed by UFO compatibility review. Final Debug/Release status will be recorded after item changes.


## Latest checkpoint: M2b2 native player movement and collision ownership

Implemented the saved XXX movement transitions for **both source level formats**. Opposite-arc input reverses an unfinished step toward its base; perpendicular requests finish the current tile before turning. Key release completes the current step. Walking sprites follow actual motion rather than the newly requested facing.

- Added explicit PlayerMotion state and committed-base offsets in PlayerCharacter. Verified old-sign/strict-outer versus inclusive-zero x87 comparisons in a single focused IDA assembly export, `player/0x418140.asm`. Reused all other saved research; no subagents or renewed inventory work.
- LevelGrid tracks player owners for base/reserved cells. Commit, reversal, teleport and interruption release the owned reservations; directional base walls restore correctly. Animal completion refreshes ownership at the relocated player position. Two-player owner isolation is tested, without claiming multiplayer gameplay support.
- Applied native source direction filtering before movement and repeat checks. Player action/movement now runs before NPC updates. Moving-frame action presses expire; blocked movement allows the normal animal action.
- Kept implementation in existing classes and coding conventions. Source assets and backup remain untouched. Zwo-only archival resources retain their fallback; the combined game always uses this XXX controller regardless of pack edition.
- Tests cover all 64 transitions in both formats, all four direction masks/eight inputs, sprite facing, boundary rounding, corner/diagonal paths, interruption cleanup, blocked/moving actions, filtered repeats and reservation ownership. Existing frame sequences/repeat/control/menu tests and all 234 map simulations pass.

Native addresses, the transition reasoning, validation limits and continuation instructions are in [player/README.md](player/README.md). Validation: Debug/Release application and check builds pass. Combined Debug visual/Release checks pass, including native movement matrices, player animations, queued repeats, menus and 234-map simulation. Both archival Zwo-only suites pass (105 maps each). `git diff --check -- rebuild` passes. Detailed results/log hashes: [m2b2-validation.json](m2b2-validation.json); logs runtime/m2b2-*.log.

**Stop after this checkpoint.** Next is the remaining normal-controller audit (M2c): interaction target/ownership and action/animation phase boundaries. Resolve specific discrepancies against the saved exports; do not restart movement research or begin M3 items before closing that audit. M3 items/beam lifecycles, M4 streaks/mermaid, bonuses and multiplayer remain open.


## Latest checkpoint: M2b1 shared XXX runtime and player animation descriptors

User-approved policy change: **Zwo and XXX levels use the same XXX gameplay runtime**, including controls, actor behavior/resources and animation sequences. Preserve level/scenery data and pack identity, not the old Zwo controller. Historical edition-specific gameplay policies below are superseded. The resource fallback for installs without XXX data is selected once from available assets, never by the source map.

- GameData.GetGameplayEdition() is the shared selector; LevelScene's field/accessor explicitly names gameplay. GameSession sound selection and GameApp bound controls use the same selector. Parsing v6/v7, scenery and player-record validation still follow source content.
- PlayerAnimation/SceneResources.PlayerFrames integrate the native XML descriptors into the existing classes. PlayerCharacter uses descriptor lengths for whistle, kick, Frigida, walk, blink and electric-shock frames/completion. Initial action sprites render immediately. Frigida equipped rates are covered. No separate XXX controller/resource files were introduced.
- Shared-catalog simulation found and fixed a combat audio reference to Zwo's obsolete alien probe filename; combat requests now use named metadata.
- Both real catalogs load and simulate with XXX resources; 234 maps checked. Added frame-by-frame tests across v6/v7 fixtures and retained action-repeat/control/menu regressions. The existing Zwo-only suite also remains available to protect archival fallback behavior.
- Reused saved research only; no new IDA queries, no subagents, no asset/backup changes. See [player evidence and remaining work](player/README.md).

Validation: Debug/Release application and check builds pass; Debug visual/Release combined checks pass, including the full player-sequence tests and simulation of all 234 shipped maps. Both archival Zwo-only suites pass (105 maps each). Detailed results/log hashes: [m2b1-validation.json](m2b1-validation.json). Logs are runtime/m2b1-*.log. `git diff --check -- rebuild` passes. No original-game runtime parity claim follows solely from these reconstruction checks.

**Stop after this checkpoint. Next: M2b2 native mid-step movement and reservations/ownership**, with saved 0x4164C0/0x418140/0x41B3B0 as the starting point. Movement/action priority, direction-mask filtering and update phase parity remain open. M2 is not complete; M3 items/beam lifecycles, M4 streaks/mermaid, bonuses and multiplayer remain later work. Apply every new behavior to both source level formats.


## Latest checkpoint: M2a ordinary action input boundaries - 2026-11-19

Completed the bounded input/repeat sub-checkpoint; **M2 as a whole remains incomplete**. Next is M2b native movement/occupancy, not M3 items. Detailed native addresses, saved exports and limits: [player controller evidence](player/README.md).

- PlayerCharacter now owns input arming/queuing instead of LevelScene mutating its private action state. XXX requires release before the first action; holding never auto-repeats. Zwo keeps its existing input behavior.
- XXX queued ordinary animal/Frigida repeats check the requested direction at completion, matching native `0x417000`. Tests cover seven animal kinds, four facings and nine direction choices, plus held-at-entry/held-key cases and a separate Frigida matrix.
- Menu eyes retain the last valid logical cursor position when it leaves the viewport/window (including FSR black bars/minimize sentinel). UI hit testing still receives the invalid coordinates. Tests cover invalid coordinates, outside clicks and valid re-entry across all three menu families.
- Updated coding rules/formatter for same-line lambda opening braces and explicit nested-loop bodies. Applied those formatting changes to owned code/tests; empty bodies remain `{}`. Vendor FFX headers, source assets and backup are untouched; no subagents.
- Reused saved native action research. Only the missing movement/helper exports were added to player/ for the next checkpoint. Float-sign branches, mid-step turns, reservations/ownership, movement/action priority, update phase order and legacy player animation tables still need M2b verification/implementation. Do not claim full normal-controller parity yet.

Validation: Debug/Release application and check builds pass. Both full Zwo suites pass (all 105 maps simulated per configuration). Combined Debug visual and Release edition checks pass (all 234 shipped maps initialize, 39 cards, controls, menus, new input/repeat matrices). Native menu capture `runtime/checks/9808-5170656/menu-eyes-edge.bmp` was visually inspected; out-of-window/re-entry behavior is asserted at draw-command level. Detailed results/log hashes: [m2a-validation.json](m2a-validation.json); logs `runtime/m2a-*.log`. `git diff --check -- rebuild` passes. No full native runtime movement parity claim is made.

Manual follow-up: move the cursor outside a menu window/into FSR black bars and back; check that eyes hold and resume smoothly. In a XXX normal level, hold action across entry (release once to arm), then queue another press during an ordinary interaction: no direction/compatible direction repeats, opposite direction cancels at the boundary. Zwo should retain its familiar controls. Stop here; M2b is the next fresh-session checkpoint.

Updated 2026-11-19. This is the continuation entry point. Reuse the evidence linked below; do not restart the completed inventory or native investigations.

## Latest checkpoint: M1c common HUD and menu details

2026-11-19 edge-only follow-up: corrected the two inverted floating-point clamps in AppendMenuEyes. Native `0x423052`/`0x4230FA` cap the left eye's X and top eye's Y at zero (`min`, not `max`). Assembly retained in `ui/menu-parity/eye-clamp-asm.json`. Existing corner tests were corrected and screen-edge attachment assertions added. Debug/Release game builds and `--edition-visual` pass; logs `eye-edge-*.log`, capture `runtime/checks/17784-7725906/menu-eyes-edge.bmp`. No other features changed; M2 remains unstarted.

Completed the screenshot-driven presentation checkpoint before M2. See [menu parity evidence and validation](ui/menu-parity/README.md).

- User-approved change: use the shared XXX HUD/font/icon presentation for both Zwo and XXX levels when XXX assets are present. Zwo-only installs retain their fallback. World assets and gameplay rules remain edition-specific.
- Restored all five cursor-driven eye/tentacle layers on menus from saved native formulas and six-frame source sheets.
- Restored all four enemy catch previews and distraction objects at native help anchors, including the Girl's mirrored binding.
- Requested one-/two-player selection now drives the menu heading, Sven portraits and coloured identifiers independently of a highlighted pack's gameplay restriction. Fixed switching between these menus. Actual multiplayer gameplay is still pending.
- Debug/Release game/check builds and combined checks pass; all 105 Zwo gameplay regressions pass. New tests cover eye transforms/layering, both header modes, mode toggling, native preview frames/mirroring and shared HUD coordinates. Final results are in `ui/menu-parity/validation.json`.
- No assets or backup were changed; no subagents. Stop here. **M2 normal Sven action core remains next.** Mermaid streak-trigger/reveal/interactions remain M4, so they are not ready for manual acceptance testing yet.

## Previous checkpoint: M1b manual-test corrections

Completed the follow-up fixes before M2. Details and native evidence are in [UI/render corrections](ui/render-corrections/README.md). The two native IDA servers remain the sources for specific unanswered questions; no subagents were used.

- Fixed new-animal marker array bounds and native offsets, equipped marker anchoring during compound interactions, exclusive FDD glyph bounds, XXX HUD coordinates and centered bonus counters.
- The marked Garten 02 collision was **dormant mermaid occupancy**, not player 2; clearing it on load and restoring it upon emergence are regression-tested.
- Episode labels now show only their episode names. Verified that XXX's **39** cards already include all **33** Zwo poses plus six new ones. Added coverage checks without duplicate cards; Zwo-only collection remains 33.
- Rebuilt the Steuerung layout and connected key capture, cancellation, persistence and single-player gameplay input. Player 2 settings persist, but multiplayer still does not run. Zwo legacy controls stay intact until player 1 is customized.
- Debug/Release game builds pass. Debug full Zwo regressions and native visual/audio suite pass. Combined checks pass for all 234 maps plus the targeted corrections and all 39 animated card pages. Final optimized check status is recorded in `ui/render-corrections/validation.json`.
- Source assets and `rebuild_working_copy` remain untouched. M2 has **not** started. Resume with normal Sven's native action core, not more inventory work.

## Scope and workflow

- Current policy: use XXX gameplay/character resources for all Zwo/XXX levels in the combined game. Preserve source level/scenery data and episode identity. Multiplayer remains a later milestone.
- Use the user's `assets/ZWO` and `assets/XXX` directories in place. Never modify `rebuild_working_copy`; retain useful older research in this directory.
- Follow `rebuild/AGENTS.md`. Integrate behavior into the existing classes and source files rather than parallel `Xxx*.cpp` implementations.
- Work on one validated milestone at a time. No subagents for this stabilization pass.

## Current milestone M1: stabilize the integration foundation — complete

Completed and validated. Debug/Release application and check builds pass; existing Zwo regressions pass; combined catalog/v6-v7 parsing and resource/UI smoke checks pass. Work stops here as requested. These checks establish integration, not full XXX gameplay parity.

Initial audit: the check target compiles but fails to link because new actor implementations were never included. Gameplay, rendering, UI, data loading and per-player state are partially integrated. Previous isolated UI validation is documented in `ui/Implementation.md`; it is not a complete application validation.

## Existing progress

| Area | Status before stabilization |
|---|---|
| Original archive inventory/extraction | Complete: 129 XXX maps in five packs; report retained, extracted data is now in the user's assets/XXX; all 954 original payload hashes match |
| Native actors and v7 layout | Substantial verified research; `actors/README.md`, addressed C/assembly exports and `level-evidence.json` |
| Native modes/items/session | Substantial research; `modes/README.md` and addressed exports |
| XXX UI/fonts | M1b corrects glyph bounds, native control/number layouts, short labels and all 39 cards with verified Zwo coverage; single-player bindings work/persist. Menu details and multiplayer input remain incomplete |
| Dual-edition GameData/catalog | M1 complete: current asset layout, metadata, strings, sounds, sprites, unique pack IDs and case-insensitive tileset lookup; all 234 maps load |
| v6/v7 LevelFile | M1 complete: flags, separate packed help IDs/spawners, all four v7 layout words, v6 layout defaults and truncated-extension rejection; help rendering remains open |
| Scene resources | M1 complete for loading: XML descriptors/frame lists integrated into SceneResources.cpp; full animated gameplay correctness remains open |
| Animals/mermaid/emitters | Partial classes and catalog registrations; not full player interaction integration or native parity validation |
| Per-player state | Partial scaffolding only: player instances, scoped state, powerups/combat; controls, rendering, targeting and simultaneous interactions incomplete |
| Normal Sven / bonus controllers | Not ported: player still uses legacy Zwo controller; Farmer/Girl/Alien bonus modes not implemented |
| XXX items, streaks, progression | Not complete; Zwo rules still used in several places |

### M1 integration changes

- Removed parallel `XxxResources.cpp` and `XxxActors.*` files. SceneResources owns edition resource initialization; AnimalCharacter.cpp/Characters.h contain mermaid behavior; LevelEffects.cpp/.h contain particle objects. Cell/state enums extend the existing domain headers.
- Fixed missing actor linkage and narrowly scoped class access. LevelScene now owns LevelFile on the stack, including on failed loads.
- Both edition folders are read without source edits/moves. Runtime deployment copies that layout; the redundant generated-data deployment source was removed. Legacy flat Zwo data roots still work.
- XXX actor word +16 contains byte-sized mirroring and species metadata, not a single render-pass DWORD. Treating the whole word as a pass skipped penguins, turtles, rabbits, mermaids and some other records. Scene creation now separates those meanings. Evidence: saved `actors/0x40ee00.c` constructor and all-pack record inventory. Scenery keeps its own pass handling.
- All single-player maps retain one player; optional mermaids/emitters do not count as completion targets. New edition-only actors cannot be debug-spawned into Zwo. Free-slot selection protects every player and interaction reference.
- Menu/highscore music resolves the theme's Tune01/Tune02 metadata instead of Zwo-only filenames. Updated fixture/deployment tests for the new layout.
- Existing multiplayer scaffolding is retained, **not certified**: RunGame still supplies legacy single-player input and does not apply GameUi's control/mode hooks. A visible two-player menu choice is therefore not proof of multiplayer support. Do not release this milestone as a finished XXX port.

### Older research preserved

`../legacy-backup/manifest.json` records 99 unique research files, ten older top-level notes/validation/export files, and six older tools. All **115** archived files match the source SHA-256 hashes. Nothing in `rebuild_working_copy` was modified. This preserves the useful older compatibility/004 research and backport/analysis tools before the user removes that backup; it is not a backup of the old binaries/game source.

The restored compatibility report is `../legacy-backup/compatibility/REPORT.md`. Treat it as historical evidence; current XXX addressed exports and corrections take precedence. Archival scripts may reference the original workspace paths; they are preserved as evidence, not newly certified tooling.

## Verified native behavior / evidence map

Addresses below are **SvenXXX.exe**, SHA-256 `c561271558cf77f75f5f20397edb12753beee7c1cf8fde3e7122f88637a96542`, IDA port 13338. Zwo uses port 13337. Descriptive labels are research labels, not original source names. Prefer saved C/assembly exports before querying IDA again.

- `0x440EF0` level loader, `0x44100C` v7 extension read: version 6/7; v7 adds 256 four-int records (4096 bytes) after the 256 100-byte object records. Defaults `{ 0, 0, 400, 2 }`; fourth field meaning unresolved. `0x4437D0` wraps text against an absolute right edge and treats `#` as line break.
- `0x40EE00` object creation; `0x40AA10` primary updates; `0x412270` drawing; `0x430490` target counting. Kinds 25/26/27 = penguin/turtle/rabbit completion targets; 28 = optional mermaid; 43/44 = persistent bubble/yellow emitters. `0x411050` allocates transient slots 256..383, kinds 543/544; `0x40CC80` updates these effects.
- `0x426650` resource binding; `0x4311A0` animation descriptors. XXX uses named XML sprites/frame lists and Unicode `.fdd` font rectangles, unlike Zwo strip fonts. Preserve original malformed CP1252 XML and repair only in memory.
- `0x4194F0` normal Sven interactions/items; `0x41B3B0` movement. `0x417000` repeat-facing compatibility. `0x41F380` interaction streaks/mermaid reveal. Mermaid completion grants score and **time**, not lives (`0x41E850`).
- `0x403E60` nearby-player selector: strict square range, squared cell distance, ties select player 2; disabled in bonus modes. `0x403D60` active-interaction selector.
- `0x41D060` session loop: shared campaign score, lives and time; player actions/equipped effects are individual. Level flags bits 1..4 select Farmer/Dog/Girl/Alien bonus controllers, highest set bit wins; two-player bonus mode becomes Alien. Shipped maps include 16 Farmer, six Girl and two Alien bonuses; no Dog bonus maps.
- `0x4189C0`/`0x4190E0` Farmer, `0x415A80`/`0x416170` Girl, `0x4150D0`/`0x4157E0` Alien bonus action/movement. `0x41BA90`/`0x41BE70` completion/results. Bonus entry requires uninterrupted first-attempt Frigida in the preceding normal map; locked bonus maps are skipped. Bonus artifact ends the round instead of invoking normal UFO behavior.
- XXX gift pickup chain is deterministic +5/+10/+15/+20/+25 seconds; non-gift resets it. Double rocket and double slow mushroom activate shared effects. See pickup branches in `modes/0x4194f0.c`; do not substitute Zwo random gift rules.
- Native shared UI button/help/score/arrow dimensions and title coordinates: `ui/Implementation.md`, `ui/seeds.json`, saved UI exports. UI research lists remaining parity gaps explicitly.

## Remaining milestones (after M1)

Each numbered item is a separate checkpoint. Where a controller/interaction group is large, finish one named sub-checkpoint and stop; do not attempt all of the remaining port in one turn.

1. **M2 normal Sven action core (M2a/M2b1/M2b2 complete; M2c interaction/phase audit next):** inspect the existing PlayerCharacter integration against saved `0x4194F0`/`0x41B3B0`; implement ordinary single-player movement/action/repeat transitions and ownership, with focused tests plus Zwo regressions. Do not bundle item stacking, weather, bonus controllers or multiplayer into this checkpoint.
2. **M3 XXX items/effects:** deterministic gift chain, repeated pickups/shared effect timers and ordinary UFO integration; handle one verified item family at a time.
3. **M4 animals/streaks:** validate small-animal animation/removal semantics and directional interactions, then native streak bookkeeping and mermaid reveal/repeat/completion.
4. **M5 bonus campaigns:** first unlock/skip/end/scoring transitions; then Farmer, Girl and Alien controllers as separate validated sub-checkpoints. Include Dog bonus support only after its behavior is established even though no shipped map selects it.
5. **M6 help/weather/UI integration:** native help marker/layout rendering, verified weather and remaining UI parity details. Single-player control capture/persistence was completed in M1b.
6. **M7 local multiplayer:** separate checkpoints for input/mode wiring, player rendering/ownership, AI selectors/collision and concurrent interactions/effects/results. Zwo remains single-player.
7. **M8 parity/release validation:** all shipped packs and interactions, sound lifecycles, menus/cards/title details, screenshots and portable runtime deployment. Then document full XXX support.

## Unresolved questions / limits

- Fourth help-layout word and weather flags were resolved in M6; consult ui/WEATHER_AND_LEVEL_HELP.md. Audit only the remaining ambiguous branches against saved assembly.
- Native treatment of inconsistent supplied animation bounds (Girl walk frame 8 versus eight rows; demon headbang frame 22 versus 20 rows). Do not silently claim invalid frame clamping is native behavior.
- Multiplayer retarget timing, concurrent object ownership, per-player contribution/history and bonus timers need implementation-level verification.
- Native card unlock persistence/secret-card policy, zoom and menu easter eggs remain incomplete. Existing rebuild allows included cards by policy.
- No runtime native parity claims follow solely from decompilation or console sound logs.

## Compilation / validation

All commands below ran successfully on 2026-11-18 in the current workspace. Logs are under `rebuild/runtime`; structured results are in `milestone-1-validation.json` beside this document.

| Check | Result / evidence log |
|---|---|
| Debug application build | PASS, `milestone-debug-build.log` |
| Release application build | PASS, `milestone-release-build.log` |
| Debug check build | PASS, `milestone-build.log` |
| Release check build | PASS, `milestone-release-check-build.log` |
| Debug full Zwo suite + native visual/audio checks | PASS, `milestone-zwo-visual.log`; all 105 maps simulate for 30 seconds each; UI captures in `checks/16072-1472265`; UFO loop verified past six seconds |
| Release full Zwo suite | PASS, `milestone-zwo-release.log`; all 105 maps simulate |
| Debug/Release `--editions` | PASS, `milestone-edition-checks.log` / `milestone-edition-release.log`; all 234 maps instantiate with valid initial draw frames, native target counts and one player; v7 layout/help decoding and truncation checks; both edition sound paths; XXX fonts/UI/five help tabs/39 cards/results |
| Relocated Release game | PASS, `milestone-portable.log`; FSR rendering, embedded shaders, asset preservation/explicit refresh and non-destructive save migration |
| Release launch using repository assets directly | PASS, `milestone-title-launch.log`; FSR title capture `milestone-xxx-title.bmp` visually inspected |
| Project hygiene | PASS: no duplicate source/header entries in either vcxproj; `git diff --check -- rebuild` clean |
| Data/research preservation | PASS: 954/954 original XXX asset hashes; 115/115 archived research/notes/tools hashes |

No new IDA queries or subagents were used in M1. No new native behavior was invented to make the checks pass. The XXX check is deliberately an **initialization/UI smoke check**, not an animated campaign/bonus/multiplayer parity claim. Known inconsistent native animation frame lists remain unresolved and unaltered.

### Resume efficiently

Read this file and `rebuild/AGENTS.md`, inspect only the changed source relevant to M2, then consult the saved addressed exports. Do not re-extract assets or repeat the complete native inventory. Use IDA 13338 (XXX) / 13337 (Zwo) only for a specific unanswered question; the direct helper is `IdaQuery.py` (the older REA adapter was incompatible with the modern IDA tool catalog).

From the repository root:

```powershell
& rebuild/Build.ps1 -Checks
& rebuild/bin/Win32/Debug/Sven2Checks.exe
& rebuild/bin/Win32/Debug/Sven2Checks.exe --editions
```

These test commands isolate their generated fixtures under runtime; they do not edit source assets. Only broaden to visual/portable checks when the next milestone affects those areas. Update this document with the completed sub-checkpoint, evidence and exact validation, then stop for a fresh session.
