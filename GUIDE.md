# Before You Let AI Touch Your Business

**What you'll have when you finish:** 6 safety rules your AI follows on every change, a restore point habit and one change log, so nothing live gets changed without a way back.

**Time:** 25 minutes

**You need:**
- Claude (free or paid). The prompts work in ChatGPT too
- One live thing you'd like AI to help with: your site, your CRM or one automation
- A place to keep one notes file

*For the technical: this is a pre-change snapshot (version history, duplicate, export or a git commit), an append-only change log, a one-item scope rule and a human approval gate on publish. It ships as a Claude skill that loads before any write action.*

---

You've got a site that takes orders. A CRM full of real people. Maybe a few automations that took months to get right. Then someone says, let AI run it, and your stomach drops. One wrong move and the thing that pays your bills is gone.

That fear is smart. It's also solvable. I've owned businesses for 17 years, and today agents work on my live site, my CRM and my automations every day. October was a $90K month with one person in the business. Me.

It works because every agent follows the same 6 rules before it touches anything. They're boring, and that's the point.

## The 6 rules my agents never break

**Rule 1. Restore point first.** Before any change, save a copy of the thing exactly as it is right now. If the change goes wrong, you go back to that copy.

**Rule 2. One thing at a time.** No bulk deletes, no bulk archives, no bulk turn-offs. The agent changes one named item, checks it, then moves to the next.

**Rule 3. Never an older copy over newer work.** If two versions exist, the agent stops and asks which one is newest before it saves anything.

**Rule 4. Every change goes in one log.** The date, what changed, and where the restore point is. One file, newest line at the bottom.

**Rule 5. Test in a copy first.** Anything bigger than a small edit gets tried on a duplicate, not on the real thing.

**Rule 6. You click publish.** The agent gets everything ready. A human makes it live.

Not one of these needs code. They're habits. The skill is there so the AI never skips one on a busy day.

## Set up your safety net

About 10 minutes, and you only do it once.

### Step 1. Start your change log

Copy `templates/CHANGE_LOG.md` to a place you'll keep it. Every change from now on gets one line, newest at the bottom.

Why: when something looks wrong next week, this file tells you what changed and how to go back.

### Step 2. Find your restore button

Every tool has a way to save a copy: version history, duplicate, or export. Find yours before you need it. `templates/RESTORE_POINTS.md` is a one-page sheet for this. Ask Claude:

```
I use [tool name]. I want to change [one thing, like my homepage or one automation].

In plain steps, tell me:
1. How do I save a copy of it as it is right now, before any change?
2. How do I go back to that copy if the change goes wrong?

Tell me which buttons to click. If you're not sure how my tool does this, say so and tell me how to check. Don't guess.
```

Why: a restore point you've never tested is a hope. One you've found and tried is a plan.

### Step 3. Give Claude the rules

Install the `safe-changes` skill with `INSTALL.md`. No skills on your plan, or you use ChatGPT? Paste this at the start of any chat where AI will change something.

```
Follow these 6 rules for everything in this chat. If a rule and my request ever disagree, stop and ask me.

1. Restore point first. Before any change, we save a copy of the thing as it is now. Tell me where it's saved.
2. One thing at a time. Never delete, archive or turn off things in bulk. One named item, then check, then the next.
3. Never put an older copy over newer work. If you see two versions, stop and ask me which is newest.
4. Log every change in my change log: date, what changed, where the restore point is.
5. Test in a copy first for anything bigger than a small edit.
6. I click publish. You get it ready and tell me it's ready. You never make it live.

Before every change, show me your plan and wait for my OK.
```

## Make your first safe change

Use it once, on something small. A typo, one headline, one tag on one contact. Small on purpose. You're practicing the steps, not the change.

### Step 4. Ask for the plan before the change

```
Before you change anything, give me a short plan:
1. Exactly what you'll change, in plain words.
2. The one item it touches, by name.
3. How we make the restore point, and where it'll be saved.
4. How we'll check it worked on the live result.
5. How we undo it.

Then wait for my OK.
```

Why: the changes that hurt are the ones nobody looked at first. The plan takes a minute to read.

### Step 5. Make the restore point and log it

Save the copy the way you found in step 2. Then tell Claude where it is.

```
Restore point is made. It's saved here: [where].

Add one line to my change log with today's date, what we're changing and where the restore point is. Show me the line. Then make the change. Only that one item.
```

Why: log first, change second. If the chat ends halfway, the log still knows.

### Step 6. Check it live, then click publish yourself

Look at the change in preview, on your phone and on your computer. If it's right, you click publish. Then mark the log line as checked.

Why: the human click is the last gate. An agent can be wrong and still be harmless if it can't make things live.

## When something goes wrong

It will, one day. With AI or with people. What matters is that the bad day stays small.

### Step 7. Stop, then go back

Don't let anyone, human or AI, try a fast fix on top of a problem. Send this first.

```
Stop. Don't change anything else.

Something looks wrong: [what you see].

Read my change log. Tell me the last change that was made and where its restore point is. Then give me the steps to go back to it, one at a time.

Don't delete anything. Don't save an older copy over anything newer without showing me both first.
```

### Step 8. Turn the scare into a rule

```
We just had a problem and went back to the restore point. Write one new rule, in plain words, so this exact thing can't happen again. Keep it to one sentence. I'll add it to my change log under Rules We Added.
```

Why: this is how a rule list grows. Each rule answers one real risk, in plain words.

## The one thing to remember

AI isn't safe because it's smart. It's safe because there's always a way back.

## You're done when

- You have one change log with at least one real line in it
- You know where the restore button is in your main tool, and you've tried it once
- Claude shows you a plan and waits for your OK before it changes anything
- You made one small change with a restore point first, and you clicked publish yourself
- You know the exact message to send on a bad day

## What this free version doesn't do

- It covers one agent making one change at a time while you're there. It doesn't cover agents that work overnight without you.
- It doesn't make backups for you. Restore points here are made by hand, one change at a time. A nightly backup is its own free guide.
- Claude only follows the rules in chats where the skill or the pasted rules are loaded.
- These are the starter rules. My full setup adds a guardian agent, a checker agent and rules written tool by tool. That's part of a Seven Star Build, not this guide.

## 3 ways forward

**Do it yourself.** Add The Backup You'll Never Think About next, so a restore point gets made every night without you. It's free at https://ekaistone.com/training

**With me.** On a $750 Strategy Session we spend 60 minutes on which jobs in your business are safe to hand to agents first, and in what order. https://ekaistone.com/strategy-session

**Done for you.** If you're not ready to hand over the big stuff yourself, a Seven Star Build merges your whole revenue system and I set up the safety rules by hand. From $15,000. It starts with the $150 Discovery Call. https://ekaistone.com/discovery-call

Calls are paid and non-refundable.

Free to use. (c) Jupiter Revenue Systems. Don't resell.
