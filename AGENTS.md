# praxl-oss: agent rules

Shared instructions for Claude Code, Cursor and Codex.

<!-- axiem-ai-standard:start (managed; edit the template, not this block) -->
## AI platform standard

Applies to Claude Code, Cursor and Codex, locally and in cloud agents.

### Connections and secrets: Composio only

- The **only** local credential is `COMPOSIO_API_KEY`, in the shell env or a gitignored `.env.local`
  (see `.env.example`). No other API key, token or password goes in `.env*`, code or chat.
- Platform connections (GitHub, Linear, Slack, Google, QBO, ...) go through Composio's native toolkits.
- Anything Composio has no native toolkit for is stored in **Doppler** and read at runtime through
  Composio's Doppler connection (Praxl skill `doppler`). Never print secret values.
- Deployed apps (Vercel, Render, ...) get secrets from Doppler's platform sync, never from committed files.

### Skills: Praxl only

- Skills live in Praxl (self-hosted, `https://axiem-praxl.onrender.com`). Edit them there; changes
  sync to `~/.claude/skills`, `~/.cursor/skills` and `~/.agents/skills` (Codex).
- Do **not** add `SKILL.md` files to this repo. If a skill needs changing, change it in Praxl.
- Missing a skill locally: `praxl sync --platforms claude-code,cursor,codex`.

### Cloud agents

`scripts/agent-setup.sh` installs Praxl skills in a fresh cloud machine. Each cloud environment needs
two secrets: `PRAXL_TOKEN` and `COMPOSIO_API_KEY`.

| Platform | Setup hook | Where secrets go |
|---|---|---|
| Claude Code (web) | `.claude/settings.json` SessionStart hook | Environment settings at claude.ai/code |
| Cursor background agents | `.cursor/environment.json` `install` | Cursor Settings → Background Agents → Secrets |
| Codex cloud | Environment setup script: `bash scripts/agent-setup.sh` | Codex environment secrets |

### How we work: Linear first

- Every change starts from a Linear issue. Use the Praxl skill `linear-workflow`: find or create the
  issue, branch `<issue-id>-<slug>` (Linear's suggested name), draft PR titled `<ISSUE-ID>: ...` with
  `Fixes <ISSUE-ID>` in the body.
- One issue per PR. PRs target `dev` where it exists, else `main`. Never commit to `main` or `dev` directly.
- Linear Review runs on PRs in critical repos. Fix or answer every finding before asking for approval.
- AI agents never approve, merge or promote to production. A named approver (see **Linear** below) does.
- Plans and specs go in Linear Documents. Docs that change with the code stay in this repo.
- Push back when asked to skip the issue, skip review, or work without clear scope: say the risk and
  the right path.
- This repo's own sections win over this block where they differ.
<!-- axiem-ai-standard:end -->

## Bucket

**Bucket: shared.** Works across personal, grotto and axiem. No project key of its own: agents use the Composio MCP connections (aliases `personal-*`, `grotto-*`, `axiem-*`, `shared-*`); a script that needs Composio uses the key of the bucket it touches.

## Linear

- Not a critical repo. Changes still go through an issue and a PR; Nick approves.
- Team: **Axiem (AXM)**. Project: [Axiem Skills](https://linear.app/axiem/project/axiem-skills-8991c787c6b4).
- Approvers: Nick (`ax-lead`).
- Release path: feature branch → `main` (squash merge). Nick merges.
