# Sven 004 implementation handoff

Updated: 2026-12-25. Read this before continuing development.

## Current state and intended result

The active project is `rebuild/`: a working MSVC C++ reconstruction with an
integrated level editor. The supplied **105 Zwo + 129 XXX levels** are supported
together, including local multiplayer. FSR1 is the default presentation. The
user has tested and accepted the gameplay and editor through editor milestone
M15, and explicitly waived the final standalone-editor parity review.

**004 support has been analyzed but is not implemented.** The next objective is
full support for all **202 supplied 004 levels**, their gameplay, presentation,
solo/team modes and editor authoring, followed by old-format conversion. The
final library must retain all **436 supplied levels** across the three games.
Discover all three games' packs together by default, with their actual supported
actors and mechanisms rather than compatibility substitutions.
This handoff records future work; it does not mark any 004 feature complete.

The user wants an accurate reconstruction of native behavior, including small
animation, collision, sorting, audio and UI details. Passing our own simulations
does not establish equivalence to the original executable.

## Read these sources in order

1. [Current conventions](rebuild/AGENTS.md),
   [formatter configuration](rebuild/.clang-format), and nearby current code.
2. [004 comparative report](rebuild/research/004/REPORT.md): verified changes,
   native addresses, corrected interpretations and unresolved questions.
3. [004 progress](rebuild/research/004/PROGRESS.md): next bounded milestone.
4. [Rebuild guide](rebuild/README.md) and
   [integrated editor guide](rebuild/EDITOR.md).
5. [XXX final audit](rebuild/research/xxx/FINAL_AUDIT.md),
   [XXX progress](rebuild/research/xxx/PROGRESS.md), and
   [editor progress](rebuild/research/editor/PROGRESS.md) for accepted behavior.

Detailed evidence is local under `rebuild/research/004/live/`, with validation,
input/dump bindings and targeted packed-cell checks in its parent directory.
The older complete inventory is under
`rebuild/research/legacy-backup/compatibility/`: `inventory.json`, CSV summaries,
core XML and paginated IDA exports. Raw research is mostly ignored by Git; if
working from another checkout, check which evidence files are actually present.

Reuse established findings. Historical TODOs are not necessarily current gaps.
In particular, old XXX weather interpretations were superseded, and the old
v12 item-link interpretation was corrected in the latest 004 report.

## Coding style: required

Use the current rebuild as the style reference, not the standalone C# editor or
old archived C++ sketches. Preserve the user's small formatting refinements.

- **PascalCase** for classes, methods and member attributes; **camelCase** for
  parameters and local variables.
- Use [Types.h](rebuild/Sven2Bootstrap/Types.h) aliases wherever available:
  `i32`, `u16`, `f32`, `f64`, `str`, `wstr`, `fpath`, `bytestream`, etc.
  Required SDK/ABI/library names are exceptions.
- Prefer explicit readable types. Use `auto` only for unwieldy iterator/container
  types, structured bindings and unnamed lambdas.
- Tabs, four-column indentation, Allman braces. Empty constructors use `{}`.
  Keep the opening brace of a lambda on its signature line.
- Keep braces around every nested loop body, including the outer loop.
- Keep ordinary expressions/calls on one line. Initializers use spaces:
  `{ 1, 1 }`, not `{1,1}`. Separate method definitions with a blank line.
- Use meaningful enums and helpers. Do not derive table indices by subtracting
  unexplained constants from object kinds, or scatter numeric range checks where
  catalog/category queries express the intent.
- Put native layout constants at the codec/ABI boundary. Avoid guessed defaults,
  filename-based behavior and unexplained per-kind special cases.
- Extend existing classes naturally. The user disliked edition-specific feature
  buckets such as `XxxResources.cpp`; do not duplicate the engine for 004.
- Retain error handling, validated writes, stable object slots, update phases and
  random-call order. Do not rewrite accepted mechanics during unrelated cleanup.
- Leave AMD's `ffx_a.h` and `ffx_fsr1.h` unchanged.

Example style:

```cpp
void Example::Apply(i32 amount)
{
	const i32 nextValue = Value + amount;
	const auto isReady = [](i32 value) { return value > 0; };
	if (isReady(nextValue))
	{
		Value = nextValue;
	}
}
```

## Architecture and compatibility to preserve

- `GameApp`, `GameData`, `GameSession` and `GameUi` coordinate application,
  resources, progression and presentation.
- `LevelScene` schedules objects. `ObjectManager` owns individual instances
  through `BaseObject` / `BaseCharacter`, with concrete character types and
  shared classification/factories in `ObjectCatalog`.
- Serialized records and mutable runtime objects are separate. Continue that
  separation when introducing v12 records and semantic mappings.
- The combined installation currently uses **shared XXX gameplay/resources for
  both v6 and v7**. The user expressly rejected per-level Zwo/XXX gameplay
  toggles. Keep source decoding/resource identity separate from shared engine
  behavior; document and validate changes as 004 behavior is adopted.
- Retain the Zwo-only resource fallback. Zwo co-op generates a reachable second
  player without altering original level files; source spawn validation still
  respects the authored format.
- The runtime uses loose files and folders. Archive tools remain import/research
  utilities; do not restore a runtime dependency on packfiles.
- Original engine/audio DLLs are still required. Do not rebuild or replace them
  without a specific task and verified ABI evidence. XXX/004 mudGE/wtnlib match
  each other but differ from Zwo; 004's directX3 differs from XXX's.
- Audio explicitly distinguishes looped and one-shot requests. Retain the
  accepted UFO lifecycle and supplied editor music behavior.
- Preserve accepted extensions: accessible card gallery, Zwo co-op, effects of
  flower/stink on other animals' impatience, debug menu and portable saves.

## Verified 004 differences that constrain implementation

See the report for the full evidence and type mapping. Critical facts:

| Area | Zwo / XXX | 004 |
|---|---|---|
| Formats | v6 / v7 | v12 |
| Padded / interior grid | 22x17 / 20x15 | 62x47 / 60x45 |
| World at 40 pixels per cell | 800x600 | 2400x1800, with 800x600 viewport |
| Objects / record stride | 256 / 100 bytes | 2048 / 112 bytes |
| Dimensions in object record | Old full-word layout | u16 at +22/+24 |
| Audio descriptor | One music entry | a1..a9 |

- All 202 supplied 004 maps use the fixed larger allocation. This is not evidence
  of arbitrary serialized dimensions or hypothetical newer format support.
- Kind remains at object +44, but many numeric IDs change. Alien/dog/farmer/girl
  are 15/16/17/18; new hunter is 19. Explicitly map object kinds, terrain codes
  and item codes as different namespaces.
- Rendered position +0/+4 and world position +8/+12 must remain distinct.
- **Cell item/mechanism link is u16 at +14, not +16.** This is confirmed by native
  pickup code and all 34 XS maps. Older inventory-derived v12 `item_links` used
  the wrong offset and are not semantic evidence; object counts/hashes remain valid.
- Cell +18 is a general marker byte. 140/141/142 build spawner lists; marker 1
  identifies grouped collision cells; 143 is single-use opening, 144 toggles
  with occupancy protection, and 145 has vehicle/player-associated behavior.
  Group is at cell +19 and optional trigger sound at +21.
- Triggered animated scenery here is kind 1 with a u16 group at record +98.
  A vehicle-associated u16 +100 use is also verified. Do not interpret all extra
  +100..+111 storage as a universal set of floats.
- The main reader consumes 1440 suffix bytes and a following camera-related
  DWORD. Preserve the entire 1456-byte suffix, including the last 12 bytes that
  this reader does not consume, plus the 4096-byte help section.
- Camera follows one player or the midpoint of two, then clamps to selected
  bounds. Presets/subregions exist; this is a shared camera, not split-screen.
- Groundhogs have their own management; they are not ordinary animal targets.
  Exits also have separate counting/opening/use behavior.

## Implementation milestones

Finish and validate one milestone, update progress, then stop for the next
session/user checkpoint. Dependencies may require refining the order, but do
not attempt the entire port in one turn.

### 1. Next task: lossless v12 data foundation

Inspect `Scene/Level/LevelFile.*`, `LevelGrid.*`, `Engine/Structures.h`,
`ObjectCatalog.*` and `Editor/LevelDocument.*` before changing their contracts.

Add a versioned v12 reader/writer alongside the current v6/v7 codecs. Introduce
the required geometry, capacity and record metadata, explicit semantic mappings
and raw-byte preservation. Validate packed links, malformed/truncated input and
safe bounds. Round-trip all **202 original v12 maps byte-for-byte** and retain
the existing v6/v7 guarantees. Do not enable unsupported gameplay merely because
files now parse. This milestone is complete only with validation and a saved handoff.

### 2. World, rendering and camera

Generalize grid access, reservations, object pools, pathfinding bounds, teleport
lists, culling and editor coordinate assumptions. Separate world coordinates
from camera/screen/HUD coordinates. Reproduce native camera following/clamping
and validate one representative 004 map before claiming scrolling support.
Keep FSR1 presentation independent of world size.

### 3. Characters, items and mechanisms

Support native existing-family behavior/resources, then the added systems:

- Groundhogs, alien pets, hedgehogs, peacocks and skunks.
- Hunter targeting, shooting/hits and the later enemy state machines.
- Vehicles: enter/drive/leave, occupant links, collisions/crashes and audio.
- Barrels, configurable moving/collision objects and transporter variants.
- Horns, coins, thin ice and extras boxes; coin pickup is verified as +50.
- Linked animated scenery, grouped collision and trigger 143/144/145 lifecycles.
- Exits and completion/progression, rather than immediate completion after the
  last ordinary animal.

Register real objects/controllers through the existing ownership/catalog system.
Use focused native evidence for unresolved transitions instead of plausible
approximations or new sprites on unchanged Zwo AI.

### 4. Roles, multiplayer, presentation and audio

Cover all supplied solo/team campaigns and role rules, including the shipped
Dog/Woetan role. Dog bonus behavior was unused/uncertified in XXX and is now
required. Reproduce team exits, shared camera, contributions, rewards and score
storage. Add native UI/feedback/effects and verify nine-entry audio switching,
deduplication and fades. Namespace pack/progress identities to avoid collisions.

### 5. Full integrated-editor v12 support

Reuse the current editor; do not start a parallel editor or remove v6/v7 support.

- Format-aware blank/import/open/save/export projects, geometry, object capacity
  and record size. Keep folder packs and preserve resource mappings.
- Larger-world pan/zoom, picking, dragging, tile painting and bounds checks,
  with camera/world/screen positions handled consistently.
- Palettes/factories for every supported 004 animal, enemy, item and mechanism.
- Valid per-family facing/initial parameters; some 004 facing fields use three
  bits, so do not impose the old universal four-value rule.
- Packed properties, trigger groups/sounds/associations, native mechanism state,
  exit/objective settings, camera settings and nine audio entries, once decoded.
- Raw inspector/CSV views appropriate to 112-byte records and the larger grid;
  do not apply old word labels blindly to changed packed fields.
- Appropriate scenery depth, linked-cell repair and expanded link/trigger
  visualization. Keep scenery artwork and collision distinct.
- Exact unknown-byte retention, validation, atomic saves, project/document
  undo/redo, savepoints, overlap selection and isolated F5 playtest.

Current editor features are accepted and must remain usable for Zwo/XXX.
In particular, keep the movable sidebar, natural/stack/floor placement choices,
animal defaults, read-only Links layer and project reordering/deletion.

### 6. Old-format conversion and all-pack validation

Conversion is semantic: remap coordinates to stride 62, object/item/terrain IDs,
packed links, teleport/help references, native records, themes/music and camera
bounds for the original small room. A version-byte change is insufficient.
Keep originals intact and give converted output a distinct identity. Arbitrary
004 content cannot be losslessly exported to older formats.

Validate the unified **105 + 129 + 202** maps, relevant solo/team modes and
representative interactions. Add targeted comparisons against original runtime
behavior where timing/animation/state details remain uncertain.

## Remaining reverse-engineering questions

- Full packed-cell/object schema and per-family +100..+111 fields.
- Full camera suffix/region schema and the final 12 bytes.
- Trigger-145 association/release/closing timing and kind-33 transporter rules.
- Hunter and later AI/driving/pathfinding transitions.
- Groundhog/new-animal timing, rewards and interactions.
- Ice, boxes, barrels, exits and team progression edge cases.
- Nine-audio-entry switching, overlap and fading policy.

Last supplied IDA endpoints were Zwo **13341**, XXX **13342**, 004 **13343**.
Verify current availability and target identity when a fresh query is needed;
do not assume these ports are still running. In the previous investigation,
REA 6.5.0's attached/native adapters rejected the server catalog/producer schema.
Direct read-only queries through `rebuild/research/004/query.py` worked; its
allowlist, raw responses and REA failures are retained. Do not change global
tool configuration or restart completed analysis just to bypass this issue.

Useful 004 seeds: reader `0x466AF0`, descriptor/audio loader `0x466C80`, factory
`0x414EC0`, renderer `0x419830`, counts `0x43FF60`, spawner scan `0x440130`,
initialization `0x440370` / `0x440660`, trigger handler `0x422280`, pickups
`0x429360`, camera `0x44F1F0` / `0x44F470`, exit opening `0x44F8F0`.
Use the report's exact scopes and evidence; exploratory filenames are not proof
of a function's purpose. Handle producer truncation/pagination explicitly.

## Build, validation and workflow

Windows, Visual Studio 2022/v143 and a Windows SDK; **x86/Win32**, not x64.
Run from the repository root:

```powershell
powershell -File rebuild/Build.ps1
powershell -File rebuild/Build.ps1 -Checks
rebuild/bin/Win32/Debug/Sven2Checks.exe --editions
rebuild/bin/Win32/Debug/Sven2Checks.exe

powershell -File rebuild/Build.ps1 -Configuration Release
powershell -File rebuild/Build.ps1 -Configuration Release -Checks
rebuild/bin/Win32/Release/Sven2Checks.exe --editions
rebuild/bin/Win32/Release/Sven2Checks.exe

# Desktop session required; run native visual checks sequentially
rebuild/bin/Win32/Debug/Sven2Checks.exe --edition-visual
powershell -File rebuild/Test-PortableBuild.ps1
```

Run checks appropriate to each change; do not repeatedly rerun broad suites
after they pass without a new reason. Native visual runs should be serialized.
Record actual build/test results and remaining manual checks in progress notes.
Do not equate console sound requests or a successful catalog simulation with
verified native playback/gameplay parity.

Baseline: M15's Debug/Release builds and four combined/fallback suites passed.
The December cleanup additionally rebuilt Debug and the relocated decoder and
passed the game's startup probe; it did not rerun the full gameplay suite.
No v12 runtime/editor tests exist yet.

Keep output/logs/fixtures under `rebuild/runtime/`. Update
`rebuild/research/004/PROGRESS.md` after each milestone with completed work,
evidence/addresses, open questions, validation and the next concrete task.
Preserve the user's edits and current diff. Do not spawn subagents unless the
user changes the prior preference. Keep research/tool output focused.

## Files and data that must survive

- Source assets remain under `assets/ZWO` and `assets/XXX`; do not move them.
  Original 004 inputs are under `games/sven004`.
- Original games/packs, native dumps and research are valuable source evidence.
  Preserve them. A `rebuild_working_copy` backup, if present, is frozen.
- Never modify the original `SvenLevelEditor_m1_fix2` beta under `codexhandoff`
  or its archived experimental copies.
- `rebuild/bin/Win32/{Debug,Release}/assets` and `saves` can contain custom work.
  Do not delete them as build junk. Normal deployment preserves them;
  `-RefreshAssets` is an explicit overwrite operation, not a routine test flag.
- Root cleanup moved old utilities to `tools/{decoder,dumper,levellogger,patcher}`
  and early tests to `archive/experiments`. Active tests are `rebuild/tests`.
  Historical scripts may retain old paths; inspect them before execution.
- Keep the selected research guides visible to Git. Raw exports, captures and
  fixtures remain local/ignored; preserve useful findings in current handoffs.

Start with milestone 1 when implementation is authorized. Do not reopen the
accepted editor review or enable an incomplete 004 gameplay path during codec work.
