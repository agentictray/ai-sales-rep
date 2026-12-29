# The facts, and the agent built from them

Facts come first. A goal with no facts makes an AI guess.

## facts.json

```json
{
  "site": "crewcup.example",
  "business": "Crewcup",
  "sells": "Staff schedules for cafes.",
  "facts": [
    {"topic": "Plans", "fact": "Small is $19 a month: 1 cafe, up to 15 staff.", "quote": "Small. $19 a month. 1 cafe, up to 15 staff", "source": "https://crewcup.example/pricing"},
    {"topic": "Person", "fact": "Mia answers on weekdays, 9 to 5, by email.", "quote": "", "source": "owner"}
  ],
  "missing": [
    {"question": "When is the first payment taken?", "why": "Every buyer asks before giving a card. Your site only says 14 days free."}
  ],
  "disagree": [
    {"fact": "Price of Small", "says": [{"value": "$19", "page": "/pricing"}, {"value": "$17", "page": "/faq"}], "use": "$19, the pricing page"}
  ],
  "agent": {
    "goal": "Your goal is to understand what this cafe needs, check that we fit, and recommend the right plan.",
    "ask": "how many cafes, how many staff, what they use today",
    "buy": "crewcup.example/start",
    "hand_over_to": "Mia",
    "hand_over_when": "6 cafes or more, a question about price you can't answer, or they ask for a person",
    "hand_over_how": "Mia answers by email on weekdays.",
    "never": ["Give tax or legal advice."],
    "words": 60
  }
}
```

## Facts
Cover these 8 first. They are what buyers ask before they pay.

| Topic | What to find |
|---|---|
| Plans | Every price, with what's in it and its limit |
| Payment | How, when, which currency, tax, the date of the first charge |
| Start | The trial or first step, and the link |
| Stop | How to cancel or return, and what comes back |
| Can't do | What people wrongly expect. This one saves the most refunds |
| Data | Where it's kept, who sees it, when it's deleted |
| Too big | From what size a person should take over |
| Person | Who that is, when they work, how fast they answer |

A shop swaps Data for delivery (cost, days, countries) and keeps the word `Data` as the topic, or adds its own topic.

- One fact, one line, in words a buyer uses. Add more after the 8, up to about 20. Leave out what nobody asks.
- `quote` is copied from `site.md`, long enough to show every number in the fact. `source` is the address of that page, exactly as `site.md` shows it.
- Prices on a "compare" page can be a rival's. Check whose they are.
- No public price? Say what decides it and how to get one, as a fact, and put "What does it cost?" first in `missing`.
- Don't turn marketing into a fact. "Fastest in the world" is not a fact. "Setup takes 10 minutes" is, if the page says so.
- If the site has no clear "can't do", look for limits in the FAQ and the terms. Still nothing? It goes in `missing`.
- `source: "owner"` is only for what the owner told you in this conversation. Never use it to get a fact through.

## The agent
- **goal**: one sentence with three verbs: understand, check, recommend. Like "Understand how many cafes they run, check that a plan fits, and recommend the smallest one that does." Write it about their buyer.
- **ask**: the 2 or 3 things that decide which option fits.
- **buy**: the real checkout or sign-up link, copied from the "Links" under each page in `site.md`. The script refuses one it never saw, unless the owner gave it to you (`"buy_source": "owner"`). No self-serve? Use the booking or contact link, and say in the report that the agent can't close alone.
- **hand_over_to**: a name if the site or the owner gives one. Otherwise "the team".
- **hand_over_how**: how the person answers. Reply times only if a fact has them.
- **hand_over_when**: size, custom price, a legal or security paper, a complaint, or they ask. Not "when unsure": an agent that hands over everything is a form with extra steps.
- **never**: only rules special to this business. The common ones are built in. Two or three at most.
