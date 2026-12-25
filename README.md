# SvenBomwollen-Reversal

Reverse-engineering an old childhood favourite for fun, and building tools to understand, edit and play it again.

![Project preview](thumbnail.jpg)

The active project is a **C++ reconstruction of Sven Zwo and Sven XXX** with
FSR1 scaling, local multiplayer and an integrated level editor. Both games'
**234 supplied levels** load together using shared XXX gameplay. Sven 004 has
been researched; its implementation and old-format converter are next.

## Build and play

On Windows, install Visual Studio 2022 with **Desktop development with C++**,
v143 tools and a Windows SDK. Original engine DLLs under `games/sven2` and
extracted data under `assets/ZWO` and `assets/XXX` are required.
Run from the repository root:

```powershell
powershell -File rebuild/Build.ps1
powershell -File rebuild/Run-Sven2.ps1

# Release build
powershell -File rebuild/Build.ps1 -Configuration Release
powershell -File rebuild/Run-Sven2.ps1 -Configuration Release
```

The solution targets **x86/Win32**. FSR1 is the default; F6 cycles filters, F7/F8
adjust sharpening and F11 toggles fullscreen. Choose **1 Spieler** or **2 Spieler**;
configure bindings in **Hilfe > Steuerung**. Zwo packs also support two players.
For the original Zwo resource/control fallback, pass `-DataDirectory assets/ZWO`.

Builds deploy a portable folder under `rebuild/bin/Win32/Debug` or `Release`,
including the executable, DLLs, assets, saves and logs. Builds preserve custom
runtime packs and existing saves. `Build.ps1 -RefreshAssets` explicitly replaces
runtime asset copies with the source assets. Keep the whole portable folder
when copying the game elsewhere. See [the rebuild guide](rebuild/README.md).

## Integrated editor

Click **Editor** on the title screen, or press **F3** during gameplay to edit the
current map. The editor supports Zwo/XXX folder packs, blank/imported/duplicated
levels, reordering/deletion, scenery, animals, enemies, items, collision,
teleports and random spawners. Themes can be mixed across installed packs.

The movable thumbnail sidebar includes properties, raw inspectors and visibility
layers. It supports natural/stacked/floor scenery depth, animal placement
defaults, teleport/link guides, zoom/pan, undo/redo and level/CSV exports.

- **Ctrl+S** saves a separate complete folder pack.
- **F5** playtests without recording scores or changing the authored level.
- **I** opens properties, **L** layers, **O** the placed-object list.
- **H** hides the interface; **Ctrl+wheel** zooms and middle-drag pans.

See [editor controls and workflows](rebuild/EDITOR.md).
The [standalone C#/WPF editor](editor/README.md) is retained for direct `.pak`/`.dat`
workflows. It requires the .NET 8 SDK and starts with `editor/Start-Editor.cmd`.

## What has been rebuilt

The supplied Zwo/XXX gameplay includes menus/help, cards/highscores, campaign
progression, score/time/lives, animal/enemy interactions, items/distractions,
teleports, UFO/effects, weather, bonus controllers and local multiplayer.
Implementation used retained native-code evidence, focused regression scenarios
and repeated user testing.

`GameApp`, `GameData`, `GameSession` and `GameUi` coordinate application, resources,
campaign state and presentation. `LevelScene` schedules individual objects owned
by `ObjectManager`, with polymorphic character classes and shared catalogs.
The original engine/audio dependencies are still required; they have not been
rewritten.

Accepted extensions include generated co-op starts for Zwo levels, flower/stink
effects on other animals' impatience, an accessible card gallery, a debug menu,
loose-file assets and portable saves. These intentionally differ from the
originals. Passing our checks does not prove frame-for-frame native parity.

## Roadmap

| Stage | Status |
|---|---|
| FSR1 scaling | Complete; default presentation |
| Supplied XXX content with Zwo compatibility | Implemented and user accepted |
| Integrated editor | Implemented and user accepted; final parity review waived |
| Sven 004 and old-format converter | Analysis complete; implementation pending |

004 adds a 60x45 scrolling world, 2048 larger object records, changed packed
fields/IDs, additional animals, vehicles, linked triggers and exits. Start with
[the 004 analysis](rebuild/research/004/REPORT.md) and
[implementation handoff](rebuild/research/004/PROGRESS.md).
Earlier milestones remain in [XXX progress](rebuild/research/xxx/PROGRESS.md)
and [editor progress](rebuild/research/editor/PROGRESS.md).

## Repository layout

| Path | Purpose |
|---|---|
| [rebuild/](rebuild) | Active C++ game/editor, solution, scripts and native regression checks |
| [assets/](assets) | Source loose-file data under `ZWO` and `XXX`; keep it in place |
| [games/](games) | Original games, packs, engine DLLs and local IDA databases |
| [editor/](editor) | Standalone WPF archive editor |
| [tools/](tools/README.md) | Archive decoder and earlier native research utilities |
| [Verified format guide](docs/VERIFIED_FORMAT.md) | Original level/archive format notes |
| [archive/](archive/README.md) | Early pack experiments, editor milestone notes and original README research |
| [codexhandoff/](codexhandoff) | Original local handoff and untouched beta/tools |
| [screenshots/](screenshots) | Original research illustrations |

Detailed evidence lives locally in `rebuild/research/`; raw exports, generated
captures and IDE/build output remain ignored by Git. Selected overview/handoff
documents are tracked. `rebuild/runtime/` holds generated check fixtures/logs;
deployed `bin/.../assets` and `saves` folders may contain user work.

## Validation

```powershell
powershell -File rebuild/Build.ps1 -Checks
rebuild/bin/Win32/Debug/Sven2Checks.exe --editions
rebuild/bin/Win32/Debug/Sven2Checks.exe

# Native visual captures; requires a desktop session
rebuild/bin/Win32/Debug/Sven2Checks.exe --edition-visual

# Portable deployment check
powershell -File rebuild/Test-PortableBuild.ps1
```

The combined suite covers 234 supplied maps, Zwo co-op placement and targeted
game/editor regressions. The fallback suite covers the 105 Zwo maps. Detailed
milestone evidence remains under `rebuild/research`. Original experiments under
`archive/experiments` are separate from the current `rebuild/tests` suite.
