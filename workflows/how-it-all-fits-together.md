# How it all fits together

Here's how I actually use this system now, as of late December 2026. Seeing the whole shape of a reasonably mature (albeit rapidly iterating) system might help the individual pieces make more sense.

This is an orientation piece, not a setup task. It's the next few pages that start you building the foundations of your own system. (Though paste this page's address into Claude Code if you want to talk through how this shape would map onto your own work.)

## The core idea

Going forward, we'll often discuss each workflow as a single capability: writing a paper, doing 'deep research' on a topic, transcribing a meeting, or setting the AI to work while you pop out for a walk. On their own, each can be very useful. The real magic happens when they work together, and when there's some structure deciding what gets your attention.

The way I think about it now is a small organisation. I'm the one who decides and presses Send. A team of AI assistants does the remembering, preparing and checking. And, like any organisation, it needs a bit of management, or the team buries the person at the top in reports.

## Where I work

Everything runs in the **Claude desktop app** on my Mac, in its Code tab. I don't use a terminal any more. Each piece of work gets **its own session** (one conversation with its own job), and they all sit in the app's sidebar, where I can open, steer or stop any of them. When I'm away from the desk I talk to the same sessions from the Claude app on my phone, through a feature called Remote Control; the files never leave the Mac. Mostly I talk rather than type. See [the desktop app and your phone](./the-desktop-app-and-your-phone.md).

## The cast

- **Me.** I make the decisions that are mine (anything sent in my name, money, people, facts only I know, and which bigger jobs to start), check the drafts, and press Send. Nothing goes out without that.
- **The chief of staff.** One long-running session that is my main way into the system for getting things done. It starts each bigger piece of work in a session of its own, checks what comes back against the files, and brings me only what needs me: a decision that's mine, or a mistake or risk I'd want to act on. It doesn't send me a stream of reports about what the other sessions did. It's also the specialists' line manager: it keeps their goals and lists current, checks that what I say on a walk actually reaches the right specialist, and catches a session that has misread me or turned an offhand remark into a rule. It runs on the most capable model I have, because its real job is quality control. See [one session that runs the others](./one-session-that-runs-the-others.md).
- **The specialists.** One agent per area of my life and work: fundraising, communications, science, the organisation's admin, trips, photography, my side business, personal admin, health. Each keeps its own notes, its own ranked list and a record of my rulings, and works through that list during the day in its own standing session. See [the agent fleet](./the-agent-fleet.md) and, for a researcher, [a science agent](./a-science-agent.md).
- **The strategic advisor.** A peer rather than a manager, in its own session. Where the chief of staff helps me get things done, the advisor helps me work out whether I'm doing the right things: it holds my longer-term goals, checks each morning's plan against them, pushes back when I'm confidently wrong, and coaches me as an executive. It can ask the chief of staff for work, but starts none of its own.
- **System upkeep.** A separate long-running session whose job is keeping the machinery healthy: fixing what breaks, simplifying what's grown, and checking that scheduled jobs actually produced something. Keeping it apart from the chief of staff stops my day going unwatched while something gets debugged.
- **A second model beside the first.** In the two seats that matter most, the chief of staff and the strategic advisor, a model from a different company (OpenAI's, reached through its Codex tool) reads the same material and forms its own view first. The two compare notes and argue out where they differ, and I get one result, with the second model's own words linked beneath it. Where they can't agree on something that matters, I see both positions and choose. Different model families have different blind spots, and the disagreements are where the value is. See [the model panel](./the-model-panel.md).

## A day in the life

Here's my actual rhythm when I'm at home.

**Overnight.** From about 10pm the system prepares tomorrow. New material from the day (saved articles, papers, voice notes, meeting recordings) gets filed into the vault. Replies and donor thank-yous are drafted for me to check, never sent. Each standing meeting gets a short prep note. The questions for my morning walk are gathered and checked first, because they're what the morning depends on. Backups and health checks run, and anything that failed is meant to be fixed and re-run before I'm up. The night keeps to this routine work; bigger jobs start in the daytime, where I can see them.

**My morning walk.** I talk to the system from my phone, through a session on my Mac. It asks me the questions only I can answer, most pressing first, each one laid out with the evidence so I can react rather than start from scratch. The test for a walk question is simple: what work does my answer start, and why can't the AI just decide it? If it can take the next step sensibly on its own, it should, and I'll see the result before anything is sent. I answer out loud, stream of consciousness, no structure; it's basically verbal journalling to help cage my monkey brain. Each answer sets work going while I keep walking. When something bigger needs doing, like research plus a full draft, it offers to start it as its own session; I say yes, and it's under way before I'm home. Reading and editing drafts waits for the desk. See [the interview loop](./the-interview-loop.md).

**The desk: one list, one thing at a time.** At my desk I open **Today**: one short page with the day's plan and the top few items in each area, the rest a click away. Everything across every area is sorted into four boxes (important or not, urgent or not), so the important-but-not-yet-urgent work, like a board meeting weeks away, gets its share before it turns into a crisis. A coaching session (I type `/today`, and the chief of staff starts it in a session of its own) puts the most important thing in front of me with everything I need to do it: a near-complete draft, or a clean list of what needs doing. I do it, say so, and the next one comes up. The flow is always *do the thing → return → get the next thing*, never *stare at a list and decide what to do*. See [the daily coach](./the-daily-coach.md).

The shape of the day is deliberate. Mornings belong to the single most important thing for the non-profit I run. From about noon it's management mode: a fundraising hour and a communications hour, mostly checking and sending drafts that were prepared earlier. Later in the day comes the other work (photography, my websites, personal admin), still on the same list, ranked with everything else.

**Quick decisions in one place.** Replies and small decisions are moving onto a single page, like a binder on my desk: who it's about, a recommendation, the choices, and an editable draft. When I press Send there, it sends exactly what's in the box, from my own account. It started with donor thank-yous and is growing one kind of item at a time.

**The work itself.** Each task gets done with whichever capability fits it, and the variety across a day is wide:

- a **paper or analysis**: run the numbers, write the section, with every figure traceable back to the data and every citation [checked against a real source](./the-science-workflow.md) rather than trusted;
- a question worth a few hours: point it at [deep research](./deep-research.md) and get back a cited, cross-checked report instead of a confident guess;
- a piece of writing that matters: a draft, then [an independent critique from a second model](./writing-and-review.md), then a polish;
- a meeting or a talk: [transcribed](./transcription.md) into clean notes with the action items pulled out;
- the routine stuff that still eats a morning: meeting prep, a board pack, a supporter update, a forecast check before a dive, each one a short command that assembles the draft from what's already in the vault.

**The record keeps itself, mostly.** As I work, the sessions write down the decisions and the reasoning and keep the project notes current. A long session saves its state to files before it's shortened, and a session that ends writes a handoff: what was done, what's still open, what the next session should read first. See [the session loop](./the-session-loop.md).

**What I send teaches it.** When I send a reply, the system compares what I sent with what it drafted and learns from my edits, so the next draft is closer to my voice. The same goes for manuscripts: each draft is saved before I edit it, and my edits refine the guide to how I write papers. Sending also ticks off the matching item, so finished work closes itself. See [writing in your voice](./writing-in-your-voice.md).

**Evening.** Nothing to decide. The bigger jobs already started on the morning walk, and the night keeps to routine work that needs no one watching.

## Keeping it honest

A system this size goes wrong in quiet ways, so checking is built in rather than added on:

- **A different model checks the work.** Analyses, manuscripts, formal writing and anything consequential get an independent check from a different model family before they reach me. See [can we trust the machines?](./the-trust-spine.md)
- **One check, one fix, then move on.** I used to let reviews loop until two models agreed, and they mostly turned up very unlikely edge cases. Now it's one independent review, one fix pass, and the work proceeds. A closing re-check stays only for work that runs unattended and changes my notes, calendar or money, for numbers in scientific outputs, and for changes that a lot else depends on.
- **Reports are claims, not proof.** A session saying "done" is where the checking starts: is the file there, does the page show the change, was the number re-counted?
- **I set the limits; the AI makes the technical calls.** Sending, publishing, money, passwords, confidential matters and deleting stay mine. Within those lines, technical decisions are the AI's to make and report. See [staying in control](./staying-in-control.md).

It doesn't all work yet. I've written down the honest version in [what still goes wrong](./what-still-goes-wrong.md).

## Zooming out: the loops

If you squint, the whole thing is a handful of **loops** running on different rhythms, all reading and writing the same vault:

- a **daily work loop** (walk → Today → do → send), the one I live in;
- a **content loop** for things that accumulate toward a deliverable (a paper, a newsletter, a talk) over days or weeks;
- an **intake loop** that pulls new material into the vault and files it;
- a **learning loop**: what I send and how I edit feeds back into the drafts;
- a **maintenance layer** (backups, health checks, the [self-improvement loop](./the-self-improvement-loop.md)) that keeps the system in working order without my attention.

You don't have to know all of them to use the system. The takeaway is that the parts aren't a pile of tricks: they're loops that compound, because each one leaves the shared memory better than it found it.

## Where to start

Not here. You build *up* to this picture; you don't assemble it in a weekend. The path that works:

1. The foundation: [set up the stack](./01-set-up-the-stack.md) (the vault, the editor, the AI).
2. A small [agent structure](./the-agent-fleet.md) from day one (a coordinator and briefs for the specialists your work needs), plus **one** capability you'll use this week.
3. Add the next piece only when you feel the need for it. Daily agent runs, a second model and handing bigger jobs off to run on their own are worth it once you have enough going on that *planning what to do* and *waiting for things to finish* are themselves a cost.

The system earns its keep gradually. Each piece is useful alone; the compounding is the reward for sticking with it.

## Note

This is a description of a pattern, not a blueprint to copy line for line. Your day looks different, your areas are different. Mine happen to be science, conservation, running a small non-profit, and photography; yours won't be. The durable idea is the one every piece shares: *a team of assistants that each leave the shared memory richer, with one manager deciding what reaches you, so the routine work gets out of your way.* Read it for the shape; build the version that fits your life.

---

## Next step

**→ [Set up the stack](./01-set-up-the-stack.md)**: the foundation this all runs on, somewhere to keep your notes and an AI that can read and write them.
