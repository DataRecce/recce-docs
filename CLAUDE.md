# Recce Documentation Site

Documentation for Recce, a Data Review Agent that automates data validation for dbt pull requests. Built with MkDocs Material theme.

## Tech Stack

- MkDocs + Material theme (Python)
- Node.js (Sass/Bootstrap)
- GitHub Actions (CI/CD)

## Commands

```shell
pip install -r requirements.txt  # Install Python deps (hash-locked; edit requirements.in, regenerate with uv: see readme)
npm install                       # Install Node deps
mkdocs serve                      # Local dev server (localhost:8000)
mkdocs build --strict             # Build static site to /site (same check as CI)
```

## Key Patterns

1. **Cloud-first**: Present Recce Cloud as primary, OSS as alternative
2. **Data-team language**: Use "validation" not "testing", "release" not "deploy", "development stage" not "environment"
3. **8-section structure**: What's Recce → Getting Started → Visualized Change → Downstream Impacts → Data Diffing → Collaboration → CI/CD → Technical Concepts

## File Structure

| Path | Purpose |
|------|---------|
| `docs/` | Markdown source files |
| `mkdocs.yml` | Site config and nav structure |
| `claude/` | Docs-specific writing principles, terminology, and site map |
| `.claude/skills/` | Local Claude Code skills (docs guide) |
| `docs/assets/images/` | Screenshots and diagrams |
| `site/` | Built output (git-ignored) |

## Knowledge Base

→ `claude/KNOWLEDGE_BASE.md`

## Plugin Dependency

Voice, formatting, QA, and AISEO reviews are provided by the `recce-team` plugin. Add the recce-team marketplace, then install the plugin:

```
claude plugin marketplace add DataRecce/recce-team
claude plugin install recce-team@recce-marketplace
```
