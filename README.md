# claude-prompts

A collection of reusable Claude prompts for software engineering workflows: project discovery, codebase audits, code reviews, daily delivery reviews, epic implementation, and frontend design.

Each prompt is a standalone Markdown file. Copy it into a Claude session (or a Claude Code project), fill in any placeholders, and run it against your repository.

## Prompts

### Discovery and audits

| File | Purpose | Output |
|---|---|---|
| [project-discovery.md](project-discovery.md) | Greenfield discovery run by a multi-discipline AI team (Business Analyst, Solutions Architect, DB Architect, Frontend/Backend Engineers, DevOps, QA, Security). Three phases: discovery questions, synthesis, then a full business analysis document. | Business analysis document |
| [project-audit.md](project-audit.md) | Deep codebase audit as a Senior Software Architect: overview, tech stack, architecture, business logic, code quality, data flow, performance, security, technical debt, and recommendations. | `docs/project-audit.md` |
| [audit-Identify-shims.md](audit-Identify-shims.md) | Project-wide audit of compatibility shims, polyfills, legacy fallbacks, and workarounds. Records each finding's location, purpose, compatibility target, status, recommendation, and risk, grouped by priority. Reporting only: no code changes. | Audit report |

### Code reviews

| File | Purpose | Output |
|---|---|---|
| [dotnet-review.md](dotnet-review.md) | Structured review as a Senior / Lead C# .NET Engineer: architecture, code quality, performance, security, ASP.NET Core practices, error handling, logging, and testability. Ends with prioritised fixes and before/after refactor examples. | Review in chat |

### Daily delivery reviews

| File | Purpose | Output |
|---|---|---|
| [project-review.md](project-review.md) | Daily review as a Senior Technical Project Reviewer and Delivery Manager. Validates recent work, closes verified tickets, fixes tracker hygiene, updates the roadmap, and builds a prioritised 10-ticket work queue. Supports a list of excluded tickets. | Review file in `daily-reviews/`, built from `project-review-template.md` |
| [project-review-template.md](project-review-template.md) | Template used by `project-review.md`. Defines the daily entry rules (one timestamped entry per day, append-only, update notes for same-day reruns) and the required section structure. | — |
| [technical-review.md](technical-review.md) | Variant of the daily review that starts by reading (or creating) `docs/project-audit.md`. Use it on projects that maintain an audit document. Appends one dated entry per day using the structure in `project-review-template.md`. | `daily-reviews/technical-review.md` |

### Epic implementation

| File | Purpose | Output |
|---|---|---|
| [seo-epic.md](seo-epic.md) | Full SEO epic delivery as a Senior Full-Stack Developer, Technical SEO Consultant, and Software Architect: audit, branch strategy, implementation across technical, performance, content, social, and international SEO, documentation, and PR creation. The reference style for the epic prompts. | `docs/seo-audit.md`, updated `docs/project-audit.md`, PR |
| [template.md](template.md) | Generic epic implementation prompt derived from `seo-epic.md`. Replace the `{{PLACEHOLDER}}` tokens to scaffold a new epic prompt for any domain. | Domain audit doc, updated `docs/project-audit.md`, PR |
| [fullstack.md](fullstack.md) | Epic implementation prompt built on `template.md`, with a Senior Full Stack Engineer persona for a .NET 8 / ASP.NET Core / EF Core and Vue 3 / TypeScript / Quasar / Tailwind stack. Still contains template placeholders to fill in. | Domain audit doc, updated `docs/project-audit.md`, PR |

### Design

| File | Purpose | Output |
|---|---|---|
| [no-ai-slop-design.md](no-ai-slop-design.md) | Design directive for building or improving a website without generic AI-generated SaaS patterns (gradient text, glowing hero blobs, repeated icon cards, glassmorphism, filler copy). Covers what to avoid, how not to overcorrect, design principles, implementation rules, and a final design audit checklist. | Design changes to the site |

## Project documents the prompts use

Several prompts read or write shared documents in the target repository:

| Document | Read by | Written by |
|---|---|---|
| `docs/project-audit.md` | `technical-review.md`, `seo-epic.md`, `template.md`, `fullstack.md` | `project-audit.md` (created), epic prompts (dated sections appended) |
| `docs/project-overview.md` | `template.md`, `fullstack.md` | — |
| `docs/{{DOMAIN_AUDIT_DOC}}.md` | — | Epic prompts |
| `project-review-template.md` | `project-review.md`, `technical-review.md` | — |
| `daily-reviews/` | `project-review.md`, `technical-review.md` (previous reviews) | `project-review.md`, `technical-review.md` |

A typical flow is to run `project-audit.md` once to create `docs/project-audit.md`, then use the review and epic prompts, which build on it and keep it up to date.

## Template placeholders

Used by `template.md` and `fullstack.md`:

| Placeholder | Description |
|---|---|
| `{{EPIC_NAME}}` | Name of the epic (e.g. `SEO Epic`, `Auth Overhaul`) |
| `{{DOMAIN}}` | The work domain (e.g. `SEO`, `Auth`, `Payments`) |
| `{{ISSUE_LABEL}}` | GitHub issue label to target (e.g. `seo`, `auth`) |
| `{{EPIC_ISSUE_URL}}` | URL of the GitHub issue that tracks the epic |
| `{{DOMAIN_AUDIT_DOC}}` | Audit doc filename without extension (e.g. `seo-audit`) |
| `{{BRANCH_NAME}}` | Feature branch name (e.g. `seo-epic`) |
| `{{TARGET_BRANCH}}` | PR target branch (e.g. `dev`, `main`) |
| `{{AUDIT_AREA_1}}` … `{{AUDIT_AREA_5}}` | Areas of the repository to audit |
| `{{REVIEW_CATEGORY_1}}` … `{{REVIEW_CATEGORY_3}}` / `{{REVIEW_ITEM}}` | Domain-specific review categories and their items |
| `{{VERIFY_CHECK_1/2}}` / `{{DOMAIN_CHECK_1/2}}` | Build, test, and domain validation checklist items |
| `{{PR_TITLE_SUMMARY}}` | Short summary for the PR title |

`project-review.md` and `technical-review.md` also have an exclusions section: replace `[INSERT EXCLUDED TICKET IDS HERE]` with the tickets the review must ignore.

## Conventions

New prompts should follow this house style, based on `seo-epic.md`:

- Single H1 title at the top
- Plain `You are a …` role declaration (no bold, no "acting as")
- `##` / `###` / `####` heading hierarchy, with no emoji or numbered prefixes
- `---` horizontal rules between top-level sections
- File paths and labels in ` ```text ``` ` blocks
- `{{UPPER_SNAKE_CASE}}` tokens for anything the user must fill in
