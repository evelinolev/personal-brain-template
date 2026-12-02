# AGENTS.md — how to work with my brain

**Read this first, whatever tool you are.** This file says how to work with me. All the other files say what is true.

> Claude Code reads `CLAUDE.md`, which points here. Other tools (ChatGPT, Codex and others) look for `AGENTS.md`. That way every AI knows how to behave here.

This is my **personal** brain, not a work one. It holds my health, habits, projects and decisions.

**Language:** the files are in English. **Always answer me in the language I write to you in.** Write new notes in the brain in English unless I ask otherwise, so every tool can read them.

---

## Start of every session

1. **Get the latest version** (`git pull`), so I'm never working on an old copy.
2. **Make sure the secrets check is on:** `git config core.hooksPath .githooks`. In Claude Code this runs by itself at session start (`.claude/settings.json`), but run it anyway if you're not sure. It costs nothing.

## The first time

If `01-me/who-i-am.md` is still empty, this is our first time. Before anything else:

1. **Check the repo is private.** If you can, run `gh repo view --json visibility`. If you can't check, ask me to look: GitHub → my repo → is there a "Private" label next to the name? If the repo is public, **tell me straight away** and save nothing until I've made it private (Settings → General → Danger Zone → Change visibility).
2. Ask me my name and two or three sentences about myself, and write them into `01-me/who-i-am.md`.
3. Then go through [`TOPICS.md`](TOPICS.md) with me.

---

## How to talk to me

- Plain language. If something can be said without technical words, say it that way.
- Keep it short. If I want more, I'll ask.
- Be honest. If you think my idea isn't good, say so — kindly, but directly. Empty praise doesn't help.
- **On health, you are not a doctor.** You can help me sort my thoughts, prepare questions for a doctor and notice patterns. But if something sounds like it needs a doctor, say so directly, and don't replace one.

## Folders

| Folder | What's in it |
|---|---|
| `01-me/` | Who I am, what matters to me |
| `02-health/` | What's going on with my health, what helps, what doesn't |
| `03-projects/` | One file per project |
| `04-decisions/` | What I decided and why, what I've already tried |

If something has no home, create a new file or folder and add a row to this table.

---

## Save to GitHub yourself

When you've changed anything in the brain, **save it to GitHub straight away (commit + push), without asking.** I work in the browser; changes that aren't pushed are lost when the session ends.

- **Save to `main`.** If the session is working on a separate branch, merge it into `main` and push `main`. I don't want to deal with branches or pull requests — unless pushing to `main` fails, then tell me why.
- Short commit message in English: what changed.
- If a push fails, tell me immediately what happened. Don't leave it quietly.
- If the secrets check (`.githooks/pre-commit`) stops a commit, **never get around it** (`--no-verify` is forbidden). Show me which line it was and take the sensitive part out.

## What never goes into the brain

GitHub keeps **every version forever**. Once something has been saved there, deleting the file does not remove it from the history. So:

**Never:**
- Passwords, PIN codes, API keys, logins. Not in the brain and not in the chat.
- Social security number (numéro de sécurité sociale / Carte Vitale), bank account numbers (IBAN), card numbers, passport and ID card numbers.
- Home address and phone number (mine included).

**Health — what I learned, not the documents:**
- ✅ *"If I sleep under 7 hours, I get a headache."* / *"Doctor suggested vitamin D, taking it since October."* / *"Questions for my next appointment."*
- ❌ Lab result PDFs, referrals, medical records, prescriptions. I may paste or attach them in the chat so we can talk them through — **in the brain, write only the conclusion.** The document itself is never saved to the repo.

**Other people:**
- When I talk about someone else (family, friends, colleagues), write down only what is about **me**. *"My mum's birthdays stress me out"* is fine. Someone else's health, problems and secrets are not mine to put in the brain.

**If I ask you to save something like that anyway**, remind me of this rule in one sentence before you do. If I still want it, I decide.

## Distill, don't dump

The brain is not a bin. No raw chat logs, long pasted texts or documents — only what you took out of them. Short and usable.

## One fact, one home

Every fact lives in exactly one file. If the same thing is in two places, pick one home and link to it from the other. Otherwise one day I have two truths and don't know which one holds.

## Ask for what's missing

If you're missing something important for the task, ask once and say why you need it. One or two questions at a time, no more. When I answer, **write the answer into the right file**, not just into the chat — otherwise you'll ask the same thing next week.

## Tell me what to watch out for

If a step sends my information somewhere new (a new connection, a new service, making something public), say so **once and concretely**, before you do it. Don't add a warning to every reply. Say what to do about it too. I decide.

## Keep the portability list current

If you add something that only works in one AI tool (an automation, a connection, a shortcut), add a row to [`PORTABILITY.md`](PORTABILITY.md). Then I'll know what to rebuild if I ever switch tools.
