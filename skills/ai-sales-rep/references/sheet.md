# One page per product, for the people who sell

New product, new seller, or everyone tells buyers something different? Print the checked facts as one page.

Step 1 has to be done. Several products? Put `"product": "Chain"` on each fact that belongs to one. A fact with no product goes on every page, and so does one that only mentions a product, like "We don't run payroll. Chain exports a file." Docs instead of a website? Save each one as a page in `site.json` with its file name as the address, and quote from it.

`ai-sales-rep/sheet.json`:

```json
{"products": [{
  "name": "Chain",
  "who": "More than one cafe, up to 5, with up to 100 staff.",
  "pain": "Every cafe has its own file, and nobody sees all of them.",
  "ask": "How do you find out today that one cafe is short of people?",
  "pushback": [{"they": "Does it connect to our till?", "say": "Not today."}],
  "not_yet": ["When it connects to a till. There's no date."]
}]}
```

- **who, pain, ask**: in the buyer's words. The opening question is about their day, not about you.
- **pushback**: the 2 to 4 things buyers really say. The honest answer, also when it's no.
- **not_yet**: what a seller will be tempted to promise. What's in `missing` is added by itself.

```
python3 SKILL_DIR/scripts/ai_sales_rep.py sheet
```

One file per product in `ai-sales-rep/sheets/`, and `sheets.html` to print, one page each. A line with a number no fact has gets left out, and it tells you which. Everything in `missing` and every pair of pages that disagree lands under "Don't say it. Ask a person".

You wrote who, pain and pushback, so the owner reads those before a seller does.

## Practise
Offer it once. One seller, one page, a new chat:

> You're a busy [job title] at [kind of company]. I'm going to sell you [product]. Ask about price, switching and what it can't do. Don't help me. After 8 questions stop, and list every claim I made that isn't on this page, quoted: [paste the page]
