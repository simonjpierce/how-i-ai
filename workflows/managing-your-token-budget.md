# Managing your token budget

A set of habits and small automations that let you run an AI system all day, every day, on a fixed subscription — without the quota running out on Thursday and without the AI quietly getting slower and vaguer as its working memory fills up.

This is an idea file. Paste it into your AI agent — Claude Code or Codex — to build a version for your own work; it'll fill in the specifics in collaboration with you. (It has to be an agent that can create files on your machine — a plain chat assistant can't set this up.)

## The core idea

Every subscription plan has a ceiling on how much the AI can read and write in a week. Once you use an agent seriously — long sessions, scheduled jobs overnight, a fleet of specialists — you hit it. The instinct is to blame the big jobs, but **the cost of a session grows with its context size multiplied by the number of turns**, because on every single turn the AI re-reads *everything* already in the conversation — the instruction files, the loaded skills, every file it opened, every command's output. Those re-reads are most of what you spend: one session left running all day at a large context can cost more than a whole night of scheduled jobs.

So the lever is not "do less". It is **keep the working memory small, and keep it small for fewer turns**. Everything below is one of three moves: *see* how full the context is; *keep bulk out* of it in the first place; and *reset* it deliberately, without losing the work, once it gets big.

## The pieces

- **See it.** The desktop app shows how full the context is as a ring next to the model picker. Nothing changes behaviour like a number you can see.
- **Save at the line, automatically.** A small hook watches the context size on each message. When it crosses a threshold (the maintainer uses 600k tokens, 60% of a 1M window, then again every 100k), it tells the AI — not you — to run the light save itself at the next natural pause, say so in one line, and hand you the command to compress the conversation. The AI carries the reminder so it fires in the moment, every time; waiting for the pause means it never interrupts a task mid-step, and if you are about to close the session anyway you simply run the full close-out instead.
- **Save, then reset — one command.** The reset is compaction: the conversation is summarised to free room. Compaction alone loses detail, so pair it with the save step from [the session loop](./the-session-loop.md): a mid-session checkpoint command writes the handoff note and the logs, then hands back the compaction command ready to run. One keystroke, nothing lost, and every turn after it costs roughly a third of what it did. A separate hook re-injects the latest handoff after compaction so the AI picks up exactly where it was.
- **Keep bulk out: don't read long files whole.** Reading a 2,000-line transcript into the conversation is not thinking, it's plumbing — and it then gets re-read on every later turn. A hook blocks any unbounded read of a long file (500+ lines, whether via the file tool or `cat` in the shell) and offers two exits: a cheap, fast model (Sonnet) reads the file and returns a dense answer to the question, or the main model reads a bounded slice for edits and quotes. The same idea covers command output: a warning fires on a bare `git diff`, a full test run without `-q`, a recursive directory listing — anything whose output would land whole in the context and stay there.
- **Slim what loads every turn.** Skills (your saved commands) are re-read on every turn while they're active, and the *catalogue* of skill names and descriptions is in every turn regardless. Cut large skills down by taking the history out (see [Clearing clutter from your workflows](./clearing-clutter-from-your-workflows.md)) and by *tiering*: a two-mode skill loads only the mode in use. Keep the descriptions short too. And give the always-loaded memory file a hard size cap, enforced by a hook at write time, because over-cap content silently doesn't load.
- **Right model for the job.** Your top model orchestrates, judges and writes. Bulk reading, file summarising and routine extraction go to a fast, cheap model in a subagent. A second provider's command-line model (the maintainer uses OpenAI's Codex CLI) runs on a *separate* quota, so review passes and autonomous builds cost nothing from the main pool. Watch one trap: subagents inherit the main session's model unless told otherwise, so a "cheap" helper is only cheap if you say so.
- **Give unattended jobs a lighter start.** Every scheduled job pays a fixed entry cost before its first turn: system prompt, instruction files, hook output, the skill catalogue. For a mechanical job that never invokes a skill, start it from a minimal folder with skills disabled: that can roughly halve the entry cost, and over hundreds of runs a week it's a large saving.
- **Stop files growing without bound.** The logs the system writes and reads most — decision log, daily log, handoff log — are rotated nightly: old entries move verbatim to archive files, an index line stays behind, and a byte-count check proves nothing was lost. Files that get *dense* (a project register with 600-character lines) trip the read guard too, because tokens follow characters, not line count.
- **Pace the weekly allowance.** With a dozen sessions working, a week's allowance can go in a few days. The maintainer lets work run at full pace, closes finished sessions, keeps one standing session per agent, and hands legwork to the second provider on its separate quota. At a set point (about 85% of the week) the chief-of-staff session closes every session out so each can restart from its own notes, and the work moves to a second account.
- **Measure weekly, review monthly.** A weekly script (Saturday, just before the weekly system review) reads the AI's own session logs and reports the week's totals, the costliest sessions with their opening prompt, subagent overhead and cache ratios — plus which skills actually cost the most (body size × turns loaded, not just size) and whether the read guard is paying for itself. Once a month, a review session picks one layer of the system and asks what it produced against what it cost.

## How to build the display, the nudge and the save

The first three pieces work as one unit, and they are the ones to set up first. The display is already there; ask your AI to build the other two from the descriptions below, both small. In Claude Code the nudge is registered in the settings file (`~/.claude/settings.json`); the save is a custom command.

**1. The display.** In the desktop app there is nothing to build: the usage ring beside the model picker shows how full the context is. Glance at it the way you would a fuel gauge.

**2. The nudge (a hook on each message you send).** Register a script on the `UserPromptSubmit` event. It runs each time you send a message, and whatever it returns as `hookSpecificOutput.additionalContext` is read by the AI, not shown to you.

- The script is handed the path of the session's transcript file (`transcript_path`). Read only the end of that file (the last 400 KB is plenty), find the most recent reply's `usage` block, and add input, cache creation and cache read tokens. That sum is the current context size.
- Stop scanning if you reach a compaction marker (`isCompactSummary` or `compact_boundary`). Without that, the first message after a reset reports the old size.
- Keep a small state file per session holding the size at the last nudge. Fire once at the threshold, then only after each further step of growth. The maintainer uses 600,000 tokens (60% of a 1M window) and a 100,000 step.
- Word the message as an instruction, not a fact to pass on: *"Context is about 640k tokens and every turn re-reads all of it. At the next pause, run the light save yourself, say so in one line, and hand back the compress command. Don't interrupt a task mid-step."*
- Make it fail quietly: on any error the script exits without output, so a broken nudge never blocks a message.

Have the AI save on its own, at the next natural pause, and say so in one line. A nudge that only mentions the size is easy to ignore, one that saves the instant the line is crossed interrupts a task, and one that asks permission needs you every time.

**3. The save (one command, then one paste).** Write a command for the mid-session save (the maintainer's is `/update`). It brings the notes for the current work up to date, writes the handoff entry described in [the session loop](./the-session-loop.md), and ends by printing a ready-made compaction line: `/compact Focus on <the current thread; re-read the handoff entry after compacting>`. You paste that line and the conversation shrinks, with the work already in files.

- Keep it lighter than your end-of-day close-out. The learning steps (reviewing what went wrong, tidying memory) belong to the goodbye, not to every save.
- Add a `SessionStart` hook with the matcher `compact` that prints the latest handoff entry back into the fresh conversation, so the AI picks up where it left off.

**Check it works.** Lower the threshold to something small, send a few messages, and confirm the AI runs the save once at the next pause and says so, then stays quiet until the context has grown by a full step. Paste the compaction line it hands back, and check that the display drops and the AI can tell you what it was doing.

## What this does *not* do

It doesn't make the AI do less work, and it isn't a length limit on anything. A skill that's long because its method is long stays long; a session that needs 400k of context for one hard problem gets it. The target is *waste*: bulk that entered the context and was never needed, history re-read a thousand times, a mechanical job carrying a scholar's briefing. Nor is it worth doing before you feel the ceiling — a person on an entry plan doing one task at a time needs none of it. And it isn't a substitute for the notes: the reason a reset is safe at all is that the work already lives in files, not in the conversation.

## Why this works

Because the cost is multiplicative, small fixed savings compound. Taking 20k tokens out of what loads every turn saves 20k *per turn*, across every turn of every session, forever. Blocking one long read saves its size on that turn and on every turn that follows it in that session. And resetting deliberately at the nudge, rather than waiting for automatic compaction near the ceiling, makes every later turn cheaper. Measure before you build a saving, though: some are too small to be worth the trouble.

## Note

This is a pattern, not a fixed toolkit. Your thresholds, which model counts as "cheap" on your plan, whether you build the hooks or just adopt the habits — all yours, and each piece stands alone. The durable idea is: *the AI re-reads everything on every turn, so watch the size, keep bulk out, and reset on purpose — with the work already written down so the reset costs you nothing.* Paste this to your AI and build the version that fits how you work.

---

*Want the actual method? [The reference](../reference/managing-your-token-budget.md) lays out the maintainer's real version — the hook shapes, the thresholds, and the measurement scripts — cleaned of personal specifics. A starting point to adapt, not a drop-in.*
