# How I use AI

A working system for doing real research, writing, and operations work *with* AI — where the work doesn't vanish at the end of a chat, but accumulates into a body of notes you and the AI both build on over time. It's the setup that I (Simon Pierce, a marine biologist) use in my own work. Hopefully you can take some of these ideas and adapt them to your own processes.

> **How to use this repo — the short version**
>
> 1. Install the free [Claude desktop app](https://claude.ai/download) and open its **Claude Code** tab. (Claude Code is the version of Claude that can read and write files on your computer — that's the whole difference from a chat window.) The app is free, but **the Claude Code tab needs a paid Claude plan** — a free Claude account can't use it. See [which subscriptions](./workflows/01-set-up-the-stack.md#which-subscriptions-start-cheap-upgrade-only-when-you-hit-real-limits).
> 2. Paste this link into it — `github.com/simonjpierce/how-i-ai` — and say: *"Read this repo and help me set it up for my work."*
> 3. It'll ask you some questions. Answer by talking (hold the mic button), as loosely as you like — it does the writing.
> 4. One setting worth changing straight away: the model. The default isn't the best communicator — see [which model I use and how to switch](./workflows/01-set-up-the-stack.md#which-model--and-how-to-change-it).
>
> That's it. You don't need to read the rest of this page first; the AI will. Everything below is here for when you want to understand *why* it works, or want to see what becomes possible once the foundation is in place.
>
> **Researcher at a university or non-profit research institute?** Before you pay for a plan, look at Anthropic's [Claude Team plan for scientists](https://claude.com/programs/team-plan-for-scientists): free or heavily discounted seats for a lab head and their group, with Claude Code included. The [help article](https://support.claude.com/en/articles/16634237-claude-team-plan-for-scientists) covers who's eligible, pricing and the common questions.

---

## The future is (almost) now

In 1987, Apple made a concept film of a researcher talking to an AI assistant — one that managed his calendar, pulled up the papers he needed, and even connected a video call. They called it the [Knowledge Navigator](https://www.youtube.com/watch?v=-jiBLQyUi38). Nearly forty years on we're not quite there, but we're close, and that's roughly the system this repo builds.

Worth a watch!

[![Apple's Knowledge Navigator concept video (1987)](https://img.youtube.com/vi/-jiBLQyUi38/hqdefault.jpg)](https://www.youtube.com/watch?v=-jiBLQyUi38)


## Found AI both exciting, and slightly underwhelming, at the same time?

A lot of people have already found platforms like ChatGPT or Claude genuinely transformative for their work. The challenge is that **you start from scratch each chat.** Yes, there's some built-in memory, and you can use Projects to provide access to resources, but typically you'll be spending at least some of your time re-briefing the model instead of working, especially as you progress to complicated tasks.

And bigger tasks are very possible. A chat assistant runs on a simple loop: you send a prompt, it answers, you go around again. An *agentic* tool — Claude Code is the one I use — works differently. You hand it a whole **task**, not a prompt: it gathers the context it needs, asks you a clarifying question or two if it has to, then goes and *does* it — often working on its own for a long stretch before coming back with the result. That can mean far more than drafting a reply: setting up automations, running an analysis that takes hours, even working overnight on something you'll review in the morning. Most people have only ever used the chat interface and have no idea an AI can work this way — and it's the capability everything else here is built on.

Here's how I think about my AI system. My brain isn't built to *store* everything — it's built to *think*. That's why I write things down: notes, papers, lab books. An AI is similar, but even more so. It's extraordinarily capable, but it was never designed to remember every detail of what you're working on in its head — so we apply the same solution. **Split the job in two: the AI is the thinking engine, and a folder of plain files on your own computer is the memory.** You direct — you say what you want done. The AI thinks, does the work, and as it goes it reads from and writes back to that external memory, so it shows up sharper every time instead of starting cold.

Those files live in **Obsidian** — a free, friendly editor for plain-text notes that an AI can read and write as easily as you can. That folder of notes is, in Obsidian terminology, your **vault.** And here's what makes it powerful: over weeks, you're effectively **externalising your own knowledge into a private system on your own machine.** The AI, reading from it, gradually ends up with much the same background on a topic that you carry in your head — and that's when it's able to start working like someone who actually understands your world.

Where this earns its keep, for me, is getting science *out.* A paper has a regular structure, and once you've written a few you know *your* preferred recipe: my introductions tend to run four or five paragraphs — a broad opener, then narrowing toward the question, then the previous work on it, then the aims of the study. My Discussion text also has a regular structure. Much of what we call expertise is really a stack of rules applied consistently. Write that into your vault once, and the AI can then draft using your existing mental model, instead of reinventing the wheel every time — and it keeps the draft accurate as it goes, checking that the numbers in the manuscript still match the analysis and that every citation points to a paper that actually exists.

AI isn't doing work that I *can't* do myself (though it's far better at coding than I am); what it's doing is **getting me to the end result faster.** The version I submit is the version I'd have written anyway — I just arrive at it by iteratively working with AI and editing the outputs, rather than starting from a blank page and a vague sense of existential dread. The point is to externalise enough of my knowledge that the AI can at least match my own standard — so my time can be spent on doing more science and conservation.

So that's the main "trick": ensure your AI-augmented work is retained in durable files instead of a disposable chat, so you can always come back to it, improve it, and expand on it. Today's note is next week's starting point – knowledge and experience are captured and built on.

**Two things make it work:**

- **Claude Code** — an AI that can read and write the files on your computer, not just talk in a chat window. This is the part that matters: it's how the AI can actually *do* the work and keep the record, rather than handing you text to copy out yourself. A plain chat assistant — ChatGPT, Gemini, or Claude in a browser — can't do this. **Claude Code is what I use, and what this guide is written for.** (I also keep OpenAI's **Codex** on hand to run independent second models: Sol for everyday checks and code, Astra for science and fact-checking, both on high effort — we'll come to that later, it's not something you need to get started.)
- **Obsidian** — a free editor for those files. They're plain markdown, so any tool can read them. Obsidian is an easy way for both humans and AI to read and write notes.

Because your knowledge lives in *your* files rather than inside any one AI's memory, **you're never locked in.** I use Claude Code today; if something better comes along tomorrow, I can switch to it and lose nothing — my notes, decisions, and context all sit on my own computer, not inside the AI's proprietary memory system. The AI model is a commodity; your vault is your own knowledge base. (That's also why this guide just names Claude Code — it's what I actually use, for now. The Obsidian vault is what makes it easy to change engines later if you want to.)

Everything else here is detail that makes this run smoothly.

## How I work now (December 2026)

The short version of where this has got to, for me. The detail is in [how it all fits together](./workflows/how-it-all-fits-together.md).

- **One app, one session per job.** Everything runs in the Claude desktop app's Code tab on my Mac; I don't use a terminal. Each piece of work gets its own session in the sidebar, and I reach the same sessions from my phone when I'm away from the desk, mostly by talking.
- **A chief of staff.** One long-running session starts the work, checks what comes back against the files, manages the specialist agents like a line manager, and brings me only what needs me.
- **A team of specialists.** One agent per area of my work and life, each with its own notes, ranked list and record of my rulings, working through its list during the day.
- **A strategic advisor.** A peer, not a manager: it holds my longer-term goals and asks whether the day's plan actually serves them.
- **A morning walk and one list.** The system prepares overnight, asks me only the questions whose answers start real work while I walk, and then coaches me through one short list at my desk, one thing at a time. I make the decisions and press Send.
- **A second model beside the first.** A model from a different company checks the important work, and sits beside the chief of staff and the advisor so they argue things out before anything reaches me.

It doesn't all work yet; [what still goes wrong](./workflows/what-still-goes-wrong.md) is the honest list.

## At a glance

```
                   ┌───────────────────────────────┐
                   │   YOUR VAULT  (folder of .md)  │
                   │                               │
                   │   notes · transcripts ·       │
                   │   projects · drafts · grants  │
                   │   daily logs · ...            │
                   └───────────────┬───────────────┘
                                   │
                       read & edit the same files
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
              ┌─────▼──────┐               ┌──────▼──────────┐
              │  OBSIDIAN  │               │  CLAUDE CODE    │
              │  (human)   │               │      (AI)       │
              └────────────┘               └──────┬──────────┘
                                                  │
                          The AI also auto-loads each session:
                                                  │
                   ┌──────────────────────────────┼──────────────────────────────┐
                   ▼                              ▼                              ▼
           ┌───────────────┐            ┌────────────────┐           ┌────────────────────┐
           │   CLAUDE.md   │            │   MEMORY.md    │           │   your skills      │
           │   root +      │            │   what the AI  │           │   /research        │
           │   per-folder  │            │   has learned  │           │   /transcribe      │
           │   cascade     │            │   over time    │           │   /document  …     │
           └───────────────┘            └────────────────┘           └────────────────────┘

      Plus hooks & scheduled automations once friction shows up (advanced, optional).
```

The vault is the shared substrate — you and the AI both read and write the same `.md` files. Everything else hangs off that one fact.

---

## The four customisation layers

The system gets more useful over time through four layers. **The AI does the building, not you.** Many people hesitate because they assume they'll have to write and maintain all of this themselves. You don't — Claude Code creates and updates these files as it works, and asks you when it needs something:

1. **Instruction files (`CLAUDE.md`).** Plain markdown files that load automatically when the AI works in a folder. A root file holds your cross-cutting preferences (*"I write in UK English", "I'm a marine biologist", "be measured in your claims"*). Domain folders can have their own with team names, terminology, project context. Write once, applies forever.

2. **Auto-memory.** A distilled knowledge base that loads every session. When you correct the AI on something — *"don't batch questions, ask them one at a time"* — it saves the correction here, so you rarely have to correct the same thing twice.

3. **Reusable workflows (skills).** Type a short command — `/research`, `/transcribe`, `/document` — and the AI follows a workflow you've saved. You build these as you go: notice a workflow you'll repeat, and ask the AI to turn it into one. (The workflows in this repo describe the most useful ones, so your AI can build them *for you*, adapted to your work.)

4. **Hooks and automations** *(advanced)*. Things that run on a schedule or in response to events. You don't need these on day one.

You don't build all of this up front. **You start by handing the AI real tasks and having it document the work into a note as it goes** — and that note becomes the memory you both build on next time. The rest grows underneath you as you notice friction and let the system improve itself.

---

## What's in this repo

This repo is **descriptions, not code.** It deliberately doesn't ship a big pile of my current skills for you to copy — these get bloated and over-fitted to the person who wrote them, so dropping one into your setup will just drag in baggage that creates confusion. Instead, each **workflow** is a plain-language description of one capability: what it does, how it works, and enough detail that you can paste it into Claude Code and have it *build that capability for you*, shaped to your own setup. You get the idea; your AI works with you to build a personalised version that fits your own workflow.

Most of the substantial capabilities also have a deeper **reference** companion — the actual cleaned-up *method* behind the workflow (the concrete steps, the guardrails, the failure modes I hit), with my personal specifics stripped out. It's still something to adapt, not a skill to drop in — but when you want the *how* rather than just the *what*, it's a far more concrete starting point than the description alone. The workflow orients; the reference goes deep. (That stripping-out is itself one of the workflows here — *clearing clutter from your workflows* — which is what makes the method safe to share.)

```
how-i-ai/
├── workflows/   The descriptions — start here. On-ramp, one per capability, + a system map.
└── reference/   The deeper companions — the actual sanitised method behind a workflow.
```

## What to build first

The map below is the whole system, and it looks like a lot. You don't build it in that order or all at once — [your first month](./workflows/your-first-month.md) walks through a sequence that should work. In short:

- **Day 1 — the foundation, on real work.** Install the stack, let the AI interview you and write your standing-instructions file (first rule: write it down as you go), back the vault up to GitHub, and install the [session loop](./workflows/the-session-loop.md)'s one-command quick save as your first command, because it's what makes "write it down as you go" actually happen. Start [the agent fleet](./workflows/the-agent-fleet.md) straight away: a chief of staff session that runs your projects, plus a brief for each specialist your work needs (for a researcher, [a science agent](./workflows/a-science-agent.md)). Then do *one real task* end to end in a project session. Desktop app, entry-level plan, no second model needed.
- **Month 1 — make it know you.** Bring in the papers that matter now, one lab notebook per analysis, and a weekly check by the chief of staff. [Memory and context](./workflows/memory-and-context.md), so corrections stick. [The daily coach](./workflows/the-daily-coach.md) if the to-do pile is the problem. One science workflow — [citation verification](./workflows/citation-verification.md) is the easiest first win, [lab-notebook analysis](./workflows/lab-notebook-analysis.md) the most valuable.
- **Later, when the need shows up.** A second AI model for independent cross-checks, handing bigger jobs off to run without you (in [sessions beside you](./workflows/running-many-sessions-at-once.md), or [overnight](./workflows/the-overnight-workhorse.md)). Each is worth it only once you have enough going on that planning the work and waiting on it are themselves a cost.

## The workflows, in order

This is the full map. Read the on-ramp (section 1) in order; each page points you to the next. Then build from the sections below as you need them. The heart of the collection is the **science and scholarship core** (section 4); the rest is the foundation it stands on, the way the day runs, and the capabilities that support it. Each workflow is short and self-contained: read it, or paste it into Claude Code and have it build that capability on your machine, adapted to your work.

### 1. Start here — read these in order

- [The philosophy](./workflows/00-the-philosophy.md) — why the vault-as-memory model works; the one idea everything rests on. (A short read, not a task.)
- [How it all fits together](./workflows/how-it-all-fits-together.md) — how I actually work now: the desktop app, a chief of staff and a team of specialist agents, a strategic advisor, the morning walk, one list for the day, and a second model checking the first. (Orientation, not something you build.)
- [Set up the stack](./workflows/01-set-up-the-stack.md) — Obsidian + a file-capable AI; the foundation everything else builds on.
- [Teach it who you are](./workflows/02-teach-it-who-you-are.md) — the onboarding interview that fills in your standing-instructions file and sets up your vault folders.
- [Your first month](./workflows/your-first-month.md) — what to switch on, in what order: real projects on day one, a chief of staff and specialist agents from the start, the rest only when the work asks for it.
- [Staying in control](./workflows/staying-in-control.md) — nervous about what an AI might do with your files and email? The difference between asking it to be careful and setting a control that makes it careful, the settings that keep it from acting without your say-so, and the safety nets that make mistakes recoverable. (Read it before you connect anything you care about.)

### 2. The foundation — make the AI know you

Set these up first; they're what turn a generic assistant into one that knows your work:
- [Memory and context](./workflows/memory-and-context.md) — the personalisation loop: the AI learns how you work and stops repeating mistakes.
- [The session loop](./workflows/the-session-loop.md) — orient, capture as you go, hand off cleanly; keeps the AI current on what you're doing.
- [Surfacing conflicts](./workflows/surfacing-conflicts.md) — flag what's unresolved instead of letting the AI smooth a disagreement into false confidence.

### 3. Running the day — one home, a team, and you deciding

How the work actually gets organised once there's a lot of it: where you work, who does what, and how it reaches you one thing at a time.
- [The desktop app and your phone](./workflows/the-desktop-app-and-your-phone.md) — the desktop app as the one home for everything, and the Claude mobile app connected to it through Remote Control, so you can work from your phone while the files stay on your computer.
- [One session that runs the others](./workflows/one-session-that-runs-the-others.md) — a long-running chief-of-staff session in the desktop app starts each piece of work in its own session, checks every report against the files, and brings you one decision at a time.
- [The agent fleet](./workflows/the-agent-fleet.md) — specialists that each keep their own list and work through it, a chief of staff that manages them, and a strategic advisor that asks whether it's the right work at all.
- [The interview loop](./workflows/the-interview-loop.md) — let those specialists ask *you* what they can't work out, and answer by talking on a walk.
- [The daily coach](./workflows/the-daily-coach.md) — plan the day from your real inputs, then get walked through it one task at a time — one daily plan for the main work, what it crowds out, and the email replies that matter. For when the to-do pile is the thing stopping you from starting.
- [Running many sessions at once](./workflows/running-many-sessions-at-once.md) — five conversations on the same files: make the others visible, build in worktrees, lock what's shared, re-verify parked steps.
- [The overnight workhorse](./workflows/the-overnight-workhorse.md) — hand off work that doesn't need you watching: the full overnight queue, and why I now keep the night for routine drafting and start bigger jobs in the daytime.
- [Managing your token budget](./workflows/managing-your-token-budget.md) — the AI re-reads everything on every turn; see the size, keep bulk out, reset on purpose — how to run all this on a fixed subscription without hitting the ceiling.

### 4. The science & scholarship core — the spine

The centre of gravity: getting research *out*, from data to a paper you can trust, with verification built into every stage. Start with the trust spine and the analysis notebook; add the later stages as a project moves toward submission.

- [Can we trust the machines?](./workflows/the-trust-spine.md) — **read this one first.** *The trust spine* — the discipline that makes AI autonomy safe: a different model checks the one that did the work, every number is re-verified, every citation checked against the real record. Everything below is an instance of it.
- [The science workflow](./workflows/the-science-workflow.md) — the overview that ties the arc together (read it next for the whole shape), plus the manuscript-drafting stage; building starts with the analysis notebook below.
- [Lab-notebook analysis](./workflows/lab-notebook-analysis.md) — run an analysis like a lab book: every step logged and independently checked, before and after. The foundation the paper rests on.
- [A science agent](./workflows/a-science-agent.md) — a standing research assistant that knows every project, its stage, its data rules and the mistakes made before, so each research session starts already briefed; includes seeding one for a student.
- [Working with a co-author](./workflows/working-with-a-co-author.md) — when two people write a paper and both have an AI, the shared repository becomes the paper's home base; how to set the ground rules so the two assistants help each other instead of overwriting each other — and how to share the method without sharing the unfinished paper.
- [Citation verification](./workflows/citation-verification.md) — check every reference against the scholarly record, because AI invents real-looking papers that don't exist.
- [Writing in your voice](./workflows/writing-in-your-voice.md) — make AI prose sound like you (from the measurable features of your own writing), and rework it without the meaning drifting. Useful for anything you write, not just papers.
- [Reviewing your own manuscript](./workflows/reviewing-your-own-manuscript.md) — put your paper through a hostile, independent review before you submit it, and fold the fixes in.
- [The replication audit](./workflows/the-replication-audit.md) — check that your study is genuinely set up to be re-run: every figure and number traceable to runnable code and data in the repository.
- [Reviewing someone else's manuscript](./workflows/reviewing-others-work.md) — review a paper twice over, verify the numbers, hand the author a clear write-up.
- [Searching your vault](./workflows/searching-your-vault.md) — give the AI a way to find anything in your notes by meaning, not just exact words; the retrieval layer the reference library and deep research both lean on.
- [The reference library](./workflows/the-reference-library.md) — mirror your curated literature into the vault so the AI searches it first, and keep it from going stale.
- [Deep research](./workflows/deep-research.md) — point the AI at a question and get back a verified, cited report.

### 5. Supporting capabilities — feed and surround the science

The breadth that keeps a working life running, framed as support for the output above:
- [The intake loop](./workflows/the-intake-loop.md) — get the firehose of incoming material (papers, articles, voice notes, thoughts) into the vault and filed where you'll find it.
- [Writing and review](./workflows/writing-and-review.md) — draft serious non-paper writing (a grant, an update, an essay), get an independent critique, polish.
- [Sharing a note as a web page](./workflows/sharing-notes-as-web-pages.md) — turn any note into a clean, shareable link for free, in one step, without it leaving your control.
- [Transcription](./workflows/transcription.md) — talk → clean notes + action items.
- [PDF to markdown](./workflows/pdf-to-markdown.md) — papers → clean text in your notes.
- [Translating documents](./workflows/translating-documents.md) — a long foreign-language document → a faithful, cross-checked English version you can trust on the details.
- [Automated photo-ID image upload](./workflows/automated-photo-id-image-upload.md) — turn a folder of tagged field photos into properly-formatted records in a shared research database, uploaded in the background; the human supplies the judgement, the AI builds the plumbing.
- [Matching a photo-ID catalogue](./workflows/matching-a-photo-id-catalogue.md) — check a season of sightings against the site, the region and the ocean basin at once, with a tested rule for how far to trust a match; the AI shortlists and keeps the books, a person confirms every identity by eye.

### 6. Checking the work and keeping it safe

Independent checks, and the safety nets that make mistakes cheap:
- [The model panel](./workflows/the-model-panel.md) — put several independent AI models on one problem and reconcile them; cross-checked results when being right matters more than being fast.
- [An undo button for your whole vault](./workflows/an-undo-button-for-your-vault.md) — keep a running history so an edit (including an AI's) can be taken back, keep copies that don't fail together, and restore from them monthly to prove they work.
- [Knowing when your automations broke](./workflows/knowing-when-your-automations-broke.md) — one intake page every job reports to, a session-start pre-flight that keeps new failures apart from known ones, and health checks that test the outcome rather than the run.
- [When a rule should be code](./workflows/when-a-rule-should-be-code.md) — judgement stays prose; mechanics the AI keeps getting wrong becomes a small script that fires at the moment of the mistake, with a reason, a target and a fail-open guarantee.

### 7. Keeping the system healthy — *(worth it once there's enough of it to tend)*

How the system improves itself, stays tidy, and doesn't lose things:
- [The self-improvement loop](./workflows/the-self-improvement-loop.md) — the system sands its own rough edges.
- [Growing your own capabilities](./workflows/growing-your-own-capabilities.md) — how the system mints new workflows of its own, and changes itself safely.
- [Clearing clutter from your workflows](./workflows/clearing-clutter-from-your-workflows.md) — the counterpart to growing: prune the cruft your commands accrete over time, with a check that proves nothing load-bearing was lost.
- [Nothing rots](./workflows/nothing-rots.md) — every deferral names an owner, a surface and a trigger, or it's a loss dressed as a plan; dated decisions get walked.
- [Parking a thread](./workflows/parking-a-thread.md) — stop working on something for weeks and let a cold session resume it in one move: one living doc with a pickup prompt, plus a reminder that fires.
- [What still goes wrong](./workflows/what-still-goes-wrong.md) — the honest list: drafts that don't get sent, hand-offs that drop work, checks that test the wrong thing, assistants that over-ask or turn a passing remark into a rule, and the supervision that hasn't gone away.

---

## The stack

- **[Claude Code](https://docs.claude.com/claude-code)**, in the [Claude desktop app](https://claude.ai/download) — it runs hooks, skills, and scheduled tasks, and the Claude mobile app connects to it from your phone through [Remote Control](./workflows/the-desktop-app-and-your-phone.md). This is what the guide is written for. (Prefer a different file-capable agent, like OpenAI's [Codex](https://github.com/openai/codex)? The workflows are plain descriptions, so your agent can adapt them.)
- **[Obsidian](https://obsidian.md)** — where the notes live.

*Optional, when a workflow asks for it:* the [Codex CLI](https://github.com/openai/codex) — used as an independent *second* model for the cross-checks in the research and writing workflows (a different model checking the first one's work).

## Who this is for

Anyone doing knowledge work — research, writing, operations — who wants their AI to accumulate context over time instead of starting from zero every session. It's written as *how I actually work*, not a one-size-fits-all product: the worked examples lean on my own science and conservation work, and you adapt the pattern to yours.

## The quickest start

If you've already got Claude Code installed and just want to begin, point it at this repo — paste the address `github.com/simonjpierce/how-i-ai` into a session and ask it to read the repo and help you set this up on your machine, adapted to your operating system and the work you actually do. That's the easiest way to hand it the full picture in one go.

It'll read the workflows, set up your vault and a starter config, and get you to your first real task. There are no skills to install — the workflows describe what to build, and your AI builds the pieces with you as you need them. (My own live, unsanitised skill files do exist, in a private repo — they're over-fitted to my setup and full of my own plumbing, which is why they're not here, but if you'd like read access to see the real thing, ask me.)

## If you're the AI helping someone set this up

Reading this because someone pasted the link and asked for help getting started? This part is for you. Build them *their own* version, adapted to their operating system, the tools they already have, and the work they actually do — don't hand them text to copy out:

- **Interview them — don't make them write.** Most newcomers fear they have to author all of this themselves; they don't. Ask questions and build the files *for* them from their answers. Invite voice answers (Claude's own microphone button in the prompt box, in the desktop or mobile app) as a loose stream-of-consciousness — reassure them they needn't be organised or careful about it — and ask follow-ups until you have enough context. That upfront context is what makes everything downstream work.
- **Build, don't ship.** There are no drop-in skills or templates to copy from this repo — that's deliberate. *Create* the starter vault, the standing-instructions file (`CLAUDE.md`), and the memory file (`MEMORY.md`) together with them, and build each capability from its workflow description — and its deeper `reference/` companion where one exists, for the concrete method — shaped to their work, not pasted in verbatim.
- **Look before you ask.** Operating system, whether Obsidian / R / a command-line tool is already installed, what's in their home folder — check with a command rather than asking them to report it. Save their answers for the things only they know (their work, their preferences, their first task). And lay out vault folders *from* what the interview tells you, not before it.
- **Check prerequisites first, and hand-hold the installs.** Several capabilities need external tools — a local transcription engine, PDF extractors, a second AI model on the command line. Before you build one, check what's already on their machine, install what's missing *for* them (with their OK, adapted to their OS — don't assume macOS), and name the genuinely fiddly steps up front (compiling a transcription engine, an ML-based PDF extractor, a second model's separate account) so a non-technical reader knows which bits are the hard ones. When a tool isn't there, say so and offer to install it — never leave them staring at a `command not found` wondering whether the whole thing is broken.
- **One thing at a time — and in the order under "What to build first" above.** Get the foundation working, start a small agent structure — a chief of staff and briefs for the specialists their work needs — and do one real task. Leave the second model and the overnight workhorse for later. Don't try to build the whole system in a single sitting — it's meant to accrete one piece at a time.

## Living repo

This setup evolves. If something looks broken, stale, or contradicts another doc, open an issue or PR. See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Licence

Shared under [CC-BY-4.0](./LICENSE-CC-BY-4.0) (Creative Commons Attribution) — use and adapt it freely, with credit.

---

## Next step

**→ [The philosophy](./workflows/00-the-philosophy.md)** — the one idea everything is built on. Read that first; the on-ramp pages each point you to the next, and after that the map above is your guide.
