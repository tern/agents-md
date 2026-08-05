# agents-md

Personal AGENTS.md engineering principles for AI coding agents (Grok / Claude / Codex / Cursor).

給 AI 編程 Agent 的 8 條工程原則：少寫多餘抽象、優先複用、分層成長、長期架構決策。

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
```

## 來源

- 整理與說明：https://x.com/AYi_AInotes/status/2084522269745820010
- 原始 8 條規則出自 Vercel Next.js 工程師 Marcos Hernanz（約 60B tokens 經驗總結）

## 注意

較適合 side project、內部工具與原型。生產環境請自行放寬「不保留向後相容」等激進條款。
