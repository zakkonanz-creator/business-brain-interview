# Business Brain Interview

Two prompts that get what's in a business owner's head into Notion, so Claude (and any AI agent you build on it) works from real facts instead of guesses.

- **Prompt 1, Build the brain:** makes an empty "Business Brain" in your Notion: about 30 pages across Company, Owner's Office, Front Desk, Sales, Marketing, Client Success and Billing. Each page has its headings ready, and a `FILL IN` line under each one.
- **Prompt 2, Brain Interview:** Claude reads your brain, your website and your Google listing, checks what it found with you, then interviews you one question at a time and saves every answer to the right pages.

## How it works

1. **Notion is the memory, Claude does the interview.** Claude reads and writes Notion through the Notion connector. Nothing lives in the chat, so you can stop any time and pick up in a new chat.
2. **It looks before it asks.** It reads what's already in the brain, plus any website, Google Business Profile or Drive file you point it to. It shows you what it found, with the source, and saves only what you confirm.
3. **7 big questions first.** Questions like "What do you sell?" and "Walk me through first contact to paying customer" each fill several pages at once. Then it goes page by page for whatever is still open.
4. **One question per turn, counted.** Every question says how many are left ("Question 3 of 7. 4 left after this one."). Say "skip" or "I don't know" and it marks the line `FILL IN (skipped)` and moves on.
5. **Two parts.** Part 1 (Needed now) is what an AI agent needs to answer customers well: offers, prices, policies, FAQs, voice, hand-off rules. Part 2 (Later) is optional: goals, margins, competitors, hiring, decision log.
6. **It never invents anything.** It doesn't guess prices, numbers or rules. It won't overwrite a filled line without asking. It never writes passwords, card numbers or customer details.
7. **It leaves a note.** When you stop, it saves an "Open items" note on the front page. Paste the prompt again next time and it starts where you left off.

## Setup (about 5 minutes)

1. In Claude (claude.ai or the desktop app), connect Notion: **Settings → Connectors → Notion**. Give it access to the page or teamspace where the brain should live.
2. Get the empty brain. Easiest: open the [Business Brain Template](https://snowy-repair-13f.notion.site/Business-Brain-Template-42bb9d16214b818fba7ad3e7ae6daa42), click **Duplicate**, and rename the top page to "Business Brain". Or open a new chat, paste everything inside the box in [`prompts/1-build-the-brain.md`](prompts/1-build-the-brain.md), and send it.
3. Open another new chat, paste [`prompts/2-brain-interview.md`](prompts/2-brain-interview.md), and answer.

## The Notion template

**Fastest way:** open the [Business Brain Template](https://snowy-repair-13f.notion.site/Business-Brain-Template-42bb9d16214b818fba7ad3e7ae6daa42) and click **Duplicate** (top right) to copy it into your Notion. Then rename the top page to "Business Brain".

[`notion-template/`](notion-template/) is the full Business Brain as markdown: 39 pages plus 5 small databases, with every callout, heading and "What goes here" line. [`MANIFEST.md`](notion-template/MANIFEST.md) lists the tree. Use it to see the structure without Notion, or build the full template in your Notion with [`prompts/1b-build-from-template.md`](prompts/1b-build-from-template.md). Prompt 1 builds the same page names in your Notion, so the interview finds everything.

## Tips

- **Talk instead of typing.** Voice mode or dictation gets longer, more honest answers.
- **Have your website ready.** The more Claude can read up front, the fewer questions you'll get.
- **Short sessions are fine.** Say "stop for today" and it saves what's left to do.
- **Ask a teammate.** Whoever runs the front desk often knows how things really get done better than the owner does. Let them answer that section.
- **Check who can see what.** Pages like Numbers That Matter and How We Make Money may need tighter Notion sharing than the rest.

## Make it yours

Page names, questions and headings are plain text in the prompts. Rename a department, add a page or cut a question, but change it in **both** prompts so the names still match.

## License

MIT
