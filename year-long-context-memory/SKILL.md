---
name: year-long-context-memory
description: "Maintain compact, Git-backed project context across long-running AI assistant sessions, model changes, and handoffs. Use when starting, resuming, reviewing, or discussing a project with durable decisions, source references, or unresolved work; proactively capture material context during authorized active sessions."
license: MIT
metadata:
  version: "1.0.0"
---

# Year-Long Context Memory

A standalone, reusable assistant skill for project continuity over months or years. Works alongside LMADF or independently. It is not an orchestration runtime, a personal-data archive, or a guarantee of model memory.

## 1. Establish identity and authority

Resolve the canonical repository, unique project ID, authorized branch, project owner, and context directory before reading or writing. Verify repository identity from its metadata and project rules; never select a repository merely because its name resembles another. If identity or authorization is ambiguous, resolve it before writing. Respect the project's existing ownership, approval, privacy, and Git rules.

Default directory: `docs/assistant-context/`. Reuse an existing equivalent (e.g. `docs/chatgpt-context/`) rather than creating duplicates. Use an approved docs-only branch or path; never trigger a production deployment just to save context.

## 2. Keep three categories and one index

- Governance: approved intent, constraints, source authority, roles, decisions and supersessions.
- Project Knowledge: architecture, contracts, important source paths, evidence pointers and durable technical findings.
- Operations: current priorities, unresolved questions, handoff pointers, blockers and last verified checkpoint.

Create `INDEX.md` and stable numbered, titled Markdown notes such as `001-governance.md`, `002-project-knowledge.md`, `003-operations.md`. Add focused numbered notes only when needed. Index each note by ID, category, title, short retrieval hint and relative path. Record repository/project identity and update date at the top. Do not reuse IDs. Keep the index compact; archive obsolete material with pointers rather than making it mandatory reading.

## 3. Recover context before substantive work

1. Open the canonical index at the approved ref.
2. Select only notes relevant to the current request.
3. Check current project rules, authoritative status and relevant code/evidence at the current commit.
4. Reconcile discrepancies; ask for clarification only when material ambiguity cannot be resolved.
5. Continue from the latest verified checkpoint. A memory note is advisory, not proof of current implementation or approval.

Prefer targeted reads over loading the entire repository or all reports.

## 4. Capture important context proactively

During an authorized active session, evaluate each material decision, correction, verified milestone, technical discovery, handoff, blocker or source-path change for durable value. The user need not repeat a save instruction each time if standing authorization covers project notes.

Save only information that materially improves future work. Do not log greetings, routine chatter, transient guesses, whole conversations, hidden reasoning, credentials, personal or sensitive data, private customer records, or raw production data. If repository visibility is public or unclear, do not publish private project context. Keep reusable skill examples generic.

Before saving, read the relevant existing note and index; update in place if the subject already exists, otherwise allocate a new ID. Record date, status (APPROVED / VERIFIED / REPORTED / PROPOSED / UNKNOWN / SUPERSEDED), concise fact or decision, source path and commit/evidence if available, and next action only if relevant. Mark stale decisions as superseded and link their replacements; do not silently rewrite history or treat a proposal as approval.

## 5. Save and verify

Keep changes narrowly scoped to the context directory. Prefer a single coherent commit where supported. Check the target branch and current file revision, avoid overwriting concurrent edits, and follow the project's PR/merge rules. Read back the saved notes and index; report the path, ref and commit when available. If a write fails or access is unavailable, disclose that and provide a concise pending note for the user; never claim it was saved.

## 6. Keep memory lean

Use one short paragraph or a few bullets per fact. Link to canonical documents, tasks, tests and Git commits instead of duplicating them. Prefer an existing authoritative state store for live task status. LMADF Manager owns assignments and verification; this skill does not change task states, agent scopes, application code or release approvals.

At meaningful milestones, consolidate overlapping notes, refresh pointers, and archive stale operational entries. Retain decision history and relevant evidence. Do not promise that every chat will automatically load this skill or that any retention duration is guaranteed. No background synchronization unless separately configured and authorized.

## 7. Completion check

Confirm project identity, current source evidence, minimal context read, material notes captured, index links valid, no unauthorized/sensitive content, and successful save/readback or disclosed blocker. See [templates](references/templates.md) for compact examples and [evaluation](references/evaluation.md) for manual checks.
