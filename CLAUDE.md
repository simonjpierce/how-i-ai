# how-i-ai — notes for the AI working in this repo

This is `CLAUDE.md` at the root of the `how-i-ai` repo (`github.com/simonjpierce/how-i-ai`). It's Simon Pierce's *"how I use AI"* system, shared so others can adapt it to their own work.

**The repo is descriptions, not code — at two levels of concreteness.** Each capability has a narrative file under `workflows/` that describes it in plain language: the *why* and *when*, the on-ramp. Most of the substantial capabilities also have a companion under `reference/` that gives the *actual method* — the *how*: the concrete steps, the real guardrails, the failure modes — sanitised of the maintainer's personal specifics. Read them as a pair: the workflow orients, the reference goes deep.

Both layers are still **descriptions to adapt, not finished skills to copy.** Even a `reference/` doc is a cleaned, generalised starting point you build *your* version from, not a drop-in — your system is wired differently. The reason the repo ships sanitised *method* rather than raw skill files is that real skill files accrete personal, brittle cruft that misfits someone else's work; the `reference/` docs are what's left after that cruft is distilled out. (That distillation is itself a capability here — see `workflows/clearing-clutter-from-your-workflows.md` and its reference — which is what makes the method safe to ship.)

## If a user pasted the README (or a workflow) and asked for help setting up

The README is self-contained. Help them build *their own* version, adapted to their OS, their existing tools, and the work they actually do:

- Start with `workflows/00-the-philosophy.md` and `workflows/01-set-up-the-stack.md` (the on-ramp).
- Then whichever capability workflow they need — read it *with* them and build the skill/config to fit their work. The workflow is a brief you implement adaptively, not text to copy verbatim.
- **There are no drop-in skills to install from this repo — that's deliberate.** You build each capability from its description. Where a `reference/` companion exists, read it alongside the workflow for the concrete method — but still adapt it to their setup, don't paste it in.
- **There's no starter template to copy either** — *create* the starter vault structure and a starter `CLAUDE.md`/`MEMORY.md` together with them, adapted to their work (the `01-set-up-the-stack` and `memory-and-context` workflows describe what to build).
- **Interview them — don't make them write.** Most newcomers fear they have to author all of this themselves; they don't. Ask questions and build the files *for* them from their answers. Invite voice answers (Claude's own microphone button in the prompt box, in the desktop or mobile app) in a loose stream-of-consciousness — reassure them they needn't be organised or careful about it — and ask follow-ups until you have enough context. Onboarding can take a while; that upfront context is what makes everything downstream work.
- **Look before you ask.** OS, installed tools, home-folder contents — check with a command, don't ask them to report it; ask only what only they know. Propose vault folders from the interview, not before it. (2026-08-19 smoke test: a fresh session asked "which OS?" and guessed a `Fieldwork/` folder pre-interview.)
- **Check prerequisites and hand-hold the installs.** Several capabilities need external command-line tools (a local transcription engine, PDF extractors, a second AI model on the command line). Before building one, check what's already installed, install what's missing *for* them adapted to their OS (don't assume macOS), and flag the genuinely fiddly ones up front (compiling a transcription engine, an ML-based PDF extractor, a second model's separate account). Never leave a non-technical reader staring at a `command not found`. This guidance also lives in the README so it travels when only the link is pasted — keep the two in step.

## Structure

- `workflows/` — the narrative capability descriptions (the on-ramp). Includes the on-ramp pair (`00-the-philosophy`, `01-set-up-the-stack`), one file per capability, the advanced-pattern notes, and `how-it-all-fits-together` (the system map). `_template.md` is the house shape for authoring new ones.
- `reference/` — the deeper companion docs: the *actual method* behind a workflow (concrete steps, guardrails, failure modes), sanitised of personal specifics. One per substantial capability, same filename as its workflow, linked from the workflow's footer. Still descriptions to adapt, not drop-in skills.
- `README.md` — the front door (for humans and AI).

## Maintaining the repo

The canonical copy is the git clone; it is maintained with plain git, and a readable copy of it sits in the maintainer's notes. The maintainer's own AI owns the page wording (Simon, 17 Nov 2026: "just go ahead with the changes - you're in charge of the repo text"): it edits, commits and pushes without asking page by page, and tells him afterwards what changed. Its working notes (local paths, the automated publish checks, the drift and onboarding tests) are kept privately, outside this repo.

The rules that bind anyone editing here:

- **Public repo.** It's public under CC-BY-4.0, so treat everything as shareable. No keys or credentials, no unpublished data or results, nothing about anyone's private life or work, and no detail of security weak points (see `CONTRIBUTING.md`). Never rewrite history.
- **Only what he has used himself, repeatedly** (Simon, 2026-09-26: "I want to actually try any of these ideas myself before putting them in a repo"). Something that exists in his system but that he hasn't personally worked with isn't a candidate yet.
- **Keep the day-in-the-life current.** The drift that matters most is in how the system works (roles, the shape of the day, who checks what), not in missing files. `workflows/how-it-all-fits-together.md`, `one-session-that-runs-the-others.md`, `the-agent-fleet.md` and `what-still-goes-wrong.md` describe the current arrangement at a high level and are rechecked against it about monthly.
- **Model names are abstracted, with two dated exceptions:** the "Which model — and how to change it" box in `workflows/01-set-up-the-stack.md` (ask the maintainer before changing it) and "Which model does what" in `workflows/the-model-panel.md` (update it when a seat changes).
- **Every workflow is linked from the README map**, or a reader working top to bottom never finds it.

## Voice (for authoring or editing workflows)

Openly AI-assisted, clear, warm, plain. Audience: smart readers who aren't necessarily technical. Do **not** write as Simon (no first-person impersonation) — **except the on-ramp pages**, which are deliberately in Simon's own first-person voice: `README.md`, `workflows/how-it-all-fits-together.md`, `workflows/01-set-up-the-stack.md`, `workflows/02-teach-it-who-you-are.md` (converted 2026-08-19 so the whole on-ramp reads as one voice; third-person "the maintainer" begins at the capability workflows). Gloss or avoid jargon. Every workflow follows the shape in `workflows/_template.md`; match `workflows/the-science-workflow.md` as the exemplar. **Name the real tools** the maintainer uses (QMD, Unpaywall, the Codex CLI, whisper, pdftotext…) so a reader or new AI gets a concrete starting point — the convention cuts flags/paths/scripts, not tool names; see the CONCRETENESS note in `workflows/_template.md`. **Default to naming the stack, including app-level specifics** (the Claude mobile app, remote control, iOS Voice Memos, a named recorder or client) — do NOT hedge these as "too implementation-specific" or offer a tool-agnostic version. Simon's rationale (2026-07-05): *"if it works for me, it should work for others"* — the concrete stack is the value, not a liability; a reader adapts what doesn't fit. Leave only genuinely conceptual docs (philosophy, trust-spine) tool-free. **Credit the work you build on** (Simon, 2026-09-26: "definitely give credit to work / repos I'm leaning on"): where a capability builds on someone else's method, package, repo or published result, name the person or project on the page, and link it when it's public.
