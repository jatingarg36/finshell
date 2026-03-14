## Portfolio Analysis Strategy Agent

**Goal**: Give you a smart, structured portfolio review with minimum setup.

This repo ships a ready-made agent skill (`SKILL.md`) plus some helper files. You just plug it
into your editor and start asking portfolio questions.

---

### 1. Quick Install (Cursor / Codex-style editors)

- **One-liner via `npx` (global install)**  
  Replace `<GIT_REPO_URL>` with the HTTPS URL of this repo:

  ```bash
  npx degit <GIT_REPO_URL> /tmp/finshell-skill && \
    mkdir -p ~/.cursor/skills/portfolio-analysis && \
    cp -r /tmp/finshell-skill/skill/portfolio-analysis/* ~/.cursor/skills/portfolio-analysis
  ```

- **Option A – Project only**
  - Open this repo as a project in your editor.
  - Make sure your editor is configured to discover skills from the project (for Cursor this is automatic).

- **Option B – Reuse in many projects**
  - Copy the `skill/portfolio-analysis` folder into your global skills location, for example:
    - `~/.cursor/skills/portfolio-analysis` or
    - `~/.agents/skills/portfolio-analysis`
  - Restart / reload the editor.

The agent should appear with the name **“Portfolio Analysis Strategy”**.

---

### 2. MCP (Optional, already wired)

- This repo already includes an `mcp.json` that wires in MCP servers (e.g. Groww, Kite).
- If your editor supports project MCP config, simply open this repo and it will usually pick that up.
- If your editor needs MCP config elsewhere, just copy `mcp.json` from this repo to the location it expects.

You can leave `mcp.json` as‑is unless you know you want to point to different servers.

---

### 3. Use the Skill

1. Select the **Portfolio Analysis Strategy** agent in your editor.
2. Tell it:
   - What you hold (assets, cash, SIPs, etc.).
   - Your horizon, risk appetite, and any constraints.
3. Ask what you want, for example:
   - "Review my portfolio risk and concentration."
   - "Given this portfolio and a 10-year horizon, what should I change?"

The agent handles the internal steps (data intake, context clarification, modular analysis, output)
for you, and ends with a suggested **next time you should run this again**.

