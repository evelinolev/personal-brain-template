# My brain

> A folder of plain text files that your AI can read and write. The whole point: everything is in one place and always with you — even long after the chat has ended.

This folder is almost empty right now. **That's how it should be.** It fills up as you actually use it.

---

## Start here

**1. Make your own copy.** At the top of this page, click the green **Use this template → Create a new repository** button. Name it something like `my-brain` and make sure you choose **Private**.

**2. Open it in Claude, in the browser.** Go to [claude.ai/code](https://claude.ai/code), connect your GitHub account when it asks, and pick your new repo. (Claude Code in the browser needs a paid Claude plan — Pro or higher.)

Then say:

> *Read AGENTS.md and do the first-time steps.*

Claude checks that your repo is private and asks you a few things.

**3. Then look at [`TOPICS.md`](TOPICS.md)** — what your brain wants to know about you. And [`HOW-TO-USE.md`](HOW-TO-USE.md) — ready-made sentences you can copy.

You can write to Claude in any language — it answers in yours.

---

## Saving happens by itself

You don't have to say "save to GitHub". The rule is already in [`AGENTS.md`](AGENTS.md): whenever Claude changes something in the brain, it saves it to GitHub right away.

If you want to be sure: *"Is everything saved to GitHub?"* Or open your repo on github.com and check whether the latest change is from today.

---

## What's where

| File / folder | What's in it |
|---|---|
| [`AGENTS.md`](AGENTS.md) | **The guide.** How the AI should work with you. Every AI reads it first. |
| [`CLAUDE.md`](CLAUDE.md) | A signpost to `AGENTS.md`, for Claude Code. |
| `01-me/` | Who you are, what matters to you |
| `02-health/` | What's going on with your health, what helps, what doesn't |
| `03-projects/` | One file per project (template inside) |
| `04-decisions/` | What you decided and why, what you've already tried |

---

## What goes where

| Where | What | Goes to GitHub? |
|---|---|---|
| **The brain** (`01-me/`, `02-health/` …) | What you learned and decided. Short. | Yes (private repo) |
| **The chat only** | Lab result PDFs, screenshots, long exports — paste or attach them so Claude can read them | **No.** Claude writes down only the conclusion. |
| **Other people's things** | Family's and friends' health, worries, secrets | **No.** Only what's about you. |
| **Secrets** | Passwords, social security number, IBAN, PINs | **Never.** Not in the chat either. |

**Why so strict?** GitHub keeps every version. Once something is saved, it doesn't disappear even if you delete the file — it stays in the history. Private means others can't see it. It doesn't mean it isn't there.

There is also a small check in the repo (`.githooks/pre-commit`) that stops a save if a file seems to contain a social security number, a phone number, an IBAN or card number, an API key or a password. It's a safety net, not a replacement for common sense. It does **not** run if you edit files directly on github.com.

---

## If your AI isn't Claude

Your brain is plain text files and belongs to you. Tell a new tool: **"read AGENTS.md"**. What's tied to one tool is listed in [`PORTABILITY.md`](PORTABILITY.md).
