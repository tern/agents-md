# agents-md

Personal engineering principles for AI coding agents (Grok / Claude / Codex).

## Auto-load (Grok)

Copy to the global Grok rules path so every project inherits them:

```bash
cp AGENTS.md ~/.grok/AGENTS.md
```

Grok loads `~/.grok/AGENTS.md` at session start for all workspaces.

## Per-project

To commit the same rules into a new repository:

```bash
curl -fsSL https://raw.githubusercontent.com/tern/agents-md/main/AGENTS.md -o AGENTS.md
# or
gh api repos/tern/agents-md/contents/AGENTS.md --jq .content | base64 -d > AGENTS.md
```

## Principles (summary)

- No backward-compat shims; delete obsolete paths
- Simplest implementation that fully meets current needs
- Layered growth on a working end-to-end product
- Modular components with clear separation of concerns
- Prefer maintained libraries over reinvention
- Check existing dependencies before adding or reimplementing
- Long-term architecture decisions only (no throwaway shortcuts)
- Adopt proven patterns from mature products
