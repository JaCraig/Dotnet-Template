# copilot-instructions.md — Dotnet-Template

Purpose: Help GitHub Copilot (and other AI coding agents) be immediately productive in this repository.

Quick commands

- Install developer tools (from the repo root):
    - `dotnet tool install Husky`
    - `dotnet tool install Versionize`
    - `dotnet tool update -g docfx`
    - These are also available in `setup.bat`.
- Restore and build (run in the project folder you are changing):
    - `dotnet restore`
    - `dotnet build`
- Docs (inside `docfx_project`):
    - `cd docfx_project`
    - `docfx build`

Where to look first

- `README.md` — high-level repo purpose.
- `docfx_project/docfx.json` — documentation build config and templates.
- `docfx_project/templates/mytemplate` — site templates and CSS.
- `setup.bat` — convenient setup/install steps.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` — contribution guidance.
- `AGENTS.md` — concise agent guidance (see root [AGENTS.md](../AGENTS.md)).

Agent conventions and constraints

- Link, don't embed: prefer adding links to existing docs rather than copying content.
- Minimal edits: keep changes focused to the user's requested task; avoid broad refactors unless requested.
- DocFX: metadata expects `TargetFramework` `net10.0` in `docfx_project/docfx.json`.
- PowerShell quirk on Windows: avoid very long `Set-Location` chains; prefer short `cd` commands to prevent truncation.
- Safety: do not run heavy or destructive commands (database migrations, publishing) without explicit confirmation.

When making documentation changes

- Update only source markdown or docfx templates under `docfx_project`.
- Build locally with `docfx build` before proposing large doc PRs.
- Prefer linking to API yml files in `docfx_project/api` rather than embedding API dumps.

If uncertain

- Ask for clarification when the requested change could affect project templates, NuGet package versions, or CI.

# Commit Messages

Use semantic commit message format. Include scope in the title. The subject should be in present tense describing the overall changes as a completed action. The next paragraph should be an overall description of the changes. Subsequent lines should be a bulleted list of the changes.

Example:

```
feat(services): add new user registration endpoint

Added a new API endpoint for user registration that accepts email and password, creates a new user in the database, and returns a JWT token.

- Created `RegisterUserCommand` and corresponding handler in `GreenField.Services`
- Added `POST /api/register` endpoint in `API/Controllers/AuthController.cs`
- Updated database schema with new `Users` table via Inflatable mapping
```
