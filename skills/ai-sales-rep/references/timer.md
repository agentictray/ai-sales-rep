# Put it on a timer

With a timer, prep stops being something you have to remember.

Write the ones that fit into `ai-sales-rep/routines/`, one file each. First line: `# 08:00 on weekdays. What to do before the first call`. Then the prompt, ready to paste, with their real names, links and hours. Each prompt must work alone, in a chat that has never seen this one: paste in the facts and the voice it needs, or say which file to open. No connector for it? Say which one it needs, or leave it out.

## The set
Write 3. Tell the owner to turn on one, the one that hurts most, and add the next when it works.

**morning.md**, weekdays before the first call. The long version is [day/today.md](day/today.md)
> Read today's calendar. For each meeting with someone outside the company: who they are, what they bought or asked before (CRM and email), one thing that changed for them this month with a link, and 3 questions worth asking. Then the 3 things to do today, most money first. One page. If you don't know something, say so.

**inbox.md**, every hour in working hours
> Find emails from customers and leads that wait for an answer from me. Draft a reply to each with the facts and the voice below. Start each draft with one line on what's going on. Mark NEEDS YOU on anything about custom prices, contracts, dates or complaints. Save as drafts. Never send.

**new-leads.md**, three times a day
> List new leads since the last run. For each: look at their site, give it 1 of 4 labels (GOOD FIT, FOLLOW UP, SUPPORT, NOT A FIT) with the words that decided it, and a first email under 80 words for the first two. If they fit the self-serve plan, send them there in the draft instead of offering a call. Save as drafts. Never send.

**after-calls.md**, end of the day. The long version is [day/after-a-call.md](day/after-a-call.md)
> Read today's meeting notes. For each: what they need, what we promised, who does what by when. Draft the follow-up email. List every CRM change you'd make, with the sentence that proves it. Change nothing until I say yes.

**pipeline.md**, Friday
> Go through every open deal. Flag it if nothing happened for 14 days, if the close date has passed, or if there's no next step with a date. For each one: the last thing they said, quoted, and one action. Then the 3 deals that moved and the 3 that slipped. Leave a blank line under each for me to write why.

**hand-overs.md**, Friday
> Group this week's hand-over notes by reason. Count each and quote one buyer. Mark it SITE if a page, button or fact would have solved it, PERSON if a human had to. For the top 3 SITE reasons write the exact text to add.

**bot-check.md**, Friday
> Read this week's chats of our AI. List every price, discount, refund, credit, date or guarantee it promised, quoted. Put the ones that aren't in the facts below first. Then every "I've done it" that needs a look, and every line where it sounds like a person. Change nothing.

**call-coach.md**, after a sales call
> Read this transcript against our discovery questions. Three things done well, three to change, each with the quote. Pass or fail on each question. Then one thing to practice next time. Only one.

## Where to set it
- **Claude app**, paid plans: describe the task and how often it should run, or Scheduled, New task, Set up manually. Without a folder it runs in the cloud, with the computer off. With a folder, the computer has to be awake and the desktop app open. Checked on 28 December 2026 in [Claude's docs](https://claude.com/docs/cowork/scheduled-tasks).
- **Another agent**: any tool that runs a prompt on a schedule.

Before the first run: in the connector's settings, set "send email" and every tool that changes a record to always ask. A line in the prompt that says "never send" is a request. That setting is a lock.

Run it by hand for a week, next to doing it yourself. Then turn on the timer.
