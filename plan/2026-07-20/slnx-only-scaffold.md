# Scaffold "Create Project" Generates Only an .slnx Solution File

Date: 2026-07-20
Tracking: Issue #88
Status: Planned (implementation not started)

## Summary

Change `ProjectScaffolder` so that when the user opens a folder with no
solution/project and chooses the "create a project" option in the setup prompt,
the extension creates **only an `.slnx` (XML solution) file** — no `.csproj`, no
`Program.cs`, and no project directory. The "single-file (file-based app)" choice
remains unchanged.

Today `CreateSolutionAndProject` writes three files under `ROOT/src/`:
`<Name>.slnx` (referencing `<Name>/<Name>.csproj`), `<Name>/<Name>.csproj`, and
`<Name>/Program.cs`.

## Design decisions

- The `.slnx` content is an empty solution (`<Solution>` open/close pair, UTF-8
  with BOM, CRLF, written via the existing `WriteFileIfMissing`). Verify during
  implementation that VS 2022 opens a zero-project `.slnx`; if the empty element is
  rejected, fall back to including a `<Folder Name="/src/" />` node. The test
  asserts the final chosen shape.
- Placement moves to `ROOT/<Name>.slnx` (folder root) instead of `ROOT/src/`: the
  `src/` directory existed only to hold the project folder that is no longer
  created, and a root-level solution is the conventional layout.
  `HasExistingSolutionOrProject` already scans the root, so re-prompt suppression
  keeps working; the `ROOT/src` scan is retained for back-compat with previously
  scaffolded folders.
- Rename for honesty: `ScaffoldChoice.SolutionAndProject` becomes
  `ScaffoldChoice.SolutionOnly`, and `CreateSolutionAndProject` becomes
  `CreateSolutionFile`. The prompt choice text becomes
  "Create a solution file (.slnx)". The enum is consumed only inside this
  repository.
- Rationale for dropping `.csproj`/`Program.cs`: project content should be authored
  by Codex itself in the ensuing conversation; the scaffolder only guarantees
  Visual Studio has a solution to open. The file-based-app choice still covers
  "give me runnable code now". This decision is recorded in `doc/adr.md`.
- Make `CreateSolutionFile` `internal static` for direct testing (the extension
  assembly already has `InternalsVisibleTo` for the UI test project).

## Contract / protocol impact

None. Extension-local behavior only; no worker/contracts changes;
`ContractVersions.Current` stays at 12. No fake app-server changes (scaffolding
runs before the app-server connection).

## Files to modify or create

- `src/Codex.VisualStudio.Extension/ProjectScaffolder.cs`: enum member and method
  rename; update the `switch` in `EnsureScaffoldAsync` and the prompt choice text;
  `CreateSolutionFile` writes only `ROOT/<Name>.slnx`; remove
  `Directory.CreateDirectory(projectDirectory)` and the `.csproj`/`Program.cs`
  writes; update class/member XML doc comments describing the layout.
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: keep the existing
  `GetProjectName` test; add tests that `CreateSolutionFile` writes exactly one
  file (`<Name>.slnx` at root, correct content, UTF-8 BOM + CRLF, no `src/`, no
  `.csproj`, no `Program.cs`), does not overwrite an existing file, and that
  `HasExistingSolutionOrProject` returns true afterwards (no re-prompt loop).

## Documentation

`doc/design.md` (scaffold-choice behavior), `doc/implementation.md`
(`ProjectScaffolder` section: new layout, empty-slnx content, rename),
`doc/task.md`, and `doc/adr.md` (**required** — this is a spec/behavior change).

## Verification

1. `dotnet build` and `dotnet test tests/Codex.VisualStudio.Ui.Tests`.
2. Manual (VS experimental instance): open an empty folder, open the Codex tool
   window, choose "Create a solution file (.slnx)"; only `<Name>.slnx` exists at
   the folder root; open it in VS and the empty solution loads without errors;
   reopen the tool window and no re-prompt appears.
3. Regression: the file-based-app choice still writes only `Program.cs`; a folder
   that already has a `.sln`/`.slnx`/`.csproj` shows no prompt.
