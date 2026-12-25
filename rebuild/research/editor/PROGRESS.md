# Integrated editor implementation progress

## Accepted editor stage

The user accepted M1-M15 and explicitly waived the final standalone-editor parity
review. The integrated editor stage is complete for the agreed Zwo/XXX scope.
The next implementation stage is Sven 004; historical pending acceptance text
below records the original checkpoints, not current blockers.

## M15: teleport pool and actor/item link annotations

2026-11-26. Completed checkpoint. User accepted
M14. Scope is read-only link visualization, not gameplay or format changes.

- View adds an opt-in Links layer. P1/P2/... labels follow actual destination
  table order, P- marks a puddle outside the table, W marks a water entry; each
  displays its raw cell index. Selected P/W cells show cyan dashed candidate
  lines/crosses. Reused the current shared PlayerCharacter::Teleport pool rules:
  random shared pool, self excluded only with multiple destinations, and a free
  adjacent exit attempted after selecting one target. No fixed-pair claim or
  blocked-exit simulation. Empty pools have no stale lines.
- Visible characters/items show green/gold authored object-center-to-cell links
  and slot tags. Reused standalone Renderer.DrawActorTileLink's established
  object/cell geometry and native stride. Hidden actor/item layers suppress their
  links; scenery is excluded. Drag previews follow the moving sprite while the
  endpoint remains its authored cell until commit.
- One lazily allocated keyed raster holds clipped dashed lines/crosses; existing
  viewport transform scales/pans it and labels together. Overlay draws after the
  world and before UI, does not participate in picking, exports/history or F5.
  Existing Layers tests include the new toggle. No new assets/dependencies,
  binary fields, gameplay changes, REA/IDA calls or subagents.
- Focused regressions cover line rasterization/clipping, multi/single-self/empty/
  unregistered-source pools, table-order labels, no stale drawing, actor/item
  endpoints, movement/undo, layer independence, zoom and playtest isolation in
  both v6/v7. First visual run found a test pointer comparison for separately
  owned XXX glyph sprites; compare rendered glyph dimensions/pixels instead.
  Final combined Debug visual suite passed and XXX link/sidebar capture inspected.

Final evidence is recorded in `m15-validation.json`. Debug/Release game/check
builds and all four combined/archival suites passed (234 combined maps, 105 Zwo
co-op maps, 105 archival maps). Both-format native/zoom captures generated; XXX
link/sidebar and Zwo zoom captures inspected. Formatting, diff and project-entry
checks passed. Live FSR toggling, selection and readability remain manual.
Next bounded milestone: final comparison against the standalone editor, then
Sven 004 and the old-format converter after editor acceptance.

## M14: animal facing and impatience placement defaults

2026-11-26. Completed checkpoint. User accepted
M13 and the scenery correction. Scope is animal placement defaults only; link
annotations and the final editor parity review remain separate milestones.

- AnimalPlacement is a small typed value owned by the palette, initially facing
  0 and impatience 6. For a selected animal in All/Actors, the footer's left/right
  halves cycle facing 0..3 and impatience 0..10; right-click reverses. Values carry
  across animal choices/level switches for the current editor, not across launch.
- Classification uses ObjectCatalog, not kind-number arithmetic. Non-animal
  choices retain their existing controls. Thumbnails use the selected standing
  frame with the existing frame-keyed cache; the live ghost matches placement.
- LevelDocument.Place accepts optional animal settings, validates category and
  bounds before mutation, then writes facing/frame/impatience inside the existing
  single Change. Existing default calls remain unchanged. No source-format or
  gameplay changes, automatic rewriting, new files/dependencies or REA work.
- Regression covers every supported animal family/four directions, both impatience
  endpoints, invalid values/non-animal rejection preserving bytes/redo, cell link,
  exact one-step undo/redo, previous defaults, saved v6/v7 reload and gameplay
  initialization. Native LevelScene rounds odd impatience down to an even value;
  this existing loader behavior is retained and documented.
  UI checks cover footer cycling/wrap, no mutation of existing animals, matching
  ghost and actual/repeated placement. Native XXX sidebar capture inspected.

Final evidence is recorded in `m14-validation.json`. Debug/Release game/check
builds and all four combined/archival suites passed (234 combined maps, 105 Zwo
co-op maps, 105 archival maps). XXX sidebar/ghost capture inspected; both source
formats captured. Formatting, diff and project uniqueness checks passed. Manual
FSR clicking and animal preview/playtest acceptance remains.
Next bounded milestone: teleport/link annotations; then final old-editor parity
review before beginning the Sven 004/converter stage.

## Scenery depth correction after M13

2026-11-26. Completed correction checkpoint. User-created
Debug ZWO/Editor_1 inspected read-only: grass06water slots 8/9/10/11 had depth
adjustments -313/-99/-100/-314. The old automatic overlap stack propagated the
bottom of large river bitmaps and earlier custom offsets into new grass.

- New scenery defaults to native world-sorted depth adjustment 0, without overlap
  inflation. Characters continue sorting on either side of its actual ground
  line. Gameplay renderer, collision, source packs and user pack bytes unchanged.
- Scenery palette footer explicitly cycles Natural / Stack scenery / Floor;
  right-click reverses. The previous stacking remains available by choice and
  retains its recycled-slot and atomic placement-undo guarantees. Floor placement
  uses the already supported native signed maximum depth convention.
- Object Properties adds Natural depth Reset, clearing custom depth and low-byte
  foreground pass in one Change, preserving other raw words and undo/redo. It can
  repair existing custom levels without silent bulk migration.
- Scanned the 234 supplied maps' authored scenery records to check whether a
  universal texture default exists: 609 texture/frame profiles, 469 with multiple
  pass/depth values. `scenery-depth-inventory.json` retains counts and sample map/
  slot evidence; it is research only, not a runtime data dependency. Download
  grass05/06water commonly use adjustment 0, rivers commonly 500. No speculative
  filename classifier or automatic per-texture depth table was added.
- New focused regressions reproduce grass over a 240x360 river, repeated natural
  placement without drift, native farmer sorting on both sides, floor placement,
  repair preserving unknown data, undo/redo, and palette/property routing for
  both level formats. Existing stacking regression now opts in explicitly.
- Initial visual run exposed a test lookup using a file slot as a runtime index
  after XXX's unused second player was omitted. Changed the fixture to typed
  ObjectManager lookup; final combined Debug visual run passed without warnings.

Evidence is recorded in `scenery-depth-validation.json`. Debug/Release game and
check builds and all four combined/archival suites passed. XXX farmer-front and
Properties captures and Zwo palette capture inspected; format/diff/project entry
checks passed. Manual FSR testing of the user's exact farmer/river scene and
selected-object repair remains open.
This correction does not advance the next roadmap milestone: animal placement
facing/impatience defaults, then link annotations and final editor parity review.

## M13: project level ordering, deletion and structural history

2026-11-26. Completed checkpoint. Scope is project
level management only. Reuses the Project levels picker instead of adding more
rows to the compact Properties panel.

- The list focuses/scrolls to the current level. Search/arrows/wheel highlight a
  target; Earlier/Later swap with a neighbor in the same levelset. Membership and
  other levelsets remain unchanged. Click/Enter still opens a level for editing.
- Delete confirms on a second click for the same entry. Escape, search/navigation
  and other actions disarm it. The model rejects removing the last project level;
  deleting an episode's final level leaves no empty episode in saved XML.
- Separate project Undo/Redo buttons and list-scoped Ctrl+Z/Y/toolbar Undo/Redo
  restore reorder/delete, blank/duplicate/import, pack name and episode assignment.
  Outside this modal list, undo remains document-local. Structural snapshots share
  documents to preserve all edits, resources and independent document history.
  Stable in-memory entry IDs make reorder dirty detection correct even when both
  entries have the same episode name. Savepoints survive save and undo/redo.
- Structural history retains 128 actions. A new structural action clears redo;
  full Open/New resets it. Removed documents are retained only by history; no new
  dependency, serialization format, source asset edits or gameplay changes.
- New checks cover same-episode/interleaved ordering, boundaries/no-op history,
  selected document identity, restored document undo, structural savepoints,
  failed deletion save preserving the prior descriptor, empty-episode removal,
  binary/source preservation, pack reload/gameplay, added/imported/name/episode
  history, branching/reset/cap, filtered indices, scrolling, confirmation/cancel,
  no-match undo and toolbar/ordinary undo scope. First combined run exposed a test
  fixture catalog-refresh omission; corrected and retained its initial log.

Final evidence is recorded in `m13-validation.json`. Debug/Release application
and check builds and all four combined/archival suites passed (234 combined maps,
105 Zwo co-op maps and 105 archival maps). Native management/confirmation captures
were generated for both formats; XXX confirmation and Zwo management inspected.
Formatting, project-entry uniqueness and diff checks passed. Physical FSR
acceptance remains manual.
Next bounded milestone: animal facing/impatience defaults before placement, then
teleport/link annotations and final standalone-editor parity review.

## M12: CSV inventories and standalone level export

2026-11-26. Completed checkpoint. Scope is CSV inventories and standalone `.lvl`
export; project reorder/delete remains the following milestone.

- Props/Project appends Export .lvl, Object CSV and Cell CSV actions without
  shifting existing project controls. Native Save As dialogs provide default
  extensions, Unicode/renamed filenames, overwrite prompts and cancellation.
- LevelDocument exports the current binary bytes unchanged (v6/v7, unknown words,
  floor depth and metadata in the level remain intact). This deliberately does
  not package XML resource mappings, display title, music or art; Ctrl+S remains
  the complete folder-pack operation. Exports do not mark the project saved or
  add history entries.
- Object CSV contains all 256 slots plus convenience numeric columns and 25
  signed raw words. Cell CSV contains all 374 records, logical grid positions,
  visible/border flag and six signed raw words. Classic locale, decimal dots,
  comma delimiters and CRLF rows keep results independent of regional settings.
- External export paths reject incorrect extensions and the canonical active
  asset directory, including case variations and linked paths. The shared
  AtomicWrite now reserves unique temporaries with CREATE_NEW, writes/flushes,
  atomically replaces and cleans failures. This preserves unrelated old `.tmp`
  files and avoids truncating temporary aliases; existing folder saves/playtests
  keep the same interface and retained-destination failure behavior.
- Tests cover exact renamed/Unicode level export/import, all CSV records/words,
  signed-bit reconstruction and border counts, unchanged bytes/history/dirty
  state, extension/asset/case/link protection, hard-link alias replacement,
  read-only failure preservation and temporary cleanup. Existing failed-pack-save
  regressions exercise the shared writer too.

Final evidence is recorded in `m12-validation.json`. Debug/Release game and check
builds passed, as did all four combined/archival regression runs (234 combined
maps, 105 Zwo co-op maps and 105 archival maps). Both Project export panel
captures inspected; formatting, diff whitespace and project entry checks passed.
Actual Save As interaction and physical FSR remain manual.
No new dependency, asset changes, reverse engineering or subagents.
Next bounded milestone: project level reordering/deletion. Remaining standalone
parity includes animal placement defaults and teleport/link annotations.

## M11: raw object/cell inspector and title Editor button

2026-11-26. Completed checkpoint. Scope is the queued raw-inspector milestone plus
the requested title button. Reused standalone EditorCommands.cs raw handlers,
existing serialized word layout, current validation and editor bootstrap.

- Main menu Editor sits just above Exit, preserving native footer positions.
  XXX uses existing frames 10/11; archival Zwo also contains Editor frames 8/9.
  Mouse hover/click and title keyboard traversal activate UiAction::Editor.
  Submenus retain their original buttons; title quit confirmation retains the
  title artwork/buttons. GameApp shares the existing F3 bootstrap, music and
  close guard; title launch starts a fresh blank project, preserving any session.
- RawInspector is a self-contained sidebar tab, completing the existing two-row
  tab layout. It follows selected objects/cells, accepts manual slot/cell indices,
  exposes 25 object words and all 374 six-word cell records including inactive/
  border records. Decimal/hex entry, float bit readout, paging/wheel/word arrows,
  text focus/cancel and pending-value save/playtest commits reuse editor input.
  Pending text participates in the native window-close guard; raw-panel paging/
  delete keys do not leak into world movement/deletion.
- LevelDocument raw read/write APIs update one word through validated Change.
  Unrelated bytes remain exact; undo/redo/export remain atomic. Known float,
  size, sprite/frame and depth-overflow checks reject unsafe values; kind/tile/
  cell ownership uses existing tools. Live position edits repair links. Cell
  terrain reuses puddle-table logic; raw spawners share ValidateSpawner with the
  normal brush, retaining 16-marker caps. XXX help IDs retain the known range.
- Raw Object/Cell modes select the corresponding canvas tool, so inspecting
  cannot accidentally keep an old placement brush active. Packed unknown bits
  remain editable; existing opaque/native data is not reinterpreted globally.
- Tests cover menu asset/hover/mouse/keyboard/submenu behavior; all record bounds,
  exact raw bits and undo/redo, rejected ownership/range/frame/float/depth edits,
  link-safe movement, packed words and marker caps, index/hex/paging/focus UI,
  moved sidebar, cell picking beneath scenery, and saved unknown-bit roundtrip.

Debug/Release application/check builds and all four combined/archival suites
passed: 234 combined maps, 105 Zwo co-op simulations and 105 archival maps.
Native XXX menu and both-format raw object/cell captures inspected. Formatting,
project uniqueness and git diff checks pass. Full evidence: `m11-validation.json`. Physical FSR menu launch/
keyboard/mouse acceptance remains manual. No new dependencies or REA/IDA work;
original assets and standalone editor unchanged. Prior M9/M10 edits preserved.
Next bounded milestone: CSV inventory and standalone .lvl export. Project
reordering/deletion, animal placement defaults and link annotations remain.

## M10: persistent scenery placement, Escape and floor artwork

2026-11-26. Completed checkpoint. User-requested scenery workflow supersedes the
old one-shot default; continuous tile painting remains intact.

- Scenery Place stays active after each left-click. Right-click deletes one
  opaque visible scenery hit using the shared picking path; in placement mode
  it can target scenery under actors while preserving those actors. Select-mode
  right-click deletes only topmost scenery. Each action keeps its own undo entry.
  No repeated placement/deletion from simply holding a mouse button.
- Escape leaves placement/cell-selection or clears a selected object and returns
  to ordinary Select without edits/close warnings. Text/picker cancellation and
  playtest return keep priority. F3/toolbar Close explicitly use the close path,
  retaining dirty-work guards independently of selected objects.
- Props/Object adds Draw at bottom for scenery. The named editor convention is
  the native signed depth adjustment's maximum, with sorted render pass 0.
  Native Y+height-adjustment sorting puts this beneath actor depths without new
  level fields, sidecars, runtime branches or changing original scene rendering.
  Packed unknown bytes are preserved. Moves and texture edits retain it.
- Floor state disables manual depth/earlier/later editing until switched off;
  disabling restores natural offset 0 (Undo restores the prior setting).
  Foreground explicitly clears floor state. Ordinary reorder ignores floor
  scenery so it cannot produce an extreme offset while reordering world art.
- Tests update the old one-shot expectations and cover repeated clicks,
  right-click delete/undo, Escape placement/selection, property toggle/undo/redo,
  actor rejection, native saved/reloaded floor rendering during movement,
  texture/position retention and foreground transitions for both formats.

Debug/Release application/check builds and all four combined/archival suites
passed: 234 combined maps, 105 Zwo co-op simulations and 105 archival maps.
Floor Properties/playtest captures inspected for both formats; formatting,
project uniqueness and git diff checks pass. Evidence: `m10-validation.json`.
Physical FSR clicking and floor overlap acceptance remain manual.
No new reverse engineering, assets, format version or gameplay behavior changes.
Next planned standalone parity remains raw object/cell inspection.

## M9: continuous tile painting

2026-11-26. Completed checkpoint. Scope is continuous painting only; raw inspectors,
exports and project conveniences remain separate milestones.

- Left/right drag paints/erases the selected terrain or spawner layer. Brush and
  erase mode are fixed for the gesture. Bresenham tile interpolation fills sparse
  and diagonal motion; world coordinates reuse the existing inverse viewport.
  Each visited cell is attempted once. Existing actor/item protection, spawner
  rules, unknown-field preservation and native 16-marker limits are unchanged.
- LevelDocument holds a temporary pre-stroke snapshot, while each cell still
  passes the existing validated Change path and updates the live canvas. Only
  finishing a changed stroke adds one history entry and clears redo. Empty or
  net-zero strokes preserve history/redo. Undo/redo and MarkSaved finish grouping.
- Canvas strokes own mouse input until release, so crossing UI cannot activate
  controls. Panel/outside samples suspend the line; interpolation also excludes
  covered intermediate cells. Reentry starts at its new cell, without bridging
  the suspended region. Invalid cells are skipped and reported, not overwritten.
- Release, tool/view commands, save, F5, close and focus loss finish the group.
  Escape finishes without closing. GameApp explicitly finishes painting while
  its window is inactive. RightHeld is polled independently from RightClick.
- Tests cover single stroke undo/redo, right-erasing, no-op redo preservation,
  sparse/diagonal interpolation, linked actors/items, UI crossing and resume,
  zoom/pan input, all puddle/spawner caps, and focus/playtest stroke boundaries.

Debug/Release application/check builds and all four combined/archival regression
runs passed: 234 combined maps, 105 Zwo co-op simulations and 105 archival maps.
Stroke captures for both source formats inspected. Formatting, unique project
entries and git diff checks pass. Evidence and hashes: `m9-validation.json`. One initial native visual
suite lost its drawing surface during existing item captures before reaching
editor tests; the complete rerun passed without engine changes. Physical FSR
stroke feel remains manual acceptance.

Next bounded milestone: raw object/cell inspection. Remaining standalone parity:
CSV inventory, standalone level export, animal placement defaults, teleport/link
annotations and project deletion/reordering. No new reverse engineering needed.

## M8: viewport, visibility layers and scenery placement order

2026-11-26. Completed checkpoint. Scope is the accepted next viewport/layer work,
plus the user's later-placement overlap request. Existing native renderer,
standalone zoom/pan handlers and saved depth research reused; no IDA work.

- Ctrl+wheel zooms at the cursor from 25% to 400%; middle-drag pans, 0 resets.
  EditorViewport owns the transform and clipped nearest-neighbor world
  composition; engine/gameplay sprite drawing remains unchanged. UI stays in
  screen coordinates. Input and rasterization sample the same pixel centers.
  World-coordinate placement, picking, dragging and painting share the inverse.
- View tab/L exposes background, scenery, players, animals, enemies, items,
  special actors, tiles/spawners, grid and slot labels. Hidden objects are not
  canvas-pickable; document/list data remains intact. Thumbnail selection reveals
  its layer. Tabs now use two rows, leaving each label readable.
- Camera/layers are editor state, preserved across sidebar movement and playtest;
  they do not dirty files or enter undo history. Native playtest has no editor
  layer/zoom filtering. Pan gestures capture input across the UI and handle
  window exit/reentry without applying the out-of-window sentinel as a delta.
- New world-sorted scenery checks actual keyed opaque overlap with earlier
  scenery. A saved integer depth offset puts it above those overlaps, even if
  its natural bottom edge is higher or its slot is recycled. Unrelated scenery
  keeps its natural depth. All changes are in the same placement history entry.
  Existing source records, native actor sorting and explicit foreground passes
  are preserved. Reference: standalone DrawOrder.cs / native sub_40D6F0,
  Y + height - depth offset; original pair-swap sorting stays intact.
- Added checks for anchor/zoom limits, projected pixel roundtrips, keyed frame/
  mirror/clip rendering, pan, zoomed tile painting and actor placement/drag,
  all layer toggles and hidden picking, playtest isolation, slot reuse/history,
  and exported level rendering of new overlapping scenery.

Debug/Release application/check builds and all four combined/archival Zwo suites
passed: 234 combined maps, 105 Zwo co-op map simulations and 105 archival maps.
Native zoom/pan and View captures inspected for both source formats. Formatting,
project-entry uniqueness and git diff checks pass. Full logs, sources, binaries
and capture hashes: `m8-validation.json`. Physical FSR interaction remains manual.
Next remaining standalone parity: continuous tile painting, raw inspectors,
CSV inventory, standalone level export, animal placement defaults, teleport/link
annotations and project deletion/reordering. Do one bounded milestone at a time.

## M7: unified movable sidebar and editor music loudness

2026-11-26. Completed checkpoint. User accepted M6 and requested embedded properties,
a movable sidebar and title-matched editor music.

- The floating inspector is replaced by a Props tab alongside All/Scenery/Actors/
  Items/Tiles. I opens Props or returns to placement. Its existing Level/Object/
  Cell/Project editors, validation, history, pickers and project actions are reused.
  Removed the independent inspector header, drag and collapse state.
- Sidebar is 320px wide with a 500px height, including the shared header/tabs.
  Drag the header to move it; position persists between placement/Props, hiding
  and playtest. Bounds clamp to the visible game area, respecting toolbar/status.
  Pointer gestures remain captured until release, preventing world/toolbar edits.
  The common header also remains draggable while a property chooser is open.
- Properties, rendering, pickers and canvas hit regions derive from the same
  moved sidebar bounds. Grid remains in the header; the instance browser is
  retained separately. No serialization/gameplay behavior changes.
- Measured title Tune01 (`Sven3Dance.ogg`): -10.35 LUFS. Supplied editor WAV was
  -31.24 LUFS with -17.09 dBTP peak. Two-pass FFmpeg loudnorm produces -10.44 LUFS,
  -0.97 dBTP without changing PCM16/stereo/48kHz or duration. Source editor.wav
  intentionally updated for this requested volume correction; original saved as
  `rebuild/runtime/editor-music-original.wav`. No global/device volume changes.
  Exact filter, hashes and measurements are in `m7-audio.json`; FFmpeg is only
  an authoring tool, with no added build/runtime dependency.
- Checks updated to use the shared properties geometry and exercise translated
  fields, sidebar drag, bounds clamping, old-region canvas access, tab position
  retention and no authored-data mutation during movement. Existing editor and
  both source-format regressions are retained.

Debug/Release application and checks builds and all four combined/archival
runs passed (234 combined maps, 105-map Zwo co-op coverage, 105 archival maps).
Native movable Properties captures for both source formats inspected. Keyed
thumbnails, all properties/project operations, painting, exports, playtest and
six native WAV/OGG transitions remain covered. Source/Debug/Release normalized
WAV hashes match. Formatting, project-entry uniqueness and git diff checks pass.
Full evidence is in `m7-validation.json`; loudness measurements in `m7-audio.json`.
Audible volume balance and physical FSR interaction remain manual acceptance. Next milestone remains zoom/pan and visibility layers.

## M6: sidebar replaces the placement-selector toolbar

2026-11-26. Completed checkpoint. The user accepted the M5 sidebar and requested
that it replace the second toolbar row, including all remaining placement tools.

- Removed the second-row category/type sliders and their input regions. The
  sidebar now starts at y=26 and the remaining canvas accepts clicks there.
  Main toolbar Select/Place/Tiles/Undo/Redo/Save/Playtest/Close remain intact.
  Place opens the sidebar; Tiles opens its Tiles tab. B toggles it; H hides UI.
- Sidebar tabs: All, Scenery, Actors, Items, Tiles. Actors includes player starts,
  animals, enemies, mermaid and emitters supported by the active runtime. No
  separate Special category is needed in the UI.
- One shared brush catalog drives both the sidebar and existing paint/erase,
  wheel shortcuts and cell-inspector names. Tiles exposes all eight existing
  terrain/spawner brushes with keyed color icons, D/P/M spawner labels and
  two-line captions. Choosing a brush does not mutate the document; left/right
  clicks paint/erase only the selected terrain or spawner layer.
- Props and Grid moved to the sidebar header; I, A and N retain the existing
  property/anchor/snap shortcuts. Inspector/object-list layout clamps use the
  new toolbar boundary. Music, serialization and gameplay behavior unchanged.
- Extended tests cover all eight brushes, no mutation on selection, preservation
  of the other tile layer, right-click erasure, both header actions, all available
  special actor choices, main Tiles reopening, removed-row rendering and canvas
  access. Existing scenery placement tests now choose through the sidebar.

Debug/Release application and checks builds passed, plus all four combined and
archival Zwo regression runs (234 combined maps, 105 Zwo co-op simulations and
105 archival maps). Both source-format Tiles captures were visually inspected.
Formatting and git diff checks pass. Evidence and hashes: `m6-validation.json`.
Physical FSR interaction remains manual.
No new research, source-asset edits or changes outside rebuild were needed.
Next bounded milestone remains zoom/pan and visibility layers/labels/links.

## M5: visual placement sidebar and supplied editor music

2026-11-26. Completed checkpoint. Procedural music experiments are paused;
the supplied `assets/XXX/SvenXXX/sfx/editor.wav` is the editor soundtrack.

- B/Palette toggles a docked visual placement sidebar, initially visible.
  All/Scenery/Actors/Items tabs, text search and wheel scrolling expose the
  active theme's scenery plus the shared runtime's registered characters/items.
  O retains the separate browser of already placed instances and hides the
  palette. B/H release the left canvas area for editing.
- Thumbnails use the existing placement-preview sprite/frame metadata. Cached,
  aspect-preserving keyed scaling avoids magenta fringes without modifying art.
  Clicking a thumbnail selects the existing placement tool; it never edits a
  level until canvas placement. Native links/collision, centered scenery and
  one-shot scenery placement retain their existing paths.
- Sidebar clicks own their pointer gesture until release, cannot activate Undo
  while dragging across the toolbar, and respect the floating inspector/modal
  picker priority. Search takes keyboard focus; Ctrl+S/F5 remain available.
- The requested WAV loops while editing; F5 uses the active level's music and
  returns to the editor track afterward. Editor close restores the exact prior
  menu/game track (including highscore music). Audio-disabled runs remain silent.
  Pure Zwo or missing WAV falls back to the level's music.
- The original OGG streaming loader terminated the native check on the PCM WAV.
  WAV music therefore uses Windows PlaySoundW with explicit async/loop flags;
  StopMusic cleans up both paths. OGG and SFX stay on the legacy engine backend,
  including the separate looping UFO channel. No audio transcoding/dependency.
- Existing researched formats/catalogs/preview factories reused. No REA/IDA
  work, source-asset moves or standalone-editor/backup changes.

### Validation

Debug/Release application and check builds passed. Debug `--edition-visual`,
Release `--editions` and both archival Zwo runs passed: 234 combined maps,
105 Zwo co-op map simulations and 105 archival Zwo maps. Six actual WAV/OGG
transitions passed through Windows/engine playback. Both-format palette captures
were inspected. Only existing PlayerCharacter.cpp:684 C4244 warnings remain.
Formatting, project-entry uniqueness, source/deployed WAV hash equality and git
diff checks pass. Results and hashes are recorded in `m5-validation.json`.
Focused checks cover keyed thumbnails/frame selection/transparent holes,
search/filter/scroll, actor/item/scenery placement, UI gesture ownership,
hidden-sidebar canvas access, shared XXX animals on both source formats,
archival Zwo availability, editor/playtest track selection and six native
WAV/OGG transitions. Live listening and physical FSR input remain manual checks.

### Next bounded milestone

After user acceptance, port zoom/pan and visibility layers/labels/links from the
standalone editor. Still outstanding: continuous tile painting, raw inspectors,
CSV inventory, standalone level export, new-animal defaults before placement,
and level deletion/reordering. No new reverse-engineering question blocks M5.

## Earlier scope clarification and music side project

2026-11-26: the first theme was too prominent for the user. A softer revision
is in `rebuild/music/Pixelweide-Soft`, guided by the additional local MP3
`rebuild/music/gamemusic-new.mp3`. 110 BPM, 32 bars (~69.8 seconds), sparse low
lead, warm sustained chords, soft percussion and substantially less pumping.
Original version retained; no editor feature/music integration in this step.
Technical checks and files are documented alongside the revision. Auditioning
the musical fit remains for the user.

The user's intended "object list" is a **visual placement palette/sidebar**:
thumbnails of scenery, animals/actors and items, selected to place new instances.
It is not the M4 browser of already placed instances. Preserve that browser, but
do not count it as completing the requested palette. M5 implements that placement sidebar using the existing sprite/placement
metadata; the standalone `EditorState.cs` and XAML remain the parity reference.

Earlier, feature additions paused for a music experiment. An original
theme demo, score and renderer live under `rebuild/music/Pixelweide`. The reference
files are `assets/XXX/SvenXXX/sfx/Sven3Dance.ogg` and `Sven3Music1.ogg`; no reference
samples/transcribed melodies are used. The full loop is 120 seconds at 128 BPM,
with a 30-second preview and editable MIDI. Technical checks are in its validation
manifest; listening approval is for the user. No editor music integration yet.

## M4: placement accuracy, HUD visibility and persistent object browsing

2026-11-25. Completed checkpoint. Uses the standalone README and placement/list
handlers as the parity reference; no new IDA work or asset changes.

- Corrected the editor cursor hotspot to the same `{ 9, 9 }` offset already
  used by GameUi for the supplied cursor sprite. Previously the visible tip
  was displaced from the input position, contributing to nearby wrong-button hits.
- Scenery defaults to visible-art center, calculated from keyed pixel bounds
  and cached per sprite/frame. A selects legacy canvas origin. A yellow reticle
  displays the chosen anchor. Placement and ghost share one calculation;
  partially off-canvas scenery is allowed while some remains visible. Actors
  keep native cell anchors and serialized collision rules.
- Restored one-shot scenery placement from the standalone editor. P repeats;
  actors and terrain tools retain their existing persistent behavior.
- O/List/Object-list opens a persistent, searchable, scrollable, movable and
  foldable object browser with stable slot/name rows and selected highlighting.
  Selection does not close it; delete/undo and document switching refresh it.
  Search has explicit keyboard focus and commits pending inspector text before
  switching focus. Header/row gestures retain pointer ownership until release.
- H hides all editor panels/toolbars/status and releases their hit regions.
  State is retained for restoration. In playtest it also suppresses game HUD,
  help/card/life overlays and the preview banner through GameSession's optional
  draw flag. Default runtime presentation and all simulation remain unchanged.
- Covered regression cases include UI gestures crossing Undo, releasing then
  legitimately clicking Undo, direct pointer/reticle and ghost/commit equality,
  center/origin/grid anchors, one-shot placement, list filter/scroll/select/delete/
  undo, inspector-to-search focus transfer, hidden UI hit testing, and playtest
  HUD presentation without authored-data changes.

Validation details and final hashes: `m4-validation.json`. Physical FSR input
acceptance remains for the user. No subagents, dependencies, source-asset edits,
original-game/standalone-editor/backup changes or repeated reverse engineering.

Final Debug/Release application and check builds pass without new compiler
warnings. All four final combined/archival suites pass (234 maps, 105-map Zwo
co-op coverage and 105-map Zwo-only regressions). Native captures of both
editions cover placement/list/hidden UI/hidden playtest HUD; cursor and HUD
views were visually checked. Formatting, project entries and git diff checks
pass. See the validation manifest for exact log/capture and binary/source hashes.

### Remaining verified standalone features

Still to port after M5: zoom/pan, visibility layers and labels/links, continuous tile
painting, advanced raw object/cell inspectors, CSV inventory, standalone level
export and new-animal facing/impatience defaults before placement. Existing
animal inspector settings remain available. Multi-selection is not claimed as
an old feature without evidence. Additional useful project operations include
deleting/reordering levels; archive/signature tools remain in the standalone
editor because this runtime deliberately uses folder packs.

Stop at the validated usability checkpoint. Continue with these explicit parity
items after user acceptance; do not restart completed XXX/004 investigations.

## M3: selection, movable inspector, global themes and folder projects

2026-11-25. Completed checkpoint. Addresses all four new user reports and restores
the core standalone pack workflow. Earlier M1/M2 limits below are historical.

- Cell and object selection are explicit: T/Cell/Shift-click bypass sprites;
  V/Object uses opaque-pixel picking and Ctrl-click overlap cycling. Cell mode
  clears stale object selection. Object selection outlines the sprite bounds.
  A searchable object list restores access to obscured objects by slot/name.
- Inspector is 320px wide, content-height sized, draggable and foldable. Hit
  testing uses its actual rectangle. Editing a field commits before a canvas
  click, with validation retaining focus on failure.
- Theme chooser searches all installed Zwo/XXX tilesets. No compatibility
  skipping. Switching changes background/palette and retains existing artwork
  via remapped/merged texture tables, preserving placement, frames and collision.
  Undo restores the exact bytes and metadata. GameData accepts explicitly rooted
  ZWO/XXX resource references without double-prefixing them, including on export.
- LevelProject owns each level document and episode membership. Named new packs,
  valid v6/v7 blanks, duplicate/import/add/switch, episode names and full installed
  pack working copies are integrated through Project properties. F3 from menus
  opens a blank project without requiring a running GameSession. v7 blanks have
  both authored player starts; v6 retains one and existing runtime co-op generation.
- Ctrl+S stages all project maps in a fresh revision and atomically commits the
  descriptor. Failure preserves previous referenced files and all dirty state.
  Successful saves remove only the project's own previous revision files, using
  nonrecursive operations. Source packs remain untouched. Project structure and
  per-level dirty states protect switching/reset/close; undo stays per document.
- Shared EditorFiles handles path containment, atomic writes and XML escaping.
  No new dependencies, reverse engineering, asset moves/edits or subagents.

Validation: opaque overlap/cell-under-scenery picking without mutations; smaller
panel movement/folding and newly exposed canvas; searchable object/theme UI;
cross-edition backgrounds with retained artwork and exact undo; blank starts;
multi-episode/blank/duplicate/imported levels; full pack opening; real native
loads; read-only-descriptor failure/retry preserving all old maps; source byte
preservation. See `m3-validation.json` for final builds/suites/captures and hashes.

Final Debug/Release application and check builds pass, as do all four final
combined/archival suites (234 shipped maps, 105-map Zwo co-op coverage, 105
archival maps). New editor UI captures were inspected, and the final six new
captures match that inspected checkpoint exactly. Formatting/project-entry and
git diff checks pass. Newly imported nonfinite coordinates and unsafe pack-name
characters are rejected before editing/export. Live FSR input acceptance remains
for the user; no native gameplay behavior was changed.

### Updated parity continuation

Completed core project workflows: blank/template projects, named packs/levelsets,
registered imports, duplicate/new levels, switching staged levels and opening all
levels of an installed pack. Folder export intentionally replaces archive writing.
Remaining standalone features: advanced raw object/cell inspectors, CSV inventory,
visibility layers/labels, zoom/pan, continuous painting and additional project
conveniences (remove/reorder levels, standalone export). Help text/layout authoring
and animated bonus canvas remain beyond original parity. The supplied game's
existing features remain accepted; do not restart completed XXX research or 004.

Manual acceptance: F3 on title → Project names/blank levels → global Theme chooser;
T/Cell on a puddle under artwork, V/Ctrl-click or Object list for art; drag/fold
inspector and edit the newly uncovered area; add/import/switch levels, Ctrl+S,
return to menu and play the generated pack. Check logical input with FSR enabled.

## M2: standalone authoring feature restoration

2026-11-25. M1 was user-tested and working; the user requested the missing
standalone authoring tools. Implemented all six explicitly reported areas and
the associated inspector controls. Final validation is recorded in
`m2-validation.json`. This is the current authoring checkpoint; the M1 notes
below are historical, including their old list of missing property controls.

- **Random spawners:** all three native groups, separate removal, amber group
  overlays, 16-cell limit per group, preserved packed help IDs.
- **Free scenery:** N toggles snap for placement/drag/nudge; 1px/Shift-10px
  keyboard movement; fractional inspector X/Y. Linked actors/items remain on grid.
- **Terrain and teleports:** clear/wall/puddle/water brushes, right-click erase,
  colored overlays, automatic destination addition/removal, explicit ordered
  destination list/rebuild. Native 16-destination limit, no actor-link erasure.
- **Draw order:** depth offset, earlier/later and foreground pass. Fixed editor
  preview to use gameplay's pair-swap ties and foreground slot order. The pass
  is the low byte of object word 4 (byte offset 16), not word 16; the new test
  caught the initial serialization error before completion.
- **Texture packs:** same-edition installed tilesets, asset-based deduplication,
  ID/frame validation, sprite dimension updates, preview and export metadata.
  Incompatible sets are skipped; source libraries remain in place.
- **Level/actor settings:** display title, timer, music, UFO visibility; v7
  weather/bonus flags; animal/enemy facing, animal impatience, scenery frame/ID,
  item permanence and cell direction/help ID. No guessed per-map spawn-period
  field was invented: random-item timing remains the runtime resource parameter.
- **Metadata ownership:** undo/redo/savepoints now store authored bytes and
  LevelInfo together. Preview and export use edited metadata. Playtest music is
  routed through the existing audio-enabled path and restored on return.
- **Interaction:** Props/I inspector with Level/Object/Cell tabs, typed input,
  Enter-only submission (Space remains text), validation/cancel, Ctrl+A and
  Ctrl+click overlap cycling. Panel clicks do not edit underlying world cells.

Reused `editor/LevelOperations.cs`, `DrawOrder.cs`, `AnimalFactory.cs`, the XAML
controls and existing runtime format/catalog logic. No new IDA queries,
asset extraction, source-asset/backup changes, dependencies or subagents.

Validation covers both v6/v7, actual random-item generation and teleportation,
native marker limits, preserved packed bytes, free-placement/nudge and fractional
position input, depth/pass changes, texture dimensions, metadata-only dirty and
undo states, parameter rejection, XML/level export roundtrips and text routing.
Existing combined/archival gameplay coverage remains enabled. Level and object
inspector captures are included with the earlier canvas/playtest captures.
Live FSR mouse/keyboard acceptance and the newly restored authoring UX remain
for the user; the standalone editor itself was only read.

Final Debug/Release application and check builds pass. All four sequential
combined/archival test runs pass (234 combined maps, 105-map Zwo co-op coverage,
105 archival Zwo maps). Level/Object inspector captures for both editions were
visually inspected. Formatting and git diff checks pass. Exact final build/test
logs, source/binary hashes and captures: `m2-validation.json`.

### Standalone parity checklist / next milestones

| Area | Integrated status |
|---|---|
| Object/item/animal/enemy placement, move/delete, player start | Implemented M1 |
| Collision/water/puddles/random spawners, destination controller | Implemented M2 |
| Snap/free scenery, transforms, depth/earlier/later | Implemented M2 |
| Animal settings, frame/texture, timer/tileset/music | Implemented M2 |
| Undo/redo, dirty state, source-preserving save, real playtest | Implemented M1/M2 |
| Overlap selection | Ctrl+click cycling implemented; searchable object list remains |
| Named projects, blank levels, import existing levels, add to levelset, multi-level editing | **Next M3**; retain folder packs rather than restoring archive dependence |
| Layer visibility, object labels/list, zoom/pan, continuous paint/multi-selection | Remaining editor UX milestone |
| Raw six-word cell/25-word object inspectors and CSV inventory | Remaining advanced-tools milestone; validate linkage instead of allowing silent corruption |
| .pak writing/publisher signature status | Legacy standalone archive workflow; not required for packless runtime; keep standalone tool available |
| Version conversion / 004 large-level format | Later 004/converter roadmap stage; preserve current v6/v7 decoding |
| Help text/layout editing and animated bonus-role canvas | Beyond old editor parity; existing records preserved and active in playtest |

Stop after validating M2. After user acceptance, implement M3 named multi-level
folder projects, including blank/import/add-to-levelset flows. Do not label the
whole editor complete while these checklist items remain open.

## M1: edit current level, save a copy, isolated playtest

2026-11-25. Implementation complete; awaiting user acceptance of the in-game
controls. Stop at this checkpoint. No 004 work, subagents or repeated binary
research was needed. Source assets remain in place; the standalone editor and
backup were not changed.

### Completed

- `Editor/LevelDocument` owns authored bytes, parsed level, stable object slots,
  bounded undo/redo and savepoint state. Preserves unrelated bytes and both
  v6/v7 layouts. Factories reuse ObjectCatalog, item metadata, tileset and sprite
  descriptors; placement offsets reuse the existing editor's established rules.
- `Editor/LevelEditor` owns tool selection, catalog palette, wheel selection,
  placement preview, opaque-pixel selection, snapped drag/nudge, animal/enemy
  facing, deletion, independent collision editing, grid and hideable toolbars.
- F3 entry from active/paused gameplay; original game freezes and resumes.
  F5 runs the authored document in a separate GameSession with current player
  count/bindings/audio. Returning does not modify authored or original runtime
  state; preview progress/highscores are not persisted. Private preview files
  are removed on normal editor destruction.
- Ctrl+S atomically writes a separate numbered one-level folder pack, retaining
  source edition/tileset/music. No original-map replacement. Repeated saves in
  that editor session update its exported pack; originals and unknown fields
  remain intact. Paths reject traversal and links escaping the runtime root.
- Pack catalog reload after editor close; GameSession now owns pack/episode
  metadata copies so refreshing cannot invalidate an active game. Reload swaps
  only a successfully parsed catalog. UI selection resets after refresh.
- Unsaved edit guards for editor close and native window close. Mouse input
  reuses the existing logical coordinate mapping for FSR/native display.

### Validation

Final Debug/Release application and check builds passed. Four sequential test
runs passed: Debug `--edition-visual`, Release `--editions`, and both archival
Zwo suites. Existing combined coverage includes 234 shipped maps and 105 Zwo
co-op map simulations; archival runs cover 105 Zwo maps. Editor fixtures run
for both source formats in combined installations and Zwo-only fallback.

Focused tests cover exact byte preservation (including packed unknown bytes),
collision ownership, animal/item/scenery placement and movement, invalid edit
rollback, rotate/delete/undo/redo, last-player protection, row boundaries,
every available authored non-player factory, animation validity, opaque-pixel
drag, palette wheel/ghost without mutation, native wheel accumulation,
source-overwrite/traversal rejection, export/reload/XML roundtrip, live-session
metadata lifetime, playtest isolation/cleanup and native dirty-close guards.

Native editor/playtest captures for both formats were inspected. Build/test
logs, hashes and captures are recorded in `m1-validation.json`. Runtime/test
formatting and `git diff --check` passed. Physical keyboard/mouse use through
the live FSR window remains a user acceptance check; logical tool routing and
native window-message handling were tested programmatically.
Builds retain the existing C4244 integer-to-float conversion warnings in
unchanged `PlayerCharacter.cpp:684`; no editor warnings were emitted.

### Manual acceptance

1. Open a Zwo level, F3, select/drag a bush and an animal. Check that collision
   stays separate for scenery, and moves with actors. Try undo/redo and rotate.
2. Place an item/animal; switch categories to scenery; use C to adjust walls.
   Tab exposes the top/bottom cells; test mouse placement with FSR enabled.
3. F5: check movement, pickups and the new animal. F5 again: edits remain and
   gameplay has not rewritten the document. F3 twice discards unsaved edits.
4. Repeat with an XXX level and two players. Ctrl+S, close editor, return to the
   level menu and load the new Editor_N pack. Confirm original pack unchanged.
5. With an unsaved edit, try closing the game window once; save or close again.

### Next bounded milestone

After acceptance, add an object/property inspector and explicit level metadata
editing, then pack/episode naming and multi-level folder-project management.
Keep serialized records separate from live runtime instances. Reuse this byte
preservation/history model and the existing standalone editor's researched
fields. Do not re-extract or re-inventory assets.

Still outside M1: new blank projects/tileset selection, timer/title/bonus/weather
editing, custom collision shapes/multi-selection, teleport/spawner/help authoring,
full animated/bonus-role editor preview, asset import and standalone distributable
bundles. Existing instances/flags remain preserved and work during playtest.
No new reverse-engineering question blocks this milestone. Future field editors
must use saved evidence or narrowly targeted IDA queries for unanswered fields.

Overall roadmap stays FSR1 (done), XXX (user accepted), integrated editor (M1),
then Sven 004 and old-format conversion. See [controls](../../EDITOR.md).
