# Sven Zwo: verified format corrections and editor implementation

Investigation: 2026-10-27, local `sven2/Sven2.exe` through REA's attached IDA provider.
SHA-256: `e5b94a9f8cfb50217e72428e74b4f8982c79a03f62f02a125a6135e3886e2907`.
This is the patched executable supplied in the repository, not `Sven2_original.exe`.

Selected REA observations, IDs, decompiler output and limitations are retained in [rea-evidence.json](rea-evidence.json). Pseudocode is decompiler output, not recovered original source. Local level samples corroborate the field offsets and actor mappings. The first custom pack in `editor/test/XS.pak` was play-tested by the user; their screenshot and report confirm collision, characters and item spawners. This is user-provided runtime evidence, not a new REA runtime capture.

## Actual v6 layout

Let `T = 16 + nameByteLength`. Integers and floats are little-endian.

| File location | Size | Meaning |
| --- | ---: | --- |
| 0 | 16 + name length | Version, two header values, byte length, name |
| T | 8,976 | **374** tile records, 24 bytes each: a padded 22 x 17 grid |
| T + 8,976 | 4 | Teleporter destination count |
| T + 8,980 | 64 | **16 raw destination indices**, unused slots commonly -1 |
| T + 9,044 | 4 | Float level time limit in seconds |
| T + 9,048 | 25,600 | 256 actual object records, 100 bytes each |

Total size is `16 + nameByteLength + 34,648`. There is no separate final int32 after the real object table. The old 375-tile / 11-reserved / object-table interpretation happened to retain the right total size, but assigned the teleporter data and object boundaries incorrectly.

Evidence: level loader `sub_433520` at `0x433520` reads exactly 8,976 tile bytes, a count, 64 destination bytes, a timer and 256 x 100 object bytes. Reset code `sub_4103F0` clears a 22 x 17 grid, resets the count, fills the 64-byte destination table with -1 and sets the timer to float 90. The game loop `sub_4105F0` decrements that timer every frame.

The gameplay coordinate mapping remains correct: `raw = 23 + cy*22 + cx`, for `cx=0..19`, `cy=0..14`. The outer padded row/columns are reset to collision at level initialization (`sub_422260`). Raw record 374 is not a tile.

**There is no T3 teleporter-controller record. T3 is the alien's actor tile.** A destination count of 3 at T+8,976 was being mistaken for such a tile. Rebuild Teleporters now writes the separate count and destination table. Some originals contain holes (-1) before live destinations; loading preserves all 16 entries exactly. Explicit rebuilding/setting compacts the list, with at most 16 live nodes.

## Object boundaries and compatibility field numbers

To keep the research's familiar numbering, the development editor calls the real first object word `field1` (X), the real twelfth `field12` (kind), and the last `field25`. Thus the physical record contains fields **1 through 25**.

The old beta's `field0` belongs to the preceding record, or to the level timer for object 0. Writing a 25-word beta template starting at field0 could overwrite the preceding object's last word and omit the current object's last word. The development editor's object copy/template operations now write only fields 1..25. Extra actor templates were extracted from shipped samples including their real final word.

Preserving the numbering gives: X/Y at 1/2, coordinate copies at 3/4, draw-pass flag at 5, width/height at 6/7, kind at 12, static texture at 18, static background-mask participation value at 19, linked raw tile at 21, integer depth offset at 24, packed final state at 25. Some semantics within these words remain type-dependent.

## Draw order

`sub_40D6F0` (`0x40D6F0`) builds the normal queue for active objects with field5 == 0 and sorts ascending by:

```text
depth = object.field2_as_float + object.field7_as_int - object.field24_as_int
        Y                    + height               - depth offset
```

The game scans slots ascending, then compares each queue entry against every subsequent entry and swaps when the earlier depth is strictly greater. This is not a stable sort for equal depths after other entries have swapped. `DrawOrder.cs` reproduces that algorithm. `sub_40D7F0` consumes this queue to draw scenery, actors and items. Objects with field5 == 1 have a separate later pass (`sub_410180`); unknown flags remain preserved.

`sub_434DC0` constructs a transparent background mask using static objects whose field19 == 0 in object-slot order. It does **not** establish object-slot order as the normal scenery overlap rule. The masked background is followed by the normal sorted queue. The editor uses the original background plus scenery for preview; it does not emulate every pixel operation of the mask optimization.

Draw Earlier / Draw Later adjusts only the selected scenery object's field24 to put its depth beyond the next neighboring depth. It leaves all slots and actor links unchanged. Equal-depth ordering and hit testing use the same queue algorithm as rendering. Existing sizes always come from the level record.

## Actors, animals and fixed items

| Object kind | Tile field0 | Meaning | Tile link |
| ---: | ---: | --- | --- |
| 0 | no fixed spawn tile | Sven | move the existing player |
| 1 | independent | Scenery | texture in object field18 |
| 2 | 2 | Sheep | tile field2 = object slot |
| **3** | **3** | **Alien** | tile field2 = object slot |
| 4 | 4 | Wotan / dog | tile field2 = object slot |
| 5 | 5 | Lars / farmer | tile field2 = object slot |
| 6 | 6 | Bromse / girl | tile field2 = object slot |
| 7 | 0 | Beer | tile field3 = 130; field4 = object slot |
| 8 | 0 | Teddy bear | tile field3 = 131; field4 = object slot |
| 9 | 0 | Bone | tile field3 = 129; field4 = object slot |
| 10 | 0 | Artifact | tile field3 = 128; field4 = object slot |
| **11** | **7** | **Chicken** | tile field2 = object slot |
| **12** | **8** | **Goat** | tile field2 = object slot |
| **13** | **9** | **Pig** | tile field2 = object slot |

Every linked object stores the reciprocal raw tile index in object field21. Sheep/chicken/goat/pig placement now uses named defaults reconstructed from the game constructor (`AnimalFactory.cs`); the first implementation used original sample templates. Other enemies/items still use their original templates. Actor destinations are checked before mutation. Moving/deleting a known linked actor clears only its matching actor link; fixed-item cleanup clears its matching special link and preserves independent spawner metadata.

Evidence: `sub_422420` initializes kind 3 from Alien parameters and kinds 7..10 from Beer/Teddy/Bone/Artifact time parameters; `sub_401000` is the alien update routine. `sub_4052D0` explicitly writes T3 for alien movement. Sprite loading at `0x420BDA` assigns Chicken_Stand to sprite member +76292, used by kind 11's renderer; Goat_Stand is assigned at `0x420D13` to +76332 (kind 12); Pig_Stand at `0x420E4C` to +76312 (kind 13).

Representative local samples: alien `assets/02/levels/delta01v01.lvl` object 57 / raw 113; chicken `assets/01/levels/bauernhof03v01.lvl` object 27 / raw 169; goat `assets/01/levels/Bauernhof01v01.lvl` object 44 / raw 98; pig in that same file object 41 / raw 305.

## Random item spawners

Tile **field5**, independent of tile field0:

| Value | Group | Spawned object kinds |
| ---: | --- | --- |
| 140 | Enemy distractions | Random 7, 8, 9, or 10 |
| 141 | Player effects | Random 14, 15, 16, 17, or 18 |
| 142 | Mixed | Random choice from both groups (nine possibilities) |

`sub_422370` scans all 374 tiles and stores each group into a separate fixed 16-entry array. `sub_411400` chooses a random marker in each present group when the spawn timer expires; the main game loop calls it. Placement enforces 16 markers per group to avoid overflowing those game arrays.

`sub_422420` maps kind14 to FireworkTime, 15 to GiftTime, 16 to ImpotentTime, 17 to SmellTime, 18 to FlowerTime. `sub_411400` writes occupied-item tile codes 132..136 respectively. It writes 130/131/129/128 for the four distraction kinds. Spawn eligibility also checks existing special occupancy and some actor kinds; a marker does not guarantee immediate item appearance.

The editor exposes the three marker brushes and fixed 7..10 items. Direct fixed placement of ephemeral 14..18 pickups is intentionally not exposed: these are created by the spawner and do not have original static-level templates in the supplied corpus.

## Pack preservation and remaining validation

`MudgeArchive.cs` preserves tree ordering, hashes, flags, unknown per-file words, original header bytes (except necessary payload-end offsets), separator bytes and trailing bytes. Its writer reopens output and verifies file contents before an atomic destination replacement with backup. All five supplied `.pak` archives pass exact byte-for-byte untouched roundtrips; replacing one entry preserves every other payload. This is stronger preservation than the handoff CLI, which normalized hashes and flags.

The WPF project opens archives, stages edits, saves them, adds levels/new levelsets, and creates new packages from a working resource template. Filename/root/package-name agreement is enforced. Unknown XML and unchanged resources are preserved. New packages reuse template resources and dependencies; publisher signatures cannot be regenerated. The repository's existing signature-check bypass is still required for modified game packages.

Outstanding practical validation: play-test the latest renamed packages and constructor-based animal defaults/settings in the game, including reordered overlaps, exact spawner timing, teleport arrival ordering and complete-new-package acceptance. Current validation is static binary evidence, original fixtures, binary roundtrips, edit invariants and headless WPF interaction/rendering checks. The editor preview uses representative standing frames, not the game's live actor animations or background-mask implementation. Arbitrary unknown field meanings and every runtime-only transient object state are not claimed to be decoded.


## Follow-up: sheep state and constructor-based animals

Retained follow-up evidence: [animal-evidence.json](animal-evidence.json). The constructor `sub_40BA60` has explicit cases for sheep (2), chicken (11), goat (12), pig (13). The animals use 120x120 frames; standing sheets in the supplied assets are 120x480, with four vertically stacked frames. Visual inspection establishes 0=NE, 1=SE, 2=SW, 3=NW.

`sub_407750` is called for object kind 2 from `sub_4098B0` at `0x409FDF`. For ordinary idle sheep it copies object field20 (RAM +34076) into field13 (+34048), which is the frame drawn by `sub_40D7F0`. Thus changing only the displayed frame would not reliably persist facing; both fields are updated when editing a standing animal.

Impatience is object field22 (RAM +34084). The load initialization at `0x422A7E` normalizes it to `2 * (value / 2)`. In the sheep update, the low byte of field17 (RAM +34064) counts indicator updates; after it exceeds 40, it resets and field22 increases by 2 (`0x4083E8`). At 12 or higher the code either returns it to 10 or begins devil transformation, with `SfxDevil` (`0x408429`). Hence the normal initial selector exposes six stages 0..5 mapped to raw 0..10. Other bytes of field17 encode independent special states and must not be overwritten as though the entire word were an anger integer.

The constructor sets sheep field22=6 and its ordinary idle countdown to `rand()%1000+450` (ticks updated at delta*60). New editor animals use a reproducible 900-tick sheep delay within that valid range; chicken/goat/pig use the constructor's standing state, frame rate 15, indicator timer 25, no target (-1), and depth offset 40. The full 25-word object is initialized intentionally, then position copies and reciprocal tile links are written. This avoids inheriting arbitrary saved animation states, targets or packed flags from a sample animal.

## Follow-up: renamed Save As

The original editor deliberately rejected a filename different from its archive root and only showed that failure in the status panel. Save Pack As now prepares a renamed copy, aligns the root/package/descriptor names, rewrites its own package-relative XML resource paths, keeps all registered levels and resource payloads, and reopens the result as the current project. Input data is preserved. Button failures now show a visible error dialog as well as status text. This fixes the editor-side save failure; a new game play-test is still needed for the renamed package.
