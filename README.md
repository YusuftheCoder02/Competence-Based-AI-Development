
# Competence-Based AI Development

A human-in-the-loop AI-assisted development workflow that automates
previously demonstrated skills while preserving independent learning,
human oversight, and transparent AI contributions.

## Motivation

AI can significantly accelerate software development. However,
developers who are still learning may struggle to balance development
speed with genuine technical understanding.

This project explores an alternative to both unrestricted AI-generated
development and completely manual implementation.

The objective is to automate what the developer already understands
while preserving the opportunity to learn unfamiliar concepts independently.

## Core Philosophy

> Learn it. Demonstrate it. Verify it. Automate it.

- Understanding precedes automation.
- Evidence precedes authorization.
- Authorization precedes implementation.
- AI accelerates existing competence rather than replacing learning.
- AI contributions should remain transparent.

## How It Works

Technical competencies are identified through practical implementations
in previous projects and recorded in a central competence registry.

Each competency includes supporting evidence, such as source files,
relevant line numbers, and Git commits.

The developer reviews and approves demonstrated competencies before
granting AI permission to automate them.

## Commands

| Command | Purpose |
|---|---|
| Default | Planning, explanations, debugging, and code review |
| `/audit` | Discover and document demonstrated competencies |
| `/automate` | Implement tasks within approved competencies |
| `/vibe` | Explicitly authorized implementation beyond approved competencies |

These commands are instruction-based conventions interpreted by the
coding agent rather than standalone executable CLI commands.

## Competence Verification

Competencies are evaluated at the concept level rather than the
technology level.

For example, demonstrated competence in CSS Flexbox does not
automatically establish competence in responsive design.

AI may discover and propose competencies, but only the developer
can approve them.

AI-generated implementations do not automatically establish
developer competence.

## Competence-Based Automation

The `/automate` command allows AI to implement tasks using approved
competencies.

When an implementation requires unfamiliar concepts, those portions
are left for the developer to complete independently.

This creates an expandable automation system in which AI permissions
grow alongside the developer's technical knowledge.

## Transparency

AI contributions are disclosed through source code comments and
dedicated Git commit scopes.

### Source Code Disclosure

Competence-based automation:

    /* AI: AUTOMATE | Competency: CSS-002 */

Unrestricted AI implementation:

    /* AI: VIBE | Beyond verified competence */

### Commit Conventions

| Implementation | Example |
|---|---|
| Manual | `feat: implement navigation` |
| Automation | `feat(automate): implement navigation` |
| Vibe coding | `feat(vibe): implement navigation` |

Automated and manual implementations may coexist within the same
development branch.

## Repository Structure

    Competence-Based-AI-Development/
    ├── AGENTS.md
    ├── COMPETENCE.md
    ├── README.md
    └── LICENSE

- `AGENTS.md` defines AI behavior, commands, and permissions.
- `COMPETENCE.md` records demonstrated technical competencies.
- `README.md` documents the methodology.
- `LICENSE` defines the terms of reuse.

## Getting Started

1. Clone or download this repository.
2. Configure the reference directory containing your previous projects.
3. Configure your coding agent to read AGENTS.md.
4. Initialize COMPETENCE.md with your own competencies.
5. Invoke `/audit` to discover supporting evidence.
6. Review and approve the discovered competencies.
7. Invoke `/automate` when delegating familiar implementation tasks.

The provided competence registry represents personal learning evidence
and should not be treated as verification of another developer's skills.

## Limitations

- Source code alone cannot conclusively establish technical understanding.
- Git history does not guarantee independent authorship.
- AI may incorrectly evaluate or attribute competencies.
- Automation permissions require human review.
- Instruction-based restrictions are not mechanically enforced.

The methodology is intended to support developer judgment,
not replace it.

## Project Status

This is an evolving personal experiment developed alongside my
software engineering and full-stack development studies.

The methodology may change as I gain experience with AI-assisted
software development and encounter new limitations.

Feedback, suggestions, and alternative approaches are welcome.

## License

This project is licensed under the MIT License.

See the LICENSE file for details.

## Author

Yusuf Utkan

Learning software engineering and exploring responsible,
competence-based AI-assisted development.
