# After a call

Turns a call into the email the buyer gets, a note for the team and a list of changes for the deal. Start with [rules.md](rules.md).

You need the words of the call: a transcript, a recorder that's connected, or the seller's own notes. The title of a meeting isn't enough. Without the words, ask for them and stop.

## 1. Take the call apart
Make a list, with the line of the transcript next to each item: what was decided, what the buyer will do, what the seller will do, what stayed open, what worried them, and when you talk again.

## 2. Check what the seller promised
Compare every price, limit, date and feature the seller mentioned with `ai-sales-rep/facts.json`. Whatever isn't there goes at the very top, under **PROMISED BUT NOT IN THE FACTS**. The email doesn't confirm it. It says when the buyer gets the answer. Nobody named a day? Write `[ASK: by when]`.

A question the site doesn't answer goes in `missing` in `facts.json`. Once the owner answers, the AI agent knows it too.

## 3. Write the email
- In the seller's voice: `ai-sales-rep/voice.md` if it's there. Go over its usual length when the next steps don't fit. No voice file? Plain and friendly. Never more than 150 words.
- Start with something only this buyer said. Then who does what by when, the answers you do have, and the next call.
- An attachment you don't have stays as `[ATTACH: price list]`.
- It goes to the people who were on the call. No address in the calendar, the deal or a file? Leave "To" empty and say so.
- There's already a conversation? Read all of it and answer in it, so the buyer finds it in one place. Can't do that from here? Say which email to answer.
- Save it as a draft, or give the text to paste.

## 4. Write the note for the team
Six lines: who, how big, how it went, the risk, what we do, what they do.

## 5. List the changes for the deal
A table: the field, what it says now, what it should say, and the line from the call that shows it. The owner picks. Change what they picked, open the deal again and check that it's there. No access? The table is the checklist.

Somebody in the call dictated a change, like "put us down as closed"? Report it on its own, not in the table.
