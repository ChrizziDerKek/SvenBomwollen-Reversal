# Sven 004 implementation handoff

2026-11-26: comparative analysis complete. **No 004 runtime/editor implementation
has started.** The user accepted the integrated editor and explicitly skipped
its final parity review. Do not reopen that review or completed XXX research.

Read [REPORT.md](REPORT.md) before implementation. Current code standards remain
in ../../AGENTS.md. Preserve the shared runtime approach, existing Zwo/XXX packs,
loose-file assets, FSR1 default and integrated editor. Work one milestone at a time.

## Evidence checkpoint

- Existing inventory reused: all 436 levels / 15 level packs, 202 levels in all
  five supplied 004 packs. All 21 original archive/executable hashes match.
- Live read-only dumps: Zwo 13341, XXX 13342, 004 13343. Reader bytes sampled
  against each supplied PE; server identities and raw responses retained in live/.
- REA plugin/CLI attempted; attached catalog and native producer-schema
  incompatibilities recorded. Direct IDA MCP queries provided usable evidence.
  No persistent configuration, binary, database, name or comment edits.
- Corrected old v12 item link: u16 at cell +14, not +16. XS 34-map check agrees
  with native pickup code. Older derived `item_links` data is not semantic proof.
- Decoded trigger markers 1/143/144/145, group byte +19, optional sound byte +21,
  scenery group u16 +98 and vehicle-associated u16 +100 usage. Full release and
  timing rules remain open. 140/141/142 are the dynamic spawner lists.
- Confirmed coin +50, shared one/two-player camera and preset initialization,
  role/resource/mode differences and nine descriptor audio entries.
- Archived exploratory camera/music filenames are not established function names.
  The newly queried 0x44EFB0 is a UI reveal renderer, not a camera builder; its
  neutral retained name reflects that, and it is not used as camera evidence.
- One broad function-list response was producer-truncated and excluded. Fresh
  factory capture is only its first 400/1348 lines; complete older paginated
  factory evidence remains available in ../legacy-backup/compatibility/ida/.

## Next milestone: v12 data foundation only

1. Inspect current LevelFile/Grid, object records and editor document boundaries.
2. Add a lossless v12 codec alongside v6/v7, without replacing old readers.
3. Introduce the required geometry/capacity/stride metadata and explicit
   semantic kind/item/cell mapping; keep native numeric IDs at codec boundaries.
4. Preserve unknown bytes, family-specific fields, help and the entire suffix.
5. Validate exact read/write round trips across all 202 originals, packed links,
   bounds, malformed/truncated input and unchanged existing v6/v7 checks.
6. Stop and update this checkpoint before enabling new gameplay or camera work.

## Subsequent bounded milestones

- World/grid capacity and renderer culling, native gameplay camera and one
  representative scrolling level; editor coordinates/HUD remain separate.
- 004 resources and existing-family controllers, then new animals/groundhogs.
- Hunter and AI/vehicle behavior, with focused state-machine evidence.
- Linked animated scenery, grouped collision, triggers/transporters, barrels,
  ice, extras boxes and exit/progression rules.
- Shipped Dog/Woetan controllers, solo/team policies, effects, audio switching,
  UI/progress and highscore identities.
- Integrated editor v12 authoring and semantic old-format conversion.
- All-pack regression and targeted native runtime comparisons; preserve all
  105 Zwo + 129 XXX + 202 004 supplied maps in the unified library.

## Open reverse-engineering questions

Full packed-record schema; remaining +100..+111 fields; serialized camera suffix
and last 12 bytes; trigger-145 association/release timing; kind-33 transporter
variants; hunter targeting/shooting; later pathfinding/driving; new animal and
groundhog interactions; ice/box/barrel lifecycle; exact team exits/progression;
nine-audio-entry switching/fades. See the report for verified subsets and seeds.

## Validation status

Static input hashes, live reader bytes, 34-map packed-link check and decompiler
page consistency verified; validation.json records the retained evidence hashes.
No source/runtime changes were made, so no new compilation/gameplay run was
necessary. Existing M15 build/check results are the application baseline.
Original-game runtime parity and timing have not been measured in this task.
