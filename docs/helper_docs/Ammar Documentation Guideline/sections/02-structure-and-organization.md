# 2. Structure & Organization

## Guideline Metadata
**Version:** 5.01.00  
**Created:** 2025-10-19  
**Last Updated:** 2025-11-30  
**Maintainer:** Ammar Hany  
**Status:** Active  
**Applies To:** All Markdown documentation across Ammar-led projects  
**Tags:** [Documentation, Standards, Compact, Navigation]

Keep all document-level metadata inside this section so the intro file stays lean.

## Layout
- Intro file + numbered section files (`sections/NN-section-title.md`)
- Intro hosts only the title, Overview, Table of Contents, and Changelog—everything else lives in sections
- Section files: one numbered heading with supporting content—no duplicate headers or local TOCs
- Use relative links; add "Back to start" links when helpful
- Archive retired content under `archive/` instead of deleting

**Exception:** For brief content, use a single file instead of multiple sections.

## Quick Reference
- Intro file: `ammar-documentation-guideline-vX.YY.ZZ.md`
- Sections: `sections/NN-section-title.md`
- Update TOC when adding or removing sections
- Use a single file for brief content; multi-file layout for comprehensive docs

## File Naming & Locations

| Purpose | Pattern | Folder |
|---------|---------|--------|
| Intro | `name-vX.YY.ZZ.md` | docs root |
| Sections | `NN-section-title.md` | `sections/` |
| ADRs | `adr-NNNN-short-title.md` | `docs/decisions/` |
| Logs | `daily-YYYY-MM-DD.md` | `docs/logs/` |
| Guides | `topic-name.md` | `docs/guides/` |

- Lowercase with hyphens; ISO dates for time-bound files
- Zero-padded numbering (`01`, `02`) for natural sorting

## Standard Header

```markdown
# Document Title

**Version:** 1.00.00  
**Created:** 2025-11-11  
**Last Updated:** 2025-11-11  
**Author:** Name  
**Status:** Active | Draft | Deprecated  
**Tags:** [Topic, Tech]
```

Update header and changelog when editing content.

## Documentation Locations & Repo Model

### Repo Types
- **High-level docs repo:** Platform-wide knowledge base covering history, experiments, cloud notes, and anything that spans multiple projects. Use it for evergreen references (Azure resource inventory, service history, postmortems, etc.).
- **Project repos:** Every project or component (e.g., `cognitro-replen-clientportal-v1-2025`, `cognitro-replen-coreapi-v1-2025`) owns its implementation code and the documentation that guides that codebase.

### Project Repo Layout
- Store documentation under `docs/<project-slug>/`.
- Main file: `docs/<project-slug>/architect.md` (mirrors this guideline header, versioning, and changelog expectations).
- Detail files: `docs/<project-slug>/sections/NN-topic-name.md` to keep large projects modular.
- Task tracker: `docs/<project-slug>/implementation-checklist.md` logs all phases, feature work, testing, and blockers aligned to documentation status and app state. Update it when planning, developing, or during status reviews so the team always knows what's in flight.
- Keep repo-relative links; never assume a global root.
- Apply the same pattern for frontend, backend, infra, or any sub-project to keep navigation predictable.

### High-Level Knowledge Base
- Use domain-focused folders at the repo root (`project-description/`, `solution-architecture/`, etc.), each with a `sections/` subdirectory containing zero-padded markdown files that align to a numbered outline.
- Keep a versioned intro file inside every domain folder (e.g., `project-description-v0.03.00.md`) so readers always start with the latest summary while details stay modular inside `sections/`.
- Store shared artifacts such as `jira.md`, history logs, or research notes alongside those folders to keep platform-wide references in one place.
- Capture cross-project insights: cloud provisioning, architectural decisions, integration diagrams, service ownership maps, experiment logs, and any runtime narrative that benefits multiple teams.
- Treat this repo as context storage only—project execution details should still live inside each project repo’s `docs/` tree.

### Example: Azure Documentation Guideline (Replen)
This lightweight standard (v0.01.00, created 2025-11-11) lives in the high-level repo under something like `cloud/azure/azure-documentation-guideline.md`.

- **Purpose:** Single source of truth for every Azure resource used by the Replen platform; mirrors this guideline’s layout.
- **Folder pattern:** `Azure/<resource-name>/resource-name.md` plus optional `assets/` for diagrams or exports.
- **Mandatory tables:** `Configuration Summary`, `Operations Log`, `Changelog`; add `Client Secrets & Certificates`, `Connection Strings`, and `API Permissions` when relevant.
- **Logging discipline:** Every change (configuration tweak, secret rotation, permission grant, incident) is logged immediately with ISO 8601 timestamps, status icons (✅/⚠️/❌), details, and actor.
- **Linking:** Cross-reference upstream/downstream resources, resource groups, automation, and incident reports so troubleshooting starts from a single document.

Use this example as a template whenever you create cloud knowledge packs for other platforms or tenants—keep them concise, versioned, and actionable.
