# Sven 004: changes from Zwo and XXX

Analysis checkpoint: 2026-11-26. This is a pre-implementation report. The current
rebuild already supports the supplied Zwo/XXX campaigns and integrated editor;
none of the 004 systems below has been implemented in this task.

## Scope and evidence

Reused the complete [earlier compatibility inventory](../legacy-backup/compatibility/REPORT.md)
instead of repeating archive extraction. All **21 inputs** (18 PAK/DAT archives
and three executables) still match its SHA-256 values:
[input validation](input-validation.json). Thus its physical-level/type counts
remain applicable. This does not make every interpretation in that older report
correct: the item-link offset and general-marker interpretation are corrected below.
Historical XXX TODOs, including its old weather interpretation, have also been
superseded by the completed XXX implementation/research.

Read-only live queries used the supplied servers:

| Game | Port | Physical levels | Levelsets | Format | Reader |
|---|---:|---:|---:|---|---|
| Zwo | 13341 | 105 | 11 | v6 | `0x433520` |
| XXX | 13342 | 129 | 12 | v7 | `0x440EF0` |
| 004 | 13343 | 202 | 27 | v12 | `0x466AF0` |

The supplied set comprises 15 level PAKs, three core DATs and **436 levels**.
The 004 packs are `01_xs`, `02_xl`, `03_xxl`, `04_Xmas2004`, and `05_ruins`;
the original audit covers all five, not only XS. No descriptor map references
are missing and no physical levels are unreferenced in that inventory.

[Dump bindings](dump-bindings.json) record executable digests and compare each
live reader's first 32 bytes against the corresponding PE file. Zwo's IDB retains
an old input pathname; its module and sampled bytes match the supplied executable.
This is a sampled code binding, not a full hash of loaded IDB memory.

REA was attempted through the connected plugin and its installed 6.5.0 CLI.
The configured plugin expects the legacy attached catalog. A workspace-local,
per-process native profile reaches the live dump but rejects its decompile
schema (`code` without the expected `ok` field). Raw attempts/partial observations
are retained in [REA status](rea-plugin-status.json) and `live/rea-*.json`.
The usable decompilations came directly from the same IDA MCP endpoints using
the restricted [read-only helper](query.py). No global registration, server
configuration, database names/comments, executables or assets were changed.
One broad function-list response was producer-truncated and is excluded from
completeness claims; focused function queries and paginated decompilations were used.

## 1. The world and file format change substantially

Offsets below are relative to `B = 16 + nameByteLength`; fields are little-endian.

| Section | Zwo v6 | XXX v7 | 004 v12 |
|---|---|---|---|
| Padded grid / playable interior | 22x17 / 20x15 | same | **62x47 / 60x45** |
| World at 40 pixels per cell | 800x600 | 800x600 | **2400x1800** |
| Cell stride | 24 bytes | 24 bytes | 24 bytes, different packing |
| Grid bytes | 8976 | 8976 | 69936 |
| Legacy 16-destination block | B+8976, 68 bytes | same | B+69936, 68 bytes |
| Timer | B+9044 | B+9044 | B+70004 |
| Object table | B+9048 | B+9048 | B+70008 |
| Object capacity / stride | 256 / 100 | 256 / 100 | **2048 / 112** |
| Help records | absent | B+34648, 4096 bytes | B+299384, 4096 bytes |
| Additional suffix | absent | absent | B+303480, 1456 bytes |
| Observed total length | B+34648 | B+38744 | B+304936 |

All 202 supplied 004 levels use the larger fixed allocation. This supports a
60x45 interior, **not arbitrary serialized dimensions**. The native window is
still an 800x600 viewport; larger levels scroll.

The v12 reader rejects versions below 12. Its object read length is
`112 * capacity`; the actor initializer/counting loops use 2048 slots. It reads
1440 suffix bytes into state +1228 and the next DWORD into +1224, which camera
code uses as a mode/selection index. The final 12 file bytes are not consumed by
that reader. Preserve the whole suffix; do not discard unread bytes or label
the entire region understood.

Position +0/+4 is not interchangeable with world position +8/+12 once a camera
is involved. Kind remains at object +44, but dimensions are **u16 at +22/+24**,
not the old pair of full words at +20/+24. Extra +100..+111 fields are family-
specific; treating them uniformly as three floats would corrupt data.

## 2. Packed cell fields: a correction to the older audit

The live pickup routine `0x429360` reads item code at cell +12 and uses an
unsigned 16-bit object index at **+14**. The old report's +16 interpretation
was wrong. A targeted in-memory check of all 34 XS maps confirms +14 links
coins to kind 30, horns to 29, groundhogs to 10, exits to 36 and other items to
their expected records; +16 commonly points at players or unrelated records.
See [cell-link check](cell-link-check.json).

| Cell offset | Verified 004 meaning/use |
|---|---|
| +0 | Occupancy/terrain code, separate from object kind |
| +12 | Item/mechanism code byte |
| **+14** | Packed u16 item/mechanism object link |
| +18 | General marker byte: spawners **and** triggers/grouped collision |
| +19 | Group/association byte in the trigger paths below |
| +21 | Optional trigger sound selector |

This is a partial schema. The remaining packed bytes must be preserved rather
than reinterpreted through the old six-int structure. The older inventory's
derived v12 `item_links` relationships used the wrong offset and must not be
used as semantic evidence. Its independent object counts, member hashes and
raw code/marker counts are unaffected.

Examples of separate code spaces: object 30 is a coin, whose cell item code is
55; horn object 29 uses cell code 54. Groundhog object 10 uses cell code 162.
Closed exits appear as code 165; the native exit-opening routine writes 163.
Do not cast these values through today's Zwo/XXX ObjectKind/ItemCode enums.

## 3. New actors, items and mechanisms

004 renumbers existing families: alien/dog/farmer/girl become **15/16/17/18**;
chicken/goat/pig become **7/8/9**; penguin/turtle/rabbit become **4/5/6**;
mermaid becomes **3**. Bone/teddy/beer/artifact become **20/21/22/23** and
the existing powerups occupy 24..28. Player/scenery/sheep remain 0/1/2.

| New 004 family | Kind | Saved occurrences across all five packs |
|---|---:|---:|
| Groundhog system | 10 | 297 |
| Alien pet | 11 | 11 |
| Hedgehog | 12 | 31 |
| Peacock | 13 | 44 |
| Skunk | 14 | 21 |
| Hunter enemy | 19 | 186 |
| Horn | 29 | 78 |
| Coin | 30 | 951 |
| Vehicle | 31 | 134 |
| Barrel | 32 | 100 |
| Configurable collision/moving object | 33 | 1058 |
| Thin ice | 34 | 604 |
| Extras box | 35 | 201 |
| Exit | 36 | 204 |

Groundhogs use their own appear/hide/catch management. They are excluded from
the ordinary animal count switch; the scanner builds a separate list for item
code 162 and contains a >128-groundhog diagnostic. They must not become ordinary
sheep with different artwork. Existing families also gain states/animation sets;
some initialization uses three-bit facing values, so today's universal animal
0..3 placement constraint cannot simply carry into the 004 codec.

The hunter has its own fifth AI configuration and shooting/hit animations.
Core parameters add per-role driving speeds/frame lists, hunt distance/route
limits and interaction permissions. Exact shooting, targeting and interruption
rules still need focused controller tracing; resource names alone do not prove
damage timing or projectile behavior.

The live coin branch at `0x42A075..0x42A0F6` removes the linked coin, adds **50
points**, updates counters and requests SfxCoin. Horn code 54 invokes a dedicated
action/effect helper before removing the linked item and playing SfxHupe. The
full horn effect needs tracing; it is not just a renamed flower.

Vehicles require enter/drive/leave state, occupant association, directional
rendering, occupancy changes, collision/crash handling and effects/audio.
Barrels and kind-33 objects need their own rules. Kind 32 binds barrel artwork;
it is not the transporter. Native diagnostics expose transporter settings on
kind 33, whose per-record behavior cannot be reduced to a static wall rectangle.

## 4. Trigger/group mechanics are now partly decoded

New live evidence: [handler at 0x422280](live/004-markers-143-144.txt).
The older CSV column named `spawner_markers` is a **general marker inventory**;
not every value in it denotes a spawner.

| Marker at cell +18 | Observed behavior | Occurrences |
|---|---|---:|
| 1 | Group-tagged collision cells affected by triggers | 1209 |
| 140/141/142 | Three dynamic spawner lists in 0x440130 | 7 / 1 / 434 |
| 143 (0x8F) | Single-use opening: clears its own marker, starts matching scenery opening and clears matching wall cells | 748 |
| 144 (0x90) | Toggle path; changes matching scenery states and toggles grouped wall cells, checking occupancy before closing | 113 |
| 145 (0x91) | Opens grouped scenery/walls and uses vehicle/player association plus a later closing path | 273 |

The affected animated records here are **scenery kind 1**, with a matching u16
group at record **+98**. State 2/4 transitions to 3 start opening; state 3 to 4
starts the opposite animation. Cells with marker 1 and matching +19 group change
between empty and wall. Occupancy >=2 prevents the toggle from closing onto an
occupied group. The sound selector is optional, with zero meaning no request.

In `0x4260A8..0x4260B3`, leaving a vehicle on marker 145 copies cell +19 + 1 into
the recreated vehicle's u16 +100 field when no prior association is available.
This independently ties the marker to vehicle association; it is not a fourth
random-item spawner. The handler also tracks per-player associations for later
closure. Full timing, release conditions and every kind-33 transporter variant
remain open. Implement the verified branches before generalizing them into a
new trigger language.

## 5. Camera, modes, exits and audio

Camera update `0x44F1F0` follows one player's center or the midpoint of two
players and clamps it to selected bounds. `0x44F470` chooses a subregion for
applicable modes. Initialization at `0x440B24..0x440DA0` creates nine presets
with up to ten rectangles each. The full-world preset clamps camera center to
X=400..2000, Y=300..1500, consistent with a 2400x1800 world and 800x600 viewport.
This is evidence of a shared camera, not split-screen. The complete relationship
between custom serialized suffix values and every preset still needs decoding.

All supplied 004 maps contain two authored player records. Their descriptors
separate solo/team campaigns and ship Sven, Lars, Broemse, Alien and **Woetan/Dog**
roles. Dog bonus behavior was unused/uncertified in the supplied XXX campaign;
it becomes required work for the shipped 004 content. Preserve role configuration
and team completion rules, not merely the ability to spawn two Svens.

`0x43FF60` counts ordinary target families separately from exit records.
`0x44F8F0` activates kind-36 exits and writes open-exit cell code 163, with an
opening sound. Level completion therefore needs an exit/progression state
machine; today's immediate-finish-after-targets assumption is insufficient.
Thin ice, groundhog rounds, coins/boxes and team exit use need their own tests.

Descriptors carry **a1..a9** instead of one music attribute. `0x466C80` loads
nine audio handles, groups repeated filenames and collects them into a dynamic
list. The switching/overlap/fade policy remains unresolved; nine attributes do
not by themselves prove nine simultaneous tracks or a one-to-one camera-zone map.

Core resource inventories grow from Zwo's 83 parameters/89 sounds to XXX's
254 parameters/198 declared sprites/125 sounds and 004's **681 parameters,
317 declared sprites and 195 sounds**. Zwo's absence of XML sprite declarations
reflects hardcoded bindings, not missing sprites.

[Fresh library hashes](library-hashes.json) confirm that XXX/004 share mudGE.dll
and wtnlib.dll; both differ from Zwo. directX3.dll matches between Zwo/XXX but
differs in 004; the sound plugin matches all three. Reuse wrappers only after
checking the actual ABI calls; do not replace DLLs blindly. Rebuilding these
dependencies is not a prerequisite for this port.

## 6. What must change in our rebuild

1. **Lossless v12 codec first.** Keep v6/v7 readers/writers. Decode versioned
   packed records into semantic objects, map native IDs explicitly, preserve
   unknown bytes and suffixes, and round-trip all 202 original v12 maps exactly.
2. **World/grid/camera abstraction.** Remove the 22/20/15, 256 and 100-byte
   assumptions from level/grid, object pools, reservations, pathfinding,
   teleporters, culling and editor coordinates. Keep the 800x600 HUD/FSR canvas
   separate from the 2400x1800 world; editor pan is not gameplay camera logic.
3. **004 factories/resources and controllers.** Extend the existing ObjectCatalog,
   ObjectManager and character classes with the native families/role data.
   Implement hunter, groundhog, vehicles and world mechanisms as actual objects.
   Do not reuse numeric enum values across formats or create a separate Xxx/004
   subsystem duplicating the current engine.
4. **Objectives, team modes, audio/UI/progress.** Add exits and role-specific
   progression, Dog campaigns, new effects, nine audio entries and their verified
   switching policy. Keep pack-qualified identities so 004/XXX/Zwo names do not
   collide in scores or editor projects.
5. **Editor and converter.** Add v12 capacities, larger-world views, eight-value
   facing where applicable, new entities, trigger group/sound/association fields,
   camera settings, music entries and new validation. Reuse the integrated editor.
6. **All-pack regression and native comparison.** Test all 436 supplied maps,
   solo/team modes and representative new mechanics, followed by narrow native
   runtime comparisons of uncertain timings/interactions.

The intended direction remains a shared modern runtime capable of loading all
packs, with source-version differences at codec/resource boundaries. Do not
silently introduce separate Zwo/XXX AI switches per old level. Exact global 004
gameplay changes should be introduced explicitly in validated milestones.

Conversion is semantic, not a version-byte patch: remap old raw cell coordinates
to stride 62, relocate links/destinations/help references, map object/item/terrain
IDs, reconstruct native records, carry themes/music and choose suitable camera
bounds for the original small room. Down-conversion from arbitrary 004 content
cannot be lossless because older formats lack its map size and mechanisms.

## 7. Open questions and next bounded milestone

- Remaining v12 packed bytes and full per-family +100..+111 meaning.
- Full 1440-byte suffix schema, camera region/preset transition rules and final
  12 bytes; preserve them until resolved.
- Full trigger-145 release/closing timing, vehicle association edge cases,
  transporter fields and obstacle rules beyond the branches above.
- Hunter hit/shooting and later AI/vehicle pathfinding state machines.
- Groundhog timing/rewards, new animal interactions, thin-ice/box/barrel rules.
- Exact team exit/completion/bonus/highscore policy and native audio switching.

Next implementation milestone: **read-only v12 decoding and exact round-trip
validation**, with explicit semantic-ID/cell-link mappings and no new gameplay
enabled yet. Then validate scrolling/camera and one representative 004 level
before expanding the actor/mechanism feature set.

This report is static analysis plus archive checks. No original-game runtime
scenario was executed, no application code was changed, and no new build was
needed. It is not a claim that every 004 state transition is already understood.
