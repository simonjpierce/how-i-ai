# Staying in control: what if Claude does something I didn't ask for?

How to make sure an AI that can act on your files, email, and documents only does what you've authorised, and how to make its rare mistakes easy to undo.

This page is for reading first, especially if you're nervous about getting started. Further down there's a prompt you can paste into Claude Code to set up the main safeguard for you.

## The core idea

The worry is reasonable. Once you connect Claude to your Google Drive or let it work in a folder on your computer, it can do more than talk: it can move files, send email, and delete things. And there are stories in the media of an AI agent wiping a folder or sending something it shouldn't have.

When you read one of those stories, ask three questions. Were the approval prompts switched off? (In Claude Code the command-line option that does this is literally named `--dangerously-skip-permissions`.) Was "be careful" only a request typed into the chat, rather than a setting? And was there a backup? Those questions explain many of them. Anthropic's own documentation says the skip-everything mode is for "isolated environments like containers, VMs, or dev containers without internet access", in other words a throwaway computer, not your laptop. In everyday use with the safeguards on, the maintainer's experience is that Claude rarely tries anything he hasn't asked for, and when it has, the slips have been small and fixable. The safeguards and backups below are for those rare times.

The one idea that matters most on this page: **there's a difference between asking Claude to be careful and setting up a control that makes it careful.**

- **Asking** means writing "never delete anything without checking with me" in a chat or in your standing-instructions file. Claude reads that and usually honours it. But it's a request, not a lock. A long session can push an early instruction out of the AI's working memory, and a background job may never read the file it's in. Anthropic says the same thing: instructions in your prompt "shape what Claude tries to do, but they don't change" the permission rules.
- **A control** is a setting in the app itself: a permission that says "ask me first" or "never", or a small script (a *hook*) that runs every single time before Claude acts. The app enforces it whatever the AI happens to be thinking. That's what you want for anything you can't take back.

So write your preferences down as well (they shape the AI's judgement), but put the things that must never happen without you into a control.

## The pieces

### If you use the Claude chat app with connectors

Connectors are what let Claude reach Gmail, Google Calendar, Google Drive, and other services. Anthropic's Google connectors are not read-only: according to [Anthropic's help page](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors), they can send, reply to, and forward email; create, update, and delete calendar events; and share, move, and trash Drive files.

**The approval setting in the message box.** The chat app has a setting in the message box that decides how often Claude checks with you ([Anthropic's guide](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)):

- **Manual** (formerly "Ask before acting"): Claude pauses and asks before each action, and you choose Allow or Deny.
- **Auto**: Claude keeps working, and an automated safety check reviews each action and blocks ones it judges unsafe. Anthropic is clear that "the check can miss risky actions" and that "no mode replaces your judgment".
- **Skip** (formerly "Act without asking"): nothing checks Claude's actions. Anthropic says to use it only "when you completely trust every action, connector, file, app, etc. involved in the task." If you're nervous, don't use it.

**Per-tool permissions.** Each connector is a bundle of separate tools: one to search email, one to send it, one to trash a file, and so on. In **Customize > Connectors**, pick a connector and open its **Permissions** tab to set each tool to "Always allow", "Needs approval", "Always ask", or "Blocked", where your plan offers them (some are still rolling out). Set the tools that **send, share, move, or delete** to **Always ask** (Claude is built to ask before each use, in every mode) or **Blocked** (it can't use them at all). Leave the reading and searching tools alone, so Claude stays useful. Two caveats from Anthropic's guide. First, when Claude asks, choose **Allow once**, not "Always allow": clicking "Always allow" on a prompt, even on your phone, switches off the ask setting for that tool, and in Auto mode it also skips the safety check. Second, "Always ask" covers only the tool you set, and Claude may be able to reach the same thing through a different tool, so set the related ones too.

**The Google sign-in screen.** When you connect, Google shows what Claude is asking to reach. [Google's help](https://support.google.com/accounts/answer/14012355) says linked apps "can only access the data and services that you authorize them to". Read that list before you agree. You can see and remove any app's access later at [myaccount.google.com/linkedapps](https://myaccount.google.com/linkedapps) ([how](https://support.google.com/accounts/answer/13533235)). Connect only the services you need, and disconnect the ones you stop using.

### If you use Claude Code (in the terminal or the desktop app's Code tab)

Claude Code works directly on files on your computer, so it has more settings. All of them are in Anthropic's documentation on [permission modes](https://code.claude.com/docs/en/permission-modes), [permission rules](https://code.claude.com/docs/en/permissions), and [hooks](https://code.claude.com/docs/en/hooks-guide).

**Permission modes.** The mode selector under the prompt box (Shift+Tab in the terminal) sets how much Claude does without asking. **Manual** asks before most edits, commands, and network requests. **Accept edits** lets it edit files and run common file commands inside your project folder, including copying, moving, **and deleting**, without asking, but still asks about other things. **Plan** lets it read and propose but not change your files. **Auto** lets it work without routine prompts while a second model reviews each action first and blocks risky ones, such as irreversibly destroying files that existed before the session or sending sensitive data out. Anthropic's documentation says auto mode "reduces permission prompts but does not guarantee safety". **Bypass permissions** (in the terminal, the `--dangerously-skip-permissions` option) runs almost everything without asking and "offers no protection against prompt injection or unintended actions" (prompt injection means hostile instructions hidden in a web page or document Claude reads). In the desktop app it only appears after you turn on a separate setting, or your organisation's policy allows it. Don't use it on a computer that holds anything you care about.

**Permission rules.** You can tell Claude Code to always allow, always ask about, or never run particular kinds of action. In the terminal, type `/permissions` to see and edit them; in the desktop app, where that command isn't available, ask Claude to show you the rules in your settings file and change them for you. A **deny** rule blocks in every mode, including bypass, and an **ask** rule makes Claude Code ask you even in auto mode. One limit to know: a rule about a shell command (for example, "ask before `rm`", the delete command) matches the way the command is usually written, not every possible way of writing it. Anthropic's own wording is that such a rule "isn't a security boundary around the program". Rules catch the ordinary case well; backups catch the rest.

**Hooks.** A hook is a small script that Claude Code runs automatically at a set moment, here just before Claude uses a tool. It can look at what Claude is about to do and say "go ahead", "stop", or "ask the person first". Because it runs every time, it doesn't depend on Claude remembering anything. A hook that says "ask" puts a permission prompt in front of you, and auto mode still shows you that prompt. [When a rule should be code](./when-a-rule-should-be-code.md) explains the wider idea: judgement stays as written instructions, but anything that must happen every time becomes a script.

**The maintainer's own setup** keeps auto mode on for speed and adds controls for what matters most to him. Email can only ever be drafted, never sent: a deny rule and a hook block the send, so anything under his name waits for him to send it himself. Publishing to a live website and permanent deletion go through auto mode's safety check, which blocks them until he has approved that specific step, and a hook shows him what's inside a folder before anything deletes it. You don't need all of that on day one. A deletion guard is the one most people want first, and the one below is stricter than his.

**A worked example: ask before anything is deleted.** Paste this into Claude Code:

> Please set up a safety hook for me. I want a PreToolUse hook in my user-level Claude Code settings, so it applies in every folder, that makes you ask me before anything is deleted or moved to the trash. It should catch shell commands that delete or trash files (such as rm, rmdir, trash, moving files into the Trash, find with -delete, and git clean) and any connector tool whose name contains delete, trash, or remove. Match whole command words, so it doesn't fire on harmless commands that merely contain those letters. When it catches one, it should return the "ask" permission decision with a one-line reason, so I see a prompt I can approve or refuse. If the hook can't check a command, it should play safe for anything that looks like a deletion, use only tools already on my computer, and you should tell me how to switch it off if it ever gets in the way. Then test it: make a throwaway file inside this project folder, try to delete it, and show me the prompt, pointing out the hook's reason in it so I know the prompt came from the hook. Finally, explain in plain words what it catches and what it can't.

Claude will write the script, register it in your settings, and show you the test. In the terminal, type `/hooks` afterwards to see it listed; in the desktop app, ask Claude to show you. Like a rule, it checks the command as written, so it catches the ways Claude normally deletes things rather than every conceivable one. That's why the safety nets below still matter.

### Cheap safety nets that make mistakes recoverable

Safeguards reduce mistakes; recovery makes the remaining ones cheap. Most of these are already switched on.

- **Version history.** Google Docs, Sheets, and Slides keep earlier versions you can restore: open the file and click Last edit at the top right ([Google's help](https://support.google.com/docs/answer/190843)).
- **The trash.** Files moved to the Google Drive trash are deleted forever only after 30 days ([Google's help](https://support.google.com/drive/answer/2375102)). That's one reason to have Claude trash things rather than delete them outright.
- **Backups of your own computer**, such as Time Machine on a Mac, and a history of your notes folder. [An undo button for your vault](./an-undo-button-for-your-vault.md) shows how.
- **Claude Code's rewind.** In the terminal, press Esc twice or type `/rewind` to undo Claude's file edits in a session. It doesn't cover everything: files changed only by shell commands aren't tracked ([Anthropic's checkpointing page](https://code.claude.com/docs/en/checkpointing)), so it won't bring back a file Claude deleted with a command, and nothing on your computer can unsend an email.
- **Start with reading, not acting.** Give Claude jobs that only read (summarise these emails, find that file) until you've seen how it behaves, then widen what it's allowed to do.

## Start here if you're nervous

1. **Keep the approval prompts on.** Use Manual or Auto, never Skip or bypass permissions on your own computer or accounts. (In Claude Code, Accept edits also deletes files without asking, so add the hook below before you use it.) This costs nothing.
2. **Set the risky connector tools to ask first.** In Customize > Connectors, set every tool that sends, shares, moves, or deletes to Always ask (or Blocked), and answer its prompts with Allow once.
3. **Check your safety nets.** Make sure what Claude can touch has a backup, version history, or a trash it goes to first, and start with tasks that only read.
4. **When you move to Claude Code, add the deletion hook** with the prompt above, and read [when a rule should be code](./when-a-rule-should-be-code.md) for the next ones.

## What this does *not* do

None of this makes an AI infallible, and no single setting is a guarantee. Anthropic says as much about its own automated checks. What the layers do is make a mistake unlikely, visible before it happens, and recoverable if it slips through. It also doesn't replace reading what Claude proposes before you click Allow: a prompt you approve without reading is no safeguard. And the settings, names, and menus here change as the apps change, so if something doesn't match what you see, check the linked Anthropic page, which is kept current.

## Note

How tightly you set this up is yours to decide: some people want a prompt for every action for the first month, others run auto mode with a deletion hook from day one. The durable idea is: *asking the AI to be careful shapes what it tries; a setting or a hook decides what it can do. Put the things you can't take back behind a control, and keep a backup for everything else.*
