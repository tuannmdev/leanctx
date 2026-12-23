# leanctx Constitution

## Core Principles

### I. Token Savings Is the Primary Metric

leanctx exists to reduce the tokens a coding agent spends. Every other property serves that goal.

- Every feature spec MUST state which token cost it targets (large reads, broad search,
  re-reads, command output, tool schemas, or extra turns) and how the saving is measured.
- Every guard decision and tool response MUST be recorded in the local ledger with enough
  data to estimate tokens saved or spent (rule, path, sizes, outcome).
- A feature that cannot show a net saving on real repositories MUST be revised or removed.
  Extra turns caused by a feature count against it: one avoided read that triggers two
  follow-up calls is a loss.

Rationale: tokens are spent both on content and on turns, since every turn resends the
context. Optimizing one while inflating the other is not a saving.

### II. Every Block Carries a Payload

When the guard denies a tool call, the denial MUST give the agent what it needs to continue
in the same turn.

- A blocked read MUST include an outline of the file (symbols with line ranges) so the
  agent can issue a ranged read immediately.
- A blocked search MUST include results or a precise, ready-to-use alternative call.
- A denial that only says "use tool X" without data is forbidden.
- Denial messages MUST be bounded in size; the payload budget is part of the rule's spec.

Rationale: a bare refusal costs a full extra turn, which can exceed the tokens it saved.

### III. Hard Guard, Safe Exits (NON-NEGOTIABLE)

leanctx blocks wasteful tool use by default, but it MUST never trap or break the agent.

- The guard MUST fail open: if leanctx errors, times out, or cannot parse a file, the
  original tool call is allowed and the failure is logged.
- A single environment variable MUST disable all blocking for a session.
- Files outside the supported code languages MUST pass through unless a rule explicitly
  targets them.
- The guard MUST NOT break Claude Code's read-before-edit requirement. Ranged reads
  (with offset/limit) of code files are always allowed.
- After context compaction, any "already read" state MUST be reset, because the agent no
  longer holds that content.
- Every blocking rule MUST have tests for both the block path and the pass-through path.

Rationale: a guard that breaks edits or loops the agent costs more than no guard at all.

### IV. Local, Fast, Single Binary

- leanctx ships as one self-contained Rust binary per platform (Windows, Linux, macOS),
  with no runtime dependencies beyond the OS.
- Source code, file contents and the ledger MUST stay on the user's machine. leanctx makes
  no network calls in normal operation.
- The ledger MUST NOT store source code content; it stores paths, sizes, hashes, rule
  identifiers and outcomes.
- Hook invocations MUST complete within 50 ms at p95 on the team's real repositories
  (target 20 ms). Expensive work (parsing, indexing) MUST be cached or done outside the
  hook path.

Rationale: hooks run on every tool call, so latency is multiplied by every action the agent
takes; privacy is a prerequisite for use on client code.

### V. Honest Measurement

- Savings claims MUST come from measurements on real repositories, comparing the same
  tasks with the guard on and off (A/B), against a recorded baseline.
- Reports MUST include the costs leanctx adds: tool schema tokens, denial payloads, extra
  turns, and bypass attempts.
- Benchmarks MUST state the model, repository, task set and leanctx version used, and the
  method MUST be reproducible by another team member.
- Numbers from other projects' self-reported benchmarks are not evidence for leanctx.

Rationale: comparable tools each report winning on their own benchmarks; only our own
reproducible measurements can guide decisions.

### VI. Minimal Surface

- The combined MCP tool schema MUST stay under 1,500 tokens.
- A new tool or parameter MUST justify its schema cost with a measured saving.
- Tool responses MUST be compact by default: no redundant metadata, optional budget
  parameters, and pagination instead of unbounded output.
- Prefer extending the guard or an existing tool over adding a new tool.

Rationale: tool schemas are paid on every turn, whether or not the tools are used.

## Scope and Technical Constraints

- **Language:** Rust for all shipped code. Parsing uses tree-sitter; persistent storage,
  when needed, uses SQLite (with FTS5) embedded in the binary.
- **Clients:** v0.1 supports Claude Code only. Support for other clients (e.g. Codex) MUST
  arrive as a separate feature with its own spec, and MUST NOT weaken guarantees for
  existing clients.
- **Target languages:** TypeScript/JavaScript and Go. Adding a language requires a spec
  covering its outline extraction and tests.
- **Repository language:** all repository content (code, comments, commit messages, pull
  requests, specs, plans, docs) is written in English.
- **License:** MIT. Code adapted from other projects MUST be license-compatible and
  attributed.

## Development Workflow

- Work follows Spec Kit: `/speckit-specify` → `/speckit-clarify` (when ambiguities exist)
  → `/speckit-plan` → `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement`.
- Specs describe what and why, without implementation details. Technical choices,
  including verification of client behavior (e.g. hook semantics), belong in the plan and
  its `research.md`.
- Each feature is developed on its own branch and merged into `main` through a pull request
  that references its spec.
- Each pull request MUST pass `cargo fmt --check`, `cargo clippy -- -D warnings` and
  `cargo test` once a Rust crate exists.
- Guard rules MUST be tested with recorded hook payloads (tool-call JSON) covering block,
  pass-through and fail-open cases.
- A feature is done only when it has been used on at least one real team repository and its
  ledger data has been reviewed.

## Governance

- This constitution supersedes other project practices. `docs/brainstorm.md` is
  background only and has no authority.
- Amendments are made through a pull request that updates this file, states the reason,
  and bumps the version:
  - MAJOR: a principle is removed or redefined in an incompatible way.
  - MINOR: a principle or section is added or materially expanded.
  - PATCH: clarifications and wording fixes.
- Every spec, plan and pull request review MUST check compliance with these principles.
  Any deviation MUST be recorded in the plan's complexity tracking with its justification.
- `/speckit-analyze` MUST be run before `/speckit-implement`; constitution conflicts it
  reports MUST be resolved first.
- `CLAUDE.md` holds runtime guidance for agents and MUST stay consistent with this
  constitution.

**Version**: 1.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23
