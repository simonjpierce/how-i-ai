# The overnight workhorse

A way to hand off the work that doesn't need you watching — research, first drafts, analysis — so it runs while you sleep and you wake up to results to review, instead of spending your day waiting on the AI.

*This is an advanced pattern, worth reaching for once your core setup is humming and real work is piling up, not something to build on day one. Start with [the simple version](#the-simple-version): routine drafting at night, and bigger work in daytime sessions you can see. The full overnight queue below is there if you want more.*

## The core idea

A lot of useful work doesn't actually need you in the loop while it happens. Pulling together background research, turning a finished analysis into a first-draft section, summarising a stack of documents — these take time but little judgement *during* the doing. There's no reason to spend your daytime attention babysitting them.

So you separate two moments. At the **end of the day**, you decide what's worth running unattended and add it to a queue. Overnight, an autonomous process — the **workhorse** — works through that queue. In the **morning**, you review what it produced. Your day stays for thinking and deciding; the slow, unattended work happens while you're asleep.

The important discipline: the workhorse runs **what's in the queue, and only that.** It never invents its own projects in the night. You fill the queue each evening, and a few trusted automations add to it too — each one a kind of job you've already agreed it may do, such as the small next steps on your projects that need no decision from you.

## The simple version

This is what the maintainer runs, and it's the best place to start.

**At night, routine drafting only.** Pre-agreed jobs that need no one watching, such as thank-yous and replies your records already support. The drafts are waiting for you in the morning.

**In the daytime, the bigger work.** When something would benefit from a substantial piece of preparation (research plus a full draft, a kick-off pack, a build), the morning walk offers to start it. On your yes, the [chief of staff](./the-agent-fleet.md) session starts it as its own linked session, usually the session of the agent that owns that area (see [running many sessions at once](./running-many-sessions-at-once.md)), and the result is linked from the item in the day's plan that it serves. By the time you reach that item at your desk, the hard part is done.

Daytime suits bigger work for two reasons. You can see it while it happens and steer it with a sentence, instead of finding out in the morning that a task drifted at 2am. And a failure shows up the same day, while the context is still fresh.

The rest of this page is the full overnight pattern. The routine drafting, the guardrails, and the supervision apply to the simple version too; the evening review and the queue of larger jobs are optional extras.

## The pieces

- **The evening review** — a short end-of-day pass where you look at the ranked requests for overnight compute and say yes or no to each. This can be a command (`/tonight`) that walks through them one at a time and records each answer with your reason. That record is a log of compute decisions, not tomorrow's plan; the queue entries carry the actual instructions.
- **The queue** — a simple list of tasks for the workhorse, each with enough instruction to be done without you there to answer questions. Some entries are parked on purpose — shaped for a moment you can't hand off yet — so mark those as parked with a reason, or they read as work the runner kept failing to reach and you end up promoting them on a false premise.
- **The workhorse** — the unattended runner. It picks up the queue and works through it; when the queue is empty it stops (or waits for more), rather than freelancing.
- **The morning review** — you read the drafts and results, keep what's good, redirect what isn't.

## How it runs

In the evening you review the day and queue what's worth doing overnight — clearly enough that the task can run without you. The workhorse runs through the night, task by task, and leaves its output in your vault. In the morning you review: the drafts are starting points, not finished work, so you read them with an editor's eye.

Keep two things apart in the evening review. 'Not worth overnight compute tonight' is a different statement from 'leave this alone': a decline just means the runner skips it for now, and only an explicit instruction to keep hands off the work should stop it being touched at all. Likewise, work you've already approved keeps its approval when it carries over unfinished — ask again only when its scope genuinely changes, not because it's a day older. The same holds across the day: if you already answered a request during a morning pass, the evening review reads that record first and doesn't ask again, while a request the morning left undecided carries over into the evening set rather than quietly vanishing. Either way, none of the requests put to you in these reviews joins the queue without your yes.

Don't make the night depend on the evening review having happened, either. If you skip it, a timer should still start the runner late in the evening — unless a supervised session is already running — and let it work through whatever is already queued, then wait for new entries until the morning cutoff. The review decides what *new* work earns compute; it isn't what switches the night on.

One kind of job can be pre-agreed as a standing order instead of being approved night by night: routine drafting, such as thank-yous to donors or replies to messages where your records already support the answer. Each night's run adds these to the queue itself — after any preparation that feeds your morning review, and before larger approved work — and the time budget decides how many get reached; the rest wait for the next night. Each item goes through three steps. A preparation check says whether it is ready to draft at all (held, already answered and out of time are all valid outcomes, not failures). A writer then drafts it after reading your voice guide and your accumulated corrections, and is told never to invent costs, personal connections, commitments or decisions. Finally, a separate finishing step validates the draft and only then moves it from 'pending validation' to 'ready' and leaves it as a note in your vault for you to look over, so a draft that hasn't passed that step never reads as finished. You alone press send.

You can also set the whole night to routine-only, which is what the maintainer runs. One standing switch tells the runner to do just the pre-agreed routine drafting and to hold every other queued entry. While it is on, the evening review has nothing to ask you: it doesn't offer, rank or approve overnight work, and nothing needs launching because the late-evening timer starts the routine night by itself. Anything heavy is started as a daytime session instead, when you can see it, and a useful request is offered to you that way rather than queued. Remove the switch and the fuller pattern above resumes. It suits anyone who wants the safest, most repeatable part of the night to keep running while the larger jobs happen where they can be watched.

Because the tasks have to be self-contained (no one's there to clarify at 2am), writing a good queue entry is a skill in itself — say exactly what you want, where the inputs are, and what "done" looks like. Your AI can help you write them.

When deciding what's safe to queue, hold a task back for what it genuinely needs from you — a decision, a login, something to be sent — not for what it's called. Drafting a spec or running a review is fine overnight once the decisions are settled; a job too big for one run should be split into smaller research-then-draft pieces before it's promoted, rather than refused outright.

Write that "done" as one concrete, checkable sentence, and keep it as a field on the task rather than burying it in the prose. It earns its keep twice: the runner hands it to the worker as an explicit stop condition, and afterwards a separate pass checks the output against it before the task counts as finished. Without it, both the doing and the checking fall back to guessing what you meant — which is how you end up with tasks marked complete and nothing useful behind them.

Give any task whose result you'll need to read or decide on a named place to resurface, too. A report sitting in an output folder isn't finished work if nothing points you at it. So the task says where the result gets flagged for your review and how — a source-linked item in the list you work through each morning, say — and it only counts as complete once that flag exists. A generic end-of-run summary doesn't count as the flag.

Research or audits that might lead to changes in your own setup deserve a stricter shape. Make the task read-only: it may write its report and the review flag and nothing else, it is forbidden to implement or alter the thing it audited, and the findings go through your normal interactive review before anything changes. The overnight run finds and flags; you decide.

Unattended research also needs a convention for claims that something doesn't exist. Any claim that something wasn't found, or that nothing covers a topic, has to name the specific list, atlas or index the worker fetched and read in full — a keyword search that came back empty doesn't count — or carry an explicit 'absence unverified' flag, so you know to check it in the morning rather than trust it.

If you run code builds overnight, be just as careful about landing them. A build that passes its declared tests and the diff review isn't merged by the night itself: it's kept as a held candidate with a pointer in the queue, and a supervised session checks it against the whole test suite in an isolated copy before it goes through your ordinary reviewed commit. A held candidate isn't rebuilt the next night. Work that fails review isn't thrown away either — it's preserved as unreviewed evidence and handed to the task's fallback along with the diagnostics, so the next attempt starts from what went wrong.

The same logic applies to the rails themselves. An unattended job should never be able to loosen the checks that govern it, so treat the guardrail files that gate what your automation may do as off-limits to every overnight worker. Snapshot them before a run and compare afterwards; if anything changed, save a copy of the change with a diff, put the original back, and hold that run with a single alert for your next session. If the snapshot can't be read, or the restore can't be verified, hold rather than guess — and a change you made by hand during the run is saved and restored too, so it surfaces rather than vanishes. A hold stops only the run that caused it; later runs carry on once the files are back as they should be.

Give every unattended run a way to end that doesn't depend on you remembering. An overnight run has a natural edge, so give it a morning cutoff. A run you start during the day has no such edge, and a stuck one will happily keep re-planning for ten hours, burning quota while you assume it finished long ago. A clock is a blunt guard there — it either cuts off a healthy long run or lets a stuck one burn hours — so add a watchdog that watches progress instead: it stops the run when neither a delivery nor any independently verified progress has landed for hours, when the worker has gone silent, when several planning passes in a row earn neither, or when the queue keeps refilling itself. Count verified progress as well as deliveries, because a night that is landing real work shouldn't be mistaken for a stuck one just because nothing has been formally signed off yet. Verify it from outside the worker — for example, that a file the task was declared to change really did change in the shared repository — never on the worker's say-so, and never let it override a reviewer's rejection.

When any guard trips, no new work starts, whatever is in flight is allowed to wrap up cleanly, the queue is checked for anything malformed, and, if a worker started or a dispatch was recorded, a record is written that says why it stopped — even if nothing useful came of it. A run that sat entirely idle, with no worker started and nothing dispatched, writes no record. A record showing nothing delivered tells you the run tried and produced nothing, and a stall record is how you tell a stuck run from a clean finish. After a stall, hold off restarting until the queue has actually changed (or a long timeout passes), so the same stuck run doesn't loop.

Don't leave supervision until the end of the run, either. Nothing wakes a session mid-run on its own, so a stall or a bad queue entry can sit unnoticed until you look. Have a supervisor check in on a fixed rhythm — about every half hour. At each check-in it reads the run's log since the last one, matches anything odd against a list of known failure signatures, and fixes on the spot whatever doesn't need your judgement: repairing a malformed queue entry, returning an item to the queue once whatever blocked it is verifiably resolved, or fixing a defect in the pipeline itself so the next job benefits rather than the next night's. It tells you something only if a thing changed or needs a decision. If you close the session, hand the same checklist to an unattended check-in on a timer, and give the two a simple handshake — a marker the live session refreshes — so the unattended one stands down whenever a session is already supervising and a run is never supervised twice.

Two silent failures are worth designing against, because neither announces itself. A malformed queue entry can be invisible to the runner: it sits in the queue looking perfectly fine and is simply never picked up, so check that a newly-queued task actually registers as runnable before you trust it to the night. And the overnight run should be owned by your machine rather than by the chat session you started it from — a run that is a child of that session dies when the session does, often hours in, with nothing in the logs to say why.

## What this does *not* do

It's not hands-off autonomy you can't see. Everything in the queue has a named source, and everything that comes out lands in tomorrow's plan, so the drafts are waiting for you there — and nothing is ever sent to anyone on your behalf. You don't sign off each item, though: the brake on unattended work is a budget and a ranking, not your time. It also won't do work that needs your judgement *as it happens* (a delicate email, a real analytical decision) — those belong in your day, not the queue. Treat it as a tireless junior that does the legwork and hands you drafts.

## Note

This is a pattern, not a fixed tool. How you trigger the run, where the queue lives, how much you queue, how unattended you let it be — all yours. The durable idea is: *the work that doesn't need you watching shouldn't cost you your attention; hand it off, overnight or in a session beside you, then review.* Paste this to your AI and build the version you'll actually trust.

---

*Want the actual method? [The reference](../reference/the-overnight-workhorse.md) lays out the real, cleaned-up version — the concrete steps, the guardrails, the failure modes — minus the personal specifics. A starting point to adapt, not a drop-in.*
