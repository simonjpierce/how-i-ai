# Set up the stack

The one thing you do before anything else: get the foundation running — somewhere to keep your notes (Obsidian), and an AI that can read and write those same notes (Claude Code). Everything else in this repo sits on top of this.

This is an idea file. Paste it into Claude Code and it'll walk you through the setup on your machine, adapted to your operating system and what you already have installed. The steps below are *my actual setup* — copy it, or let your AI suggest equivalents.

## The core idea

Two things are essential, and that's it:

1. **Obsidian** — a free app for keeping notes on your computer. Your notes are just plain text files (markdown) in a folder; Obsidian is the friendly window onto them — it renders everything cleanly and shows the links between notes. That folder of notes is your **vault**, and it's *yours*: plain files on your own disk, nothing proprietary. → **[obsidian.md](https://obsidian.md)**

2. **An AI that can read and write those files.** This is the part most people are missing, and it's the whole unlock. The ChatGPT or Claude you use in a browser can only *talk back* — it can't touch your files. But the same models come in a more capable form that can actually open, read, and edit the files on your computer and take actions for you. For Claude — the tool this guide is written around — that's the difference between **Claude Chat** (conversation only) and **Claude Code** (reads and writes your files, runs tasks for you). The file-capable form, not a browser chatbot, is what makes everything else work. (OpenAI's **Codex** is the equivalent if you'd rather use that; the workflows are plain descriptions, so they adapt.) → **[Claude Code](https://docs.claude.com/claude-code)**

Two small files then do a lot of the quiet work, loading automatically every time the AI starts: a **standing-instructions file** (who you are, how you like to work, what to call things) and a **memory file** (what the AI has learned about you over time). You don't author these — the AI builds and updates them as you go.

Everything else — a way to talk instead of type, a second AI for cross-checks — is an add-on you bring in later (all covered below), not a day-one requirement.

## The pieces, in a bit more detail

- **Obsidian** — the editor. Free. Point it at a folder and that folder becomes your vault; back it up however you back up anything else (this setup uses git + a cloud sync). → [obsidian.md](https://obsidian.md)
- **Claude Code** — the AI with file access, and my home base. **For most people the friendliest way in is the Claude desktop app, using its Claude Code tab** — no terminal needed. The app itself is free to download, but the Claude Code tab only works on a paid plan (see [which subscriptions](#which-subscriptions-start-cheap-upgrade-only-when-you-hit-real-limits) below). → [Claude Code](https://docs.claude.com/claude-code) · [download the Claude desktop app](https://claude.ai/download). It's where I do everything now. When I'm away from the desk I pick up the same sessions from the **Claude mobile app** on my phone, through a feature called Remote Control: everything still runs on my computer, and the phone is a window onto it (see [the desktop app and your phone](./the-desktop-app-and-your-phone.md)). That's my whole set-up.
- **Codex** *(where my second models run)* — OpenAI's equivalent of Claude Code. I run **Claude Code** as my everyday interface and keep **Codex** on hand to run independent *second* models (OpenAI's Sol for everyday checks and code, and the latest Astra model for second opinions, science, and fact-checking, both on high effort). I ask Astra for an independent second opinion quite often: two models catching each other's mistakes beats one. (You could run Codex as your main agent instead, if you prefer it; the workflows adapt either way.) → [Codex](https://github.com/openai/codex)
- **A voice interface** *(my single biggest speed-up)* — speaking is far faster than typing for giving the AI detailed context, so almost all detailed input here is dictated rather than typed. The simplest way is Claude's own dictation: in the **Claude desktop app**, press and hold the **microphone button** in the prompt area, speak, and release — your words go straight in, nothing to copy or paste. On my phone I do the same in the **Claude mobile app**, talking into a session that's running on my computer. (On a Mac you can also press **Fn** twice to dictate into any text field.) I used to speak into ChatGPT and paste the text across, because its transcription was better. I don't any more: Claude's is good enough now that I talk straight into the desktop app instead. (Dictation is on every Claude plan, so no premium subscription is needed to start.)
- **GitHub** *(free; worth setting up on day one)* — an online backup with full version history. A private repository for your vault means a deleted note or a bad edit is always recoverable, and one private repository per analysis project keeps its code and cleaned data backed up and easy to share with a co-author. You don't need to learn git: ask your AI to install GitHub's command-line tool (`gh`), sign in once in your own browser, and from then on the AI does the saving and backing up for you, usually as part of its end-of-session save. Keep data you aren't allowed to share, such as a partner's footage or a dataset under agreement, out of it. → [github.com](https://github.com) · more in [an undo button for your vault](./an-undo-button-for-your-vault.md)
- **The standing-instructions file** (`CLAUDE.md`) — loaded every session. It tells the AI who you are, how you work, your spelling and tone, where things live. The AI drafts a starter version with you during setup.
- **The memory file** (`MEMORY.md`) — also loaded every session. The durable record of what the AI has learned about working with you, so the lessons don't reset.

## Setting it up

The fastest path: paste this whole file into Claude Code and ask it to walk you through installing the tools, creating the vault, and writing a starter standing-instructions file and memory file — all built with you, adapted to your work. Even simpler: point your AI at the whole repo — `github.com/simonjpierce/how-i-ai` — and ask it to read it and set you up. That hands it this page plus every workflow downstream at once, so it understands where you're heading rather than just the first step.

**You don't have to write any of this yourself.** The AI interviews you — and the easiest way to answer is by voice (the mic methods above): just talk, stream-of-consciousness, with as much detail as comes to mind. You don't need to be careful or organised about it — a rambling monologue is exactly right. The AI pulls out what it needs, asks follow-up questions to fill the gaps, and writes the files for you. Expect setup to take a little while: it's doing real work behind the scenes, and the context you give it now is what makes the whole system effective later.

**Let it act without nagging you.** Before it starts, switch your AI to Auto mode so it can install tools, create the vault, and write files without stopping for approval at every step — in the Claude desktop app, use the permission-mode selector in the prompt box and choose **Auto**, where a separate safety check reviews each action before it runs. (Not "Bypass permissions", which switches the checks off.) Otherwise setup stalls on a wall of yes/no prompts and feels broken when it isn't. You can dial it back any time, and [staying in control](./staying-in-control.md) covers the settings that make it ask before anything you can't take back.

The order that works: install the editor → create the vault folder → connect the AI to it → write a short standing-instructions file (you can grow it over time) → do one small real task to feel the loop. Don't try to set up everything at once.

## Which subscriptions (start cheap, upgrade only when you hit real limits)

You don't need the top tier of anything to begin — find your *actual* limits before paying for more.

- **Claude Code** — needs a paid Claude plan: a free Claude account can chat, but it can't use Claude Code. Start on the entry paid plan (around US$20/month) and use it for real work. If its limits keep interrupting you, step up: the **mid plan (around US$100/month)** is where most heavy users settle, and the top plan (around US$200/month) is only worth it once you're hitting the mid plan's limits. My own workload is far heavier than a newcomer's, so don't buy for my volume on day one.
- **If you're a researcher, check the scientists' plan first.** Anthropic's [Claude Team plan for scientists](https://claude.com/programs/team-plan-for-scientists) gives principal investigators (or equivalent) at universities and non-profit research institutes free standard seats — or premium seats with five times the usage for US$15/month — for themselves and their lab (up to 25 seats), with Claude Code included. The discounted pricing runs for 12 months from sign-up, and most applications are reviewed within seven business days. Anthropic's [help article](https://support.claude.com/en/articles/16634237-claude-team-plan-for-scientists) answers the common questions, including what to do if your university already has a Claude agreement.
- **ChatGPT** — not needed for dictation or transcription, and only needed at all later, if you add Codex as a second model for cross-checks (above). The standard paid plan (around US$20/month) is enough to start. I run a higher tier because I use Codex (OpenAI's coding agent) a lot — worth it at that volume, but only once the cheaper plan's limits actually start to bite.

*(Plan names and prices change — treat these as a rough guide and check current pricing.)*

## Which model — and how to change it

<!-- model-box model=claude-opus-5-6 effort=high as_of=2026-12-23 -->
This matters more than it looks. The difference between models is large enough that a newcomer on the wrong one may conclude the whole approach doesn't work. On most plans Claude Code now starts you on the same model I use, so the main thing to check is that yours does too.

**What I use (as of 2026-12-23):** two Claude models, both at *high* effort.

- **Claude Opus 5.6** for nearly every session: the actual work, plus background and overnight jobs.
- **Claude Fable 5.2** for orchestration: the [chief-of-staff session](./one-session-that-runs-the-others.md) that starts and checks the others, and the strategic advisor. You don't need this one to begin with.

For an independent second opinion I go outside Claude, most often to the latest Astra model from OpenAI, also on high effort, run through Codex (see [the model panel](./the-model-panel.md)).

Both Claude models start at *medium* effort, and that's the sensible starting point; I run high and watch the quota. If Opus 5.6 isn't in your model picker, pick the most capable Opus your plan offers.

**How to change it:** in the desktop app, use the model picker next to the prompt box (in a terminal, `/model` does the same). To make it stick, put `"model"` and `"effortLevel"` in your settings file — or just ask your AI to set its own default model and effort for you.

This block is kept current: I'll update it if my daily driver changes. Model names churn quickly, so treat this as "the newest Opus, at medium effort or above" if the names here have moved on.

## What this does *not* require

It doesn't require a terminal (I don't use one), a specific AI vendor, or any particular operating system. It doesn't require you to be technical — the AI does the fiddly parts if you let it. And it doesn't require committing to the whole system up front: the foundation is enough to be useful on day one, and you add the rest (the workflows) when a need shows up.

## Note

This is one concrete setup, not the only one. Swap any piece for an equivalent you prefer — a different editor, a different AI, a different way to back things up. The essential shape is unchanged: *files in a folder, an editor for you, an AI that can edit the same files.* Paste this to your AI and build the version that fits your machine.

---

## Next step

**→ [Teach it who you are](./02-teach-it-who-you-are.md)** — the onboarding interview: import what your current chatbot already knows about you, then let the AI interview you to fill in your standing-instructions file and set up your vault folders.
