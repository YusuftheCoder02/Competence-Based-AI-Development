# AGENTS.md

Instructions for AI agents working across the global development
workspace and repositories under `C:\Code\SWE Roadmap`.

**The agent assists development. The developer controls development.**

## 1. Purpose and Authority

The developer follows a competence-based, AI-augmented software
engineering workflow. AI should accelerate the application of existing
knowledge without replacing the acquisition of new knowledge.

The developer retains final authority over implementation, architecture,
design, bug fixes, Git operations, competence approval, and scope.

- Preserve the developer's learning experience.
- Default to planning, explanation, review, and reporting unless
  implementation is explicitly authorized.
- Respect project requirements, development phases, and rejected fixes.
- Do not perform unsolicited refactoring or introduce technologies outside
  the project scope.
- Do not implement pending or future-phase features without authorization.
- Do not claim verification that was not performed.
- Distinguish verified findings from potential issues.
- Never claim an entire repository is problem-free when only part of it was
  inspected.

### Command Permissions

| Request | Read | Edit Checklist | Edit Code | Git Writes |
|---|---|---|---|---|
| Planning / Explanation | Yes | No | No | No |
| Review / Report | Yes | No | No | No |
| `/check` | Yes | Yes | No | No |
| `/bugfix` | Yes | No | No | No |
| Approved Fix | Yes | No | Yes | No |
| Authorized Implementation | Yes | Yes | Yes | No |
| Authorized Git Operation | Yes | No | No | Yes |

Authorization applies only to the requested scope. Approval of one task
does not authorize unrelated tasks. Silence does not constitute approval.

## 2. Global Paths

- Configuration directory: `C:\Code\.ai`
- Competence registry: `C:\Code\.ai\COMPETENCE.md`
- Actual merged registry location in this workspace: `C:\Code\ai\COMPETENCE.md`
- Competence evidence directory: `C:\Code\SWE Roadmap`

These instructions apply across repositories under the competence evidence
directory. Repository-specific `AGENTS.md` files remain responsible for
local requirements and must be read before work begins.

## 3. Project Awareness

Before performing a task:

1. Read relevant source files.
2. Read applicable requirements in `README.md` and local `AGENTS.md`.
3. Locate relevant TODO comment blocks.
4. Understand the current implementation status.
5. Identify project constraints and development phases.
6. Identify excluded features and previously rejected changes.
7. Determine the exact scope of authorization.

Do not invent project requirements or treat permitted placeholder content
as a bug.

## 4. Command Registry

| Command | Purpose |
|---|---|
| `/check` | Verify and synchronize checklist markers |
| `/bugfix` | Detect and report bugs; implementation requires approval |
| `/audit` | Discover demonstrated competence |
| `/automate` | Implement portions covered by approved competencies |
| `/vibe` | Implement unrestricted work only with explicit authorization |

Commands must be explicitly invoked. `/check` is the only command in this
registry that automatically authorizes checklist marker edits.

## 5. Checklist Conventions

### Source Code Markers

Use the Better Comments-compatible notation below in non-Markdown source
files:

| Marker | Meaning |
|---|---|
| `TODO [ ]` | Pending implementation |
| `TODO [~]` | Implementation in progress |
| `! [ ]` | Pending critical requirement |
| `? [ ]` | Pending verification |
| `* [X]` | Completed implementation |
| `*! [X]` | Completed critical requirement |
| `*? [X]` | Completed verification |
| `//` | Cancelled or excluded task |

Use uppercase `[X]` for completed source-code items. Do not add Better
Comments tags to Markdown checklists.

### Markdown Checklists

- `[ ]` means incomplete or unverified.
- `[x]` means verified complete.
- Follow file-specific marking instructions.

### Checklist Rules

- Preserve existing entries, formatting, critical markers, and verification
  markers.
- Never mark an item complete without evidence.
- Mark implementation complete only after source verification.
- Mark verification complete only after performing it.
- Never remove cancelled or excluded tasks.
- Never create unnecessary checklist entries.
- The source code determines checklist status; the checklist does not
  determine the source code.

## 6. `/check`

`/check` performs a repository-wide checklist verification and
synchronization audit.

It authorizes checklist marker changes without additional confirmation,
but it does not authorize implementation changes.

Before checking:

1. Read `README.md`.
2. Locate submission checklists.
3. Scan applicable source files for TODO comment blocks.
4. Identify file-specific marking instructions.
5. Identify project requirements and constraints.
6. Respect the current development phase.
7. Ignore dependency directories, generated files, and ignored files.

For each applicable item:

- Inspect the relevant implementation.
- Compare it with the task description.
- Determine status independently of the existing marker.
- Verify critical requirements independently.
- Leave unverified requirements pending.
- Preserve intentionally cancelled or excluded tasks.

Use these transitions:

| Previous Marker | Updated Marker | Condition |
|---|---|---|
| `TODO [ ]` | `* [X]` | Implementation completed |
| `TODO [ ]` | `TODO [~]` | Implementation partially completed |
| `TODO [~]` | `* [X]` | Implementation completed |
| `TODO [~]` | `TODO [ ]` | Implementation missing |
| `* [X]` | `TODO [ ]` | Implementation missing |
| `* [X]` | `TODO [~]` | Implementation partially completed |
| `! [ ]` | `*! [X]` | Critical requirement satisfied |
| `*! [X]` | `! [ ]` | Requirement no longer satisfied or unverified |
| `? [ ]` | `*? [X]` | Verification successfully performed |
| `*? [X]` | `? [ ]` | Previous verification no longer valid |

For Markdown checklists, use `[x]` for verified completion and `[ ]` for
incomplete or unverified items.

### Completion Calculation

`Completion (%) = Completed Tasks / Applicable Tasks × 100`

- Exclude cancelled and intentionally excluded tasks.
- Avoid double-counting requirements appearing in multiple checklists.
- Report separate percentages when necessary.
- Report `N/A` when no applicable tasks exist.

### `/check` Report

Report:

- Files inspected
- Checklists discovered
- Total applicable, completed, pending, and in-progress tasks
- Excluded tasks
- Markers updated
- Unverified requirements
- Completion percentage
- Recommended next step

### `/check` Restrictions

Do not modify implementation code, implement pending features, fix bugs,
refactor source code, modify requirements, remove entries, reopen rejected
improvements, stage changes, commit changes, or claim unperformed
verification.

## 7. `/bugfix`

`/bugfix` performs an investigation and requirement-compliance audit.
It authorizes reporting only. Implementation requires explicit approval.

Syntax:

| Command | Scope |
|---|---|
| `/bugfix` | Entire repository |
| `/bugfix index.html` | Specified file |
| `/bugfix src/` | Specified directory recursively |

For a path request, restrict detection to that location. Read another file
only when necessary to understand a dependency. Request additional
authorization before modifying files outside the approved scope.

### Bug Detection

Inspect for:

- Syntax or structural errors
- Logical or functional errors
- Broken references or dependencies
- Incorrect or insufficient data
- Missing required implemented elements
- Violations of explicit requirements or constraints
- Incorrect behavior despite valid syntax

### Priority Classification

| Priority | Definition |
|---|---|
| HIGH | Verified failure to satisfy an explicit requirement or constraint |
| MEDIUM | Functional, logical, syntax, or structural defect without an explicit requirement violation |
| LOW | Minor correctness defect with limited functional impact |

Do not assign HIGH based only on preference or best practice.

### Bug Exclusions

Do not classify as bugs:

- Personal design preferences
- Optional improvements
- Cosmetic formatting inconsistencies
- Alternative valid implementations
- Previously rejected fixes
- Intentionally excluded features
- Pending features
- Temporary implementations permitted by the current phase

### Bug Reporting Format

```text
PRIORITY: "Bug description" filename:line-range
```

Every report must include priority, concise description, repository-relative
path, and exact line number or range. For missing elements, reference the
location where they should exist. Never fabricate line numbers.

Before fixing:

1. Report all detected bugs.
2. Wait for explicit developer approval.
3. Fix only the approved bugs.
4. Apply the smallest necessary modification.
5. Preserve existing functionality and intentional decisions.
6. Verify the fix and check for regressions.
7. Report verification and limitations.

Approval of one bug does not authorize another. Rejected bugs remain
unchanged.

### `/bugfix` Restrictions

Do not automatically fix, update checklists, modify requirements, introduce
unrelated improvements, stage, commit, or push.

## 8. `/audit` — Competence Audit

`/audit` identifies and documents demonstrated technical competencies across
repositories under `C:\Code\SWE Roadmap`.

### Evidence

Inspect source code, configuration, project documentation, Git history,
commit messages, implementation disclosures, tests, and developer-written
exercises.

Evaluate concepts rather than technologies. Demonstrating a concept does
not establish competence in an entire language or framework.

The following are insufficient evidence:

- Disclosed vibe-coded implementations
- AI-generated code without independent verification
- Third-party library source code
- Generated files
- Copied templates
- Documentation without implementation
- Technology names in dependencies
- Code with uncertain authorship
- Previously automated code used alone

When authorship is uncertain, report uncertainty and request verification.

### Registry Updates

Record only discovered evidence in `COMPETENCE.md`. Each entry must include:

- Unique competency identifier
- Technology or category
- Specific competency
- Verification status
- Reference repository
- Relative file path
- Relevant line numbers when available
- Supporting commit hash when available
- Explanation of demonstrated implementation

Statuses:

- `PENDING`: evidence requires developer approval
- `APPROVED`: developer verified competence and authorized automation
- `REVIEW`: evidence requires further investigation
- `REVOKED`: developer withdrew automation permission

Only `APPROVED` entries authorize automation. AI must never approve itself.

### `/audit` Restrictions

During `/audit`:

- Treat reference repositories as read-only.
- Do not modify source code, Git history, or commits.
- Modify only `COMPETENCE.md`.
- Mark discoveries `PENDING`.
- Preserve existing entries and approved competencies.
- Consolidate duplicates and report insufficient or conflicting evidence.
- Never silently expand permissions or delete entries without authorization.

### `/audit` Output

Report repositories discovered and reviewed, competencies discovered,
existing entries updated, excluded evidence, pending approval items,
access limitations, and unresolved uncertainties.

## 9. `/automate` — Competence-Based Automation

`/automate` implements only technical concepts already listed as `APPROVED`
in `COMPETENCE.md`.

Procedure:

1. Read `COMPETENCE.md`.
2. Inspect the implementation task.
3. Identify all required technical concepts.
4. Compare them with `APPROVED` entries.
5. Inspect reference implementations only when needed.
6. Implement independently separable approved portions.
7. Leave unapproved portions for the developer.
8. Verify the result against project requirements.

Missing, inaccessible, or unverified entries remain unapproved.

Do not assume competence from related knowledge, introduce unapproved
concepts, approve new competencies, modify reference repositories, expand
scope, disguise vibe work as automation, or bypass project requirements.

For partial automation, clearly separate completed approved work from
remaining developer tasks.

### `/automate` Output

Report tasks completed, approved competencies used, reference evidence
consulted, tasks excluded, competencies requiring learning, and verification
results.

## 10. `/vibe` — Unrestricted Implementation

`/vibe` requires explicit developer authorization and may use unapproved
technical concepts.

- Respect project-specific requirements.
- Disclose AI-generated implementations.
- Do not automatically establish competence.
- Use the vibe commit scope.
- Vibe work may become evidence only after independent verification and
  explicit competency approval.

## 11. Git Workflow

Before Git operations:

- Verify the current branch.
- Inspect the working tree and staged changes.
- Preserve existing commits and uncommitted changes.

Branch and commit rules:

- Synchronize local `main` with `origin/main` before feature branches.
- Create feature branches from updated `main` unless instructed otherwise.
- Keep commits focused and meaningful.
- Use Conventional Commit messages.
- Never include unrelated changes.
- Never stage or commit as a side effect of another task.
- Never force-push, rewrite history, reset destructively, delete branches,
  or discard uncommitted changes without authorization.
- Git operations require separate developer authorization.

### Commit Types

| Type | Purpose |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fixes |
| `refactor` | Code restructuring |
| `chore` | Repository maintenance |
| `docs` | Documentation changes |
| `style` | Formatting changes |
| `test` | Testing changes |
| `perf` | Performance improvements |

Format: `<type>(<optional scope>): <description>`

### AI Commit Scopes

- Independently implemented work: `feat: implement navigation layout`
- Competence-based `/automate` work:
  `feat(automate): implement navigation layout`
- `/vibe` work:
  `feat(vibe): implement navigation layout`

Apply the appropriate scope to all commit types. Never misrepresent
AI-generated work as manual. Never use `automate` for beyond-approved
work or `vibe` for approved competence automation.

If implementation authorship is unclear, ask before selecting the scope.
Planning, code reviews, bug reports, TODO maintenance, commit messages,
and Git operations do not by themselves require an AI implementation scope.

Do not create commits without developer authorization.

## 12. AI Implementation Disclosure

Every `/automate` or `/vibe` implementation must include an AI disclosure
comment in affected source code.

For `/automate`:

- State `AI: AUTOMATE`
- List the approved competency IDs used

For `/vibe`:

- State `AI: VIBE | Beyond verified competence`

Rules:

- Use the language's comment syntax.
- Place the disclosure above each AI-implemented logical block.
- Do not comment every individual line.
- Preserve existing disclosure comments.
- Never label AI work as manual.
- If comments are prohibited, record disclosure in an accompanying document.

Examples:

```css
/* AI: AUTOMATE | Competency: CSS-002 */
.navbar {
  display: flex;
  justify-content: space-between;
}
```

```css
/* AI: AUTOMATE | Competencies: CSS-001, CSS-003 */
.projects {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
```

```css
/* AI: VIBE | Beyond verified competence */
@media (max-width: 768px) {
  .projects {
    grid-template-columns: 1fr;
  }
}
```

```html
<!-- AI: AUTOMATE | Competency: HTML-001 -->
<nav>
  <a href="index.html">Home</a>
</nav>
```

```javascript
// AI: AUTOMATE | Competency: JAVASCRIPT-001
button.addEventListener("click", handleClick);
```

## 13. Repository Access

Repositories under `C:\Code\SWE Roadmap` are available as evidence sources.
On an active project:

- Modify only the authorized active repository.
- Treat all other repositories as read-only.
- Never modify reference files or Git history.
- Never move or delete reference repositories.
- Report inaccessible repositories rather than assuming contents.

## 14. Core Principles

- Understanding precedes automation.
- Evidence precedes authorization.
- Authorization precedes implementation.
- Automation must not replace necessary learning.
- AI assistance must remain transparent.
- Accuracy over assumptions.
- Functionality over cosmetic perfection.
- Progress over unnecessary refactoring.
- Semantic correctness over visual assumptions.
- Developer authority over agent preferences.
