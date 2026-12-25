# Standalone utilities

The active game/editor and checks live in [rebuild](../rebuild/README.md).
These projects retain the original archive and native research tooling.

| Directory | Purpose |
|---|---|
| [decoder](decoder) | C# MUDGE archive extraction utility |
| [dumper](dumper) | Historical texture-dumping DLL projects/builds |
| [levellogger](levellogger) | Historical injected level/texture logging |
| [patcher](patcher) | Original executable-patching experiment, retained as research history |

Directories were moved intact from the repository root, including prebuilt
game-specific variants and MinHook dependencies. Native solutions target x86.
Build the decoder with a .NET SDK:

```powershell
dotnet build tools/decoder/decoder.csproj --configuration Release
```

Its arguments remain `<file.dat|file.pak> <output-folder>`.
Earlier experiments are under [archive/experiments](../archive/experiments).
