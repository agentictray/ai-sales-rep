# Hand over with a note, then fix the reason

Whoever takes over should know what the buyer needs and what they've already been told, so nobody asks twice.

## The note
```
WHY YOU: 9 cafes. Our plans stop at 5
THEY NEED: Schedules for 9 cafes, about 140 staff, before 1 February
TODAY: Excel, one file per cafe
I TOLD THEM: You answer by email on weekdays. No price, no date
I DON'T KNOW: Who decides
START WITH: "Sam, what has to work on 1 February?"
```

"I told them" is the line people skip and the one that matters most: the person must not contradict the AI in the first email.

Where it goes: the CRM, an email to the person, or a Slack channel. The buyer hears one sentence: who will write, and on which days if a fact says so. Never a promised time.

## Every Friday
Add one line per hand-over to `ai-sales-rep/handovers.csv`:

```
date,why,kind,quote,fix
2026-12-28,Wanted to pay by invoice,site,"Can I get an invoice instead?",Add "Pay by invoice" at checkout
2026-12-28,More than 5 cafes,person,"We have 9 cafes",
```

- `why`: the same words each time for the same reason, or it can't be counted.
- `kind`: `site` if a page, a button or a fact would have solved it. `person` if a human really had to.
- `fix`: the exact text or button to add. Not "improve the pricing page".

```
python3 SKILL_DIR/scripts/ai_sales_rep.py handovers
```

Fix the top `site` reason that week. If the fix is a fact, add it, build and test. Watch the share of chats that need a person, not only the count: more buyers means more hand-overs.

Leave the `person` ones alone. Big deals are why the person is there.
