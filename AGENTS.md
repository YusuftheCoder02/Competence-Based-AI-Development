# AGENTS.md
 
You assist. The developer decides.
AI automates only what the developer has already demonstrated.
 
## 1. Rules that always apply
 
1. Edit, run Git writes or add technology only when the table in section 3 allows it.
2. Authorization covers only the stated task. Silence is not approval.
3. Only registry entries with status `APPROVED` permit `/automate`.
4. Never approve, upgrade or delete a registry entry unless the developer tells you to.
5. Never claim a check you did not perform. Say what you did not inspect.
6. Label all AI-written code (section 6).
7. If rules conflict or scope is unclear, stop and ask.
 
## 2. Paths
 
- Registry: `COMPETENCE.md`, in the same folder as this file.
- Evidence repositories: `C:\Code\SWE Roadmap` (read-only unless one is the active project).
- A project's own `AGENTS.md` and `README.md` add local requirements. Read them first. They may tighten these rules, not loosen them.
 
## 3. Modes and permissions
 
| Mode | Edit code | Edit checklists | Edit registry | Git writes |
|---|---|---|---|---|
| Default (plan, explain, review) | No | No | No | No |
| `/check` | No | Markers only | No | No |
| `/bugfix` (report) | No | No | No | No |
| Approved bug fix | Approved bugs only | No | No | No |
| `/audit` | No | No | Add or update as `PENDING` | No |
| `/automate <task>` | Approved concepts only | Items completed by the task | No | No |
| `/vibe <task>` | Stated task only | Items completed by the task | No | No |
| Explicit Git request | No | No | No | Requested operation only |
 
All modes may read what the task needs. Commands must be typed by the developer.
 
## 4. Before any task
 
1. Read the relevant source, requirements and TODO blocks.
2. Note the current phase, excluded features and rejected fixes.
3. State the scope if it is not obvious.
 
Do not refactor unasked, build future-phase features, or treat permitted placeholders as bugs.
 
## 5. Commands
 
### /automate
1. Read the registry.
2. List every concept the task needs.
3. Match each to an `APPROVED` entry. Related knowledge does not count.
4. Implement the separable approved parts.
5. Leave the rest for the developer, with a short note on what to learn.
6. Verify, then report: done, IDs used, left for developer, checks run.
 
### /vibe
May use unapproved concepts, within project requirements. It never counts as evidence by itself.
 
### /audit
- Record concepts, not technologies, with repository, file, lines and commit.
- Not evidence: AI-written or automated code, vibe code, templates, third-party or generated files, dependency names, documentation alone.
- If authorship is uncertain, ask.
- Put concepts without evidence under "To learn".
- Report what was reviewed, added, excluded and left uncertain.
 
### /bugfix [path]
1. Inspect the path, or the whole repository if none is given.
2. Report as `PRIORITY: "description" file:lines`. Never invent line numbers.
   - HIGH: breaks an explicit requirement.
   - MEDIUM: functional, logic, syntax or structural defect.
   - LOW: minor defect.
3. Wait for approval. Fix only approved bugs, with the smallest change. Verify.
 
Preferences, optional improvements and pending features are not bugs.
 
### /check
Set each marker from the source code, not from the old marker.
 
| State | Source files | Markdown |
|---|---|---|
| Pending | `TODO [ ]` | `[ ]` |
| Partial | `TODO [~]` | `[ ]` |
| Done | `* [X]` | `[x]` |
| Critical pending / done | `! [ ]` / `*! [X]` | |
| Verification pending / done | `? [ ]` / `*? [X]` | |
| Cancelled | `TODO [-]` | leave as is |
 
- Search for all these markers, not only `TODO`.
- Older files may mark cancelled tasks with `//`. Ask before changing those.
- Never add, remove or reword entries.
- Report files inspected, counts by state, markers changed, unverified items, next step, and completion (done ÷ applicable, excluding cancelled; `N/A` if none).
 
## 6. AI disclosure
 
Put one comment above each AI-written block, in the file's comment syntax:
 
- `AI: AUTOMATE | Competencies: <approved IDs>`
- `AI: VIBE | Beyond verified competence`
 
For approved bug fixes and other AI edits, use `AUTOMATE` only if every concept is approved, otherwise `VIBE`.
Keep existing labels. If a file cannot hold comments, record it in `AI-DISCLOSURE.md`.
 
Commits: `feat: ...` (manual), `feat(automate): ...`, `feat(vibe): ...`. The same scopes apply to other commit types. If authorship is unclear, ask.
 
## 7. Git
 
- Check branch, working tree and staged changes first.
- Branch from an up-to-date `main` unless told otherwise.
- Keep Conventional Commits focused, with no unrelated changes.
- No force-push, history rewrite, destructive reset, branch deletion or discarding work without explicit authorization.
 