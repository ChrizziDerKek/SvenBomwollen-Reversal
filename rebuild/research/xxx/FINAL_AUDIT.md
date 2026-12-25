# Final XXX shipped-feature audit

## Result and scope

The user accepted the implemented gameplay, multiplayer, menus, weather and tutorial behavior as thoroughly tested and feeling complete. This checkpoint closes the remaining documented shipped-feature audit and adds the missing in-play Frigida card award. It does not reopen accepted mechanics or restore intentional project differences. Final automated results and exact binary/log hashes are retained in xxx-final-validation.json; the new card reveal remains a focused manual acceptance item.

The supported target is the combined **105 Zwo + 129 XXX shipped maps**, using the shared XXX engine and single/two-player modes. This is a feature-complete reconstruction of those supplied packs, not a claim that every unused executable branch or every frame of a native runtime recording has been reproduced.

## Completeness review

| Area | Status / retained evidence |
|---|---|
| Pack catalog, assets and source formats | Both catalogs load by default; v6/v7 decoding, scenery/metadata, secondary spawn handling, UFO flag polarity and all v7 help records covered. Source assets remain in assets/ZWO and assets/XXX; runtime folder data remains portable. actors/README.md and format checks. |
| Shared player behavior | Movement transitions/reservations, buffered repeats, direction compatibility, whistle, kicks, Frigida, compound animation phases, interruption and markers implemented and accepted. player/README.md and M2/M4 checkpoints. |
| Animals, enemies and items | All actor/item types present in shipped packs registered; target accounting, demons, mermaids, emitters, four enemy controllers, distractions and target/catch ownership, equipped/shared effects and complete UFO round trips covered. actors/, items/ and M3/M4/M7 evidence. |
| Local multiplayer | Separate configured inputs, actors, reservations, interactions, markers, teleports, effects, catches and contributions; shared score/lives/time; separate highscore bank. Safe generated second spawn for Zwo is the authorized extension. modes/ZWO_COOP.md and modes/BONUS_AND_MULTIPLAYER.md. |
| Bonuses and progression | Shipped Lars, girl and alien controllers, instructions, item exits, timeout/score rules, Frigida unlock and skip/return, multiplayer two-alien mode implemented. The unused Dog bonus controller has no shipped maps and remains outside certification. |
| Menus, HUD, scores and text | XXX theme, all menus/bindings, highscore/gallery, glyph metrics, tabs, hover states, eyes, pause/quit/results, shared HUD font, score/life/timer behavior and result rows accepted. UI research and presentation checks. |
| Weather and help | Snow/rain/bubbles, native clock/random formulas, transient capacity and render pass; committed-cell help IDs, four fonts, native wrapping and player priority; atmosphere and popup timers continue behind pause/results. ui/WEATHER_AND_LEVEL_HELP.md. |
| Card award notification/history | Closed here: first-attempt Frigida awards the next card once for a pack/episode/level position, with native zoom/hold/closing frames and gong; bonus cue retained on replay/full collection; atomic portable persistence. Details below. |

No additional required shipped feature was identified in the remaining research. Historical unchecked lists or wiring-disabled statements lower in PROGRESS.md predate the later validated checkpoints; this report and its latest entry are authoritative for continuation.

## Card award evidence and implementation

- Existing `modes/0x406e20.c`, 0x406F56..0x407041: requires sheep attempts==1 and temperament==2; unlocks the bonus regardless of card availability. A per-episode bit for the level position prevents another card on replay. When a card is available, select the current earned-count index, increment it, start 200 ticks, reserve popup origin {669,394}, and play SfxShowCard. When no popup is active, an already-awarded/capped completion plays SfxUnlockBonus.
- Existing `ui/0x4357b0.c` and original instruction 0x43784E: the initial earned count is four; ShagAnims supplies the catalog bound (39 in shipped XXX data). The known catalog is thirteen original entries plus twenty-six NF entries.
- Focused original-byte `ui/card-award.asm`, 0x41F7B0..0x41F7F8: subtract dt*60 only while the timer is positive; clear active state only when it becomes negative. Preserve the strict zero boundary.
- Renderer 0x41F800..0x41F9EA: remaining ticks >195/190/185/180 draw zoom frames 3/2/1/0 at {695,435}. >50 draws the blank at {669,394} and awarded sprite's static frame zero at {669,404}. Closing >45/40/35/30 draws zoom frames 0/1/2/3. At <=30 no image remains. The popup follows world/effect/weather drawing and precedes the HUD (main-loop calls at 0x41DCD5..0x41DDDA).
- Native constants decoded in `ui/card-award-rules.json`. The live IDA endpoint's previously observed unrelated database was not queried/modified again; saved native exports and a narrowly scoped Capstone read of the original SvenXXX.exe supplied the evidence.

LevelScene emits each qualifying completion through the same event-consumption style as score/life requests; multiple events cannot disappear behind one boolean. GameSession owns award history, the timer, sound choice and popup. GameApp passes its existing save directory. ShagAnimation.LoadCard shares the existing gallery catalog mapping and metadata loader; gallery availability and gameplay animation selection are unchanged.

Progress lives in **xxx-cards.tsv beside existing saves**. It stores a versioned earned count and quoted UTF-8 pack/episode identities plus zero-based level positions. Two positions referencing the same map file have distinct flags, while restart/replay and either player share one flag. The file is a reconstruction-native portable format, not an importer for original proprietary saves. Writes use a temporary file and atomic Windows replacement; failed writes preserve the old file and retain this session's award with a log message. Invalid existing data is rejected before it can be replaced.

## Intentional differences and boundaries

Preserve the user's accepted choices: the full card gallery and full gameplay animation catalog remain available; Zwo maps use XXX gameplay and can generate a co-op player; flower/stink affect other animals' meters without adding sheep-specific attacks/demon transformations; folder assets and portable saves replace the packfile runtime; FSR1 is the default presentation. Earned-card tracking supplies the native award experience without relocking that gallery or changing accepted action variants.

Unused Dog bonus behavior, every malformed/custom map and bit-for-bit native runtime equivalence remain uncertified. Rising-bubble weather has a fixture because no shipped map enables it. The rebuild still intentionally uses the original engine/audio dependencies. Original proprietary save import, editor integration and Sven 004 are separate work, not hidden missing parts of the accepted XXX gameplay milestone.

## Validation and acceptance

New checks exercise first-attempt eligibility, second-attempt rejection, multiple completion events, every reveal/hold/close stage, static image/layer/coordinates, gong/fallback cue, persistence across sessions, replay/restart, distinct episodes, repeated map filenames at different level positions, player-two/shared ownership, Zwo source compatibility, full collection with bonus entry, accessible gallery, malformed progress and failed atomic replacement. Final Debug/Release application/check builds, combined 234-map suites (including 105-map co-op coverage) and archival 105-map suites pass. Captures were inspected and formatting/diff checks pass. The initial concurrent visual run hit the existing native-surface availability check; final native runs were serialized and passed, with the failed log retained. See xxx-final-validation.json for exact results.

Only the newly added notification needs another manual check: finish Frigida uninterrupted on a fresh level and watch the small card reveal in the bottom-right corner, with a gong. Pause during the reveal to check that its timer continues. Replay that episode/level after restarting the application: it still unlocks the bonus, but must not award a second card. The gallery remains fully accessible. Already accepted gameplay does not need a new broad manual test cycle for this checkpoint.

## Next roadmap stage

After that focused acceptance, move to **the integrated level editor**. Reuse the existing editor's format/research and current shared object catalog, folder asset model and game preview; agree the first bounded editing milestone before implementation. The full Sven 004 port and old-format converter follow editor integration. Do not restart completed XXX reverse engineering without a concrete discrepancy.
