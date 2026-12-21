# What still goes wrong

An honest list of where the maintainer's system still falls short, as of December 2026, and what each failure has taught. Most guides to working with AI show the parts that work. The parts that don't are often more useful, because they're where your own version will break too.

This is a reflective page rather than a build. If you paste it into Claude Code, use it as a checklist: ask your AI which of these your own setup is likely to hit, and what would catch it early.

## The core idea

The maintainer keeps a short, ranked list of where the system falls short *for him*, written in a sentence or two per item, most damaging first. It isn't a bug tracker. Each line says what he experiences, not which script misbehaved, and the session that looks after the system works down it. The list below is a cleaned-up version of that one. Keeping such a list is itself the lesson: a system that only records its successes drifts quietly away from what it claims to do.

## The failures worth knowing about

**Prepared work that doesn't get finished.** Drafting turned out to be the easy part. Replies get written overnight and then sit unsent, because nothing puts the finished draft in front of the person at the right moment. The gap is the hand-off from "ready" to "done", not the writing. What helped: opening the day's sending with a short "send these first" set, and moving replies onto one page where editing and sending happen in the same place.

**Decisions that fall between surfaces.** A question can sit on one specialist's list and never reach the morning walk or the day's plan, so it waits unseen until it becomes urgent. Every place where work is handed from one part of the system to another is a place it can be dropped. The rule that came from this: a hand-off is finished only when the next step has received the work and used it, and a job that ran but produced nothing counts as broken.

**"Ran successfully" is not "worked".** Most scheduled jobs were checked only for having written a file. A job can write an empty or stale result and still pass, which is how wrong lines reached pages the maintainer reads. Checking what each job *produced*, not whether it ran, is slow to roll out across every job, and it's still partway there. See [knowing when your automations broke](./knowing-when-your-automations-broke.md).

**Questions that aren't worth asking.** Specialists that are encouraged to ask you things will ask too many. A lot of the morning walk's questions turned out to be things the AI could have decided itself, or questions events had already answered. The filter that's now in place: every question must say what work its answer starts and why the AI can't decide it. Whether that's tight enough is still being tested. See [the interview loop](./the-interview-loop.md).

**An offhand remark becomes a rule.** Say something casually on a walk, and a diligent assistant may write it down as standing policy, overriding work you shaped carefully a week earlier. Now a quick remark that clashes with recent, detailed work becomes an option beside that work, or one question, never a sweeping change, and the chief-of-staff session watches for sessions that have turned a passing comment into a rule.

**A manager that turned into a newsreader.** The chief-of-staff session started relaying what every other session had done, so the maintainer got a constant stream of reports instead of the few things that needed him. The fix was a plain rule: a message to him carries only a decision that's his, or a mistake or risk he'd act on; everything else goes in a log he never has to read. See [one session that runs the others](./one-session-that-runs-the-others.md).

**Specialists that don't yet act like staff.** The idea is that each specialist works through its own list during the day. In practice, those daily runs stopped for a couple of weeks without anyone noticing, and nothing yet wakes a specialist when a new email or deadline arrives in its area. Lists also fall behind work done elsewhere: something settled on a walk, or finished by a different session, can leave a specialist's list out of date.

**Supervision is still real work.** The goal is a system that looks after itself. Today, most repairs still come from sessions someone deliberately starts, rather than from the system noticing and fixing things on its own. And some chores remain manual: very long sessions still have to be shortened by hand at the right moment, and finished sessions pile up in the sidebar faster than they're closed.

**A week's allowance doesn't last the week.** With every specialist working, a subscription's weekly usage can run out in a few days. The maintainer now winds work down at a set point in the week and moves to a second account, which is workable but not elegant. See [managing your token budget](./managing-your-token-budget.md).

**Too many places to look.** Each new capability tends to bring a new page to check. The maintainer's own task manager filled up with system-generated to-dos until he stopped using it. Fewer surfaces, with more on each, has been a recurring correction.

## Why keep a list like this

Two reasons. First, it keeps the description honest: the guide's other pages describe how the system is *meant* to work, and this page says where that's not yet true. Second, the list is the system's real to-do list. Ranking repairs by how much they hurt your actual day, rather than by how interesting they are to fix, is what stops the machinery becoming the point.

## Note

Your failures will differ in detail but probably not in kind: hand-offs that drop work, checks that test the wrong thing, assistants that over-ask or over-learn, and supervision that never quite goes away. The durable idea is: *keep a short, ranked, plain-language list of where your system falls short for you, and let it decide what gets fixed next.*
