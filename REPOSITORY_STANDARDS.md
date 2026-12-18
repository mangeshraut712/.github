# Repository documentation standard

Apply this checklist when creating or maintaining a self-owned project. Existing project requirements take precedence; this checklist grants no publication or scheduling permission.

## Required starting files

- `README.md`: purpose, status, honest demo limitations, prerequisites, installation, usage and verification entry points.
- `REPOSITORY_GUIDE.md`: the common documentation map and maintenance rules, adapted to the actual project.
- `CONTRIBUTING.md`: how to reproduce a problem, make a focused change and report verification.
- `AGENTS.md`: project-specific coding-agent instructions, tools and boundaries; reference the guide rather than duplicating it.

Use this repository’s [guide](REPOSITORY_GUIDE.md) as a structural example, not a source of another project’s facts. Preserve existing files and add missing sections narrowly.

## Add only when applicable

- A documentation index for an existing collection of long-form docs.
- Architecture, API, deployment or troubleshooting notes when there is enough behavior to document.
- A changelog for actual releases, with real versions and dates.
- An owner-selected license, security reporting process or code of conduct. Do not invent legal terms, support promises or enforcement contacts.
- `SKILL.md` in each installable skill’s directory, with valid frontmatter, preserved invocation and supporting references.
- Agent or service documentation covering actual configuration, permissions, entry points, failure handling and tests.

## Before publishing

Check local links and images, verify setup commands against manifests, and run relevant documentation checks. Review the diff for private data and unrelated edits. Preserve existing URLs, assets and historical evidence. Record any untested external dependencies. Do not create duplicate repositories, empty placeholder documents, automations or scheduled checks to satisfy this checklist.
