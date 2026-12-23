# leanctx

Keep a coding agent's context lean. An MCP server plus hooks for **Claude Code** that make the agent read only the code it needs instead of whole files, skip re-reading what it has already read, and keep long logs out of its context.

> **Status:** specification phase; no working code yet.

## Development process

This project uses [Spec Kit](https://github.com/github/spec-kit) (spec-driven development):

| Step | Skill | Output |
|---|---|---|
| 1 | `/speckit-constitution` | Project principles: `.specify/memory/constitution.md` |
| 2 | `/speckit-specify` | Per-feature spec (what and why): `specs/NNN-…/spec.md` |
| 3 | `/speckit-clarify` | Resolve ambiguities in the spec |
| 4 | `/speckit-plan` | Technical plan + `research.md` |
| 5 | `/speckit-tasks` | Task list |
| 6 | `/speckit-analyze` | Check spec / plan / tasks against the constitution |
| 7 | `/speckit-implement` | Implementation |

Each feature lives on its own branch and is reviewed through a pull request.

## Documents

- [Project Constitution](.specify/memory/constitution.md): Core principles, architectural guidelines, and development standards governing the project.
- [GitHub Spec Kit](https://github.com/github/spec-kit): Framework used to implement the Spec-Driven Development (SDD) workflow.

## Installing Spec Kit (Windows)

```powershell
winget install astral-sh.uv
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

The repo was initialized with `--integration claude --script py`, so the scripts run on Windows, Linux and macOS (Python required).

## License

MIT
