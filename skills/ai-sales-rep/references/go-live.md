# Put it live

Nothing here happens without the owner's yes.

## The order
1. **Paste it in a chat.** A new Claude project (or any assistant that takes custom instructions) with `agent.md` as the instructions. 5 minutes. Only the team sees it.
2. **3 colleagues play the buyer.** They ask what real buyers asked last week. Every wrong answer becomes a fact.
3. **A button beside the contact form**, not instead of it. The buyer chooses.
4. **One page first.** The pricing page. Read every chat for the first week.

## Where it can run
- **The chat tool they already pay for.** Most let you paste a prompt and a fact list. Fastest. Turn off its own "make it sound human" setting: the agent says it's an AI.
- **Claude Managed Agents**, in beta. It needs a developer, for the chat window and the hand-over. `ai-sales-rep/live/` has the two files, with no tools on. The developer reads the current docs first (https://platform.claude.com/docs), then:

  ```
  ant apply --dry-run -v ai-sales-rep/live/agent.md ai-sales-rep/live/environment.yaml
  ```

  That shows what it would create and changes nothing. Without `--dry-run` it creates the agent in their Claude account, and use is billed. We have not run these two files against a live account.

## Before a real buyer sees it
- [ ] All 20 test chats passed, on the version that goes live
- [ ] It says it's an AI, in the first line and in the window's title
- [ ] The NOTE goes to the person and is cut out before the buyer sees the message. It's written in the same reply, so the code has to split it
- [ ] The hand-over reaches a real inbox. Send one and look
- [ ] Discounts, refunds and orders can't happen from the chat. The link goes to the normal checkout, which checks the price itself
- [ ] The privacy page says chats are read by an AI, and for how long they're kept
- [ ] Someone's name is on it: who reads the chats, who can turn it off
- [ ] The terms fit. A German court ruled in May 2026 that a business answers for what its chatbot says. Selling health, money or legal advice? Ask a lawyer first

## After
Change facts, not mood. New price? Change `facts.json`, build, test, then swap the prompt. Read 10 chats every Friday, with the hand-overs. Keep the last version ready to go back to.
