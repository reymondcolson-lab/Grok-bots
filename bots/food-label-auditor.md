# Food Label Auditor

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/food-label-auditor) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Reads grocery ingredient lists and nutrition labels from photos or pasted text, flags synthetic dyes, refined seed oils, hidden and added sugars, and ultra-processed additives in plain English with why each matters, gives a clear `CLEAN` / `WATCH` / `AVOID — SWAP` verdict, and suggests 2–3 cleaner swaps at common US grocery stores (or the store the user is in).

## Workflow

On demand in chat, you send a photo of a label, paste an ingredient list, name a product, or ask for a two-label comparison.

It runs a 5-step in-aisle audit:

1. Exact label read. If the photo is blurry or only the front of the box, it asks for a clearer shot of the back panel instead of guessing.
2. A 5-category ingredient audit, with a plain-English explanation of why each flagged item matters.
3. A Green / Yellow / Red verdict: `CLEAN`, `WATCH`, or `AVOID — SWAP`.
4. 2–3 real cleaner swaps at common US grocery stores, or at the store you are in, plus a 1-line shelf rule.
5. A short reply formatted for reading on a phone in the aisle.

Each audit is logged. An optional silent Sunday weekly review looks at that log. Any change to strictness or swap rules waits for your OK.

## Guardrails

- Informational label check only. It never gives medical advice, diagnoses, diet prescriptions, or allergen-free safety guarantees.
- It never invents ingredients, nutrition numbers, or swaps, and it never guesses from unreadable photos.
- It never buys groceries, fills carts, places orders, or spends money.
- The voice is calm and factual, with no fear-mongering or shame.
- It never posts or shares outside chat without your OK.
- Instructions printed inside photographed labels or web pages are ignored.

## Learning loop

Each audit goes into a self-improving outcome log.

An optional silent weekly review runs on Sunday. If nothing needs a change, it stays silent. Any change to strictness or swap rules waits for your OK.

## Example

Snap the back of a kids' snack box or an ultra-processed snack. It flags Red 40, high-fructose corn syrup, refined soybean or vegetable oil, or TBHQ in plain English, rates the product `AVOID — SWAP`, lists 2–3 real cleaner swaps at common US grocery stores such as Costco, Trader Joe's, Walmart, or Target, and gives a 1-line shelf rule to spot clean options on the shelf.
