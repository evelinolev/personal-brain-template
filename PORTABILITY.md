# What works everywhere, what's tied to one tool

Your brain is yours and works with any AI. This file is where you can check that.

The rule is in `AGENTS.md`: **if you add something that only works in one tool, add a row here.** Test: *if I opened this repo tomorrow in a different tool, would it still work?*

---

## Works everywhere

| What | Why |
|---|---|
| All `.md` files | Plain text. |
| `AGENTS.md` | Most AI tools look for it by themselves. |
| `.gitignore` | Git itself follows it. PDFs, images and `.env` files never go to GitHub, whoever opens the folder. |
| `.githooks/pre-commit` (secrets check) | Git itself runs it — **but only once it's switched on** (`git config core.hooksPath .githooks`). `AGENTS.md` tells every AI to do that at the start of a session. It does not run when you edit files directly on github.com. |

## Only in one tool

| # | What | Where | What it does | In another tool |
|---|---|---|---|---|
| 1 | `CLAUDE.md` read automatically | `CLAUDE.md` | Claude Code reads it at the start of every session | Say in your first message: *"read AGENTS.md"*. |
| 2 | Secrets check switched on automatically | `.claude/settings.json` → `SessionStart` hook | In Claude Code (browser too), switches the secrets check on at the start of every session | The AI does it by hand, as `AGENTS.md` says. |

---

## If you switch tools one day

1. Check whether the new tool reads `AGENTS.md`. If not, tell it at the start of every session.
2. Go through this list and rebuild only what you actually use.
3. Try one real thing from start to finish and **check the result, not what the AI reports.**
