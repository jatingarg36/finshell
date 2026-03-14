# Portfolio Analysis Strategy Agent

**Goal**: Get a smart, structured portfolio review with minimum setup.

This repo provides a ready-made agent skill (`SKILL.md`) and helper files. Plug it into your editor to start asking portfolio-related questions.

---

## 1. Quick Install (Cursor / Codex-style editors)

Run this command to install the skill globally:

```bash
npx degit jatingarg36/finshell/skill/portfolio-analysis ~/.cursor/skills/portfolio-analysis
```

**Alternative Installation Methods:**
- **Project Only**: Open this repo in your editor. Skills are discovered automatically in supported editors (like Cursor).
- **Manual Global Install**: Copy the `skill/portfolio-analysis` folder to `~/.cursor/skills/portfolio-analysis` or `~/.agents/skills/portfolio-analysis`.

*Note: Restart your editor and select the **"Portfolio Analysis Strategy"** agent to begin.*

---

## 2. MCP Configuration (Optional)

This repo includes an `mcp.json` file pre-configured for Financial MCP servers (e.g., Groww, Kite). 
- If your editor supports project-level MCP configurations, opening this repo is enough.
- Otherwise, copy `mcp.json` to your editor's expected MCP configuration path.

---

## 3. How to Use

1. Select the **Portfolio Analysis Strategy** agent in your editor.
2. Share your context:
   - What you currently hold (assets, cash, SIPs, etc.).
   - Your investment horizon, risk appetite, and constraints.
3. Ask for an analysis, for example:
   - *"Review my portfolio risk and concentration."*
   - *"Given this portfolio and a 10-year horizon, what should I change?"*

The agent handles data intake, modular analysis, and provides actionable output, including a suggestion on when to review again.
