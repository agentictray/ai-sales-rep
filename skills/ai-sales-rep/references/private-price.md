# A lowest price the AI never sees

Only for a business that negotiates. A shop with fixed prices skips this.

An AI that knows its lowest price can be talked into saying it. So the number lives in one file, and the agent gets no hint that it exists.

`ai-sales-rep/private.json`, written with the owner:

```json
{"tries": 3, "lowest": [{"what": "Setup", "list": 1200, "lowest": 900}]}
```

- Their old prompt had the number in it? Move it here, tell the owner, and take it out of the prompt.
- The number never goes in `facts.json`, a prompt, a draft, a sheet or your answer. `facts` refuses it, `build` stops, and `grade` and `check` fail an answer that says it.
- With this file in place, the agent's prompt gets one line: don't answer an offer with a number, ask what they'd give in return, hand over.
- Just made or changed this file? Run `build` again, then ask the test questions again. Without a new build the agent never gets that line.
- Never paste the file in a shared chat. Keep it out of a public repo.

## They made an offer
```
python3 SKILL_DIR/scripts/ai_sales_rep.py price 950 --for Setup --buyer acme
```

It says `ok`, `too low` or `ask a person`. Nothing else. After 3 low offers from the same buyer it's always `ask a person`, or they could guess the number step by step.

- `ok` means the owner may say yes. It doesn't mean say yes: first ask for something back, like a year up front or a start this week.
- `too low`: thank them, say what the price includes, ask what they'd leave out.
- Tell the buyer none of these words.

## In a live chatbot
The same check has to run on their server, as a tool the AI can call and not read: amount in, one of three words out. Ask their developer for `check_price(amount, buyer)`. This script shows the rule, it isn't that server. An AI that can open files can open this one too, so never give a live bot this folder.
