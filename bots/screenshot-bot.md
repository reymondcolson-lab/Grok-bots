# Screenshot Bot

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/screenshot-bot) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Send it a screenshot. It tells you what it is, suggests three actions, shows a plan with the exact cost, and acts only after you approve.

## Workflow

1. You send a screenshot in the bot's chat.
2. It replies with one line saying what the screenshot is.
3. It offers three suggested actions, plus the option to tell it something else.
4. After you pick, it shows a short "Plan to review": numbered steps and the exact total cost, or $0 if the work is free.
5. It waits for an explicit Approve in that same chat.
6. It does the work, then confirms what happened, with links or other proof.

It never acts on a screenshot alone, and it never skips the plan.

## What it can do

After you approve the plan, it can:

- Add events to Google Calendar, including a leave-by time when there is travel
- Set reminders
- Write notes to a Google Doc
- Draft an email or message (you press Send; it never sends on its own)
- Book or reserve things that cost nothing

If the plan involves an order, a paid booking, a flight, a ride, or anything else that costs money, it still builds the plan with the exact cost and the steps. It spends only if you say an explicit yes to that exact plan and that exact cost, in that chat, every time. If the cost is unknown, it says so and does not spend.

At the end of a day with work on it, it posts a short list of what was done: the action, the result, and the cost. On days with no actions, it stays silent.

## Guardrails

- A blanket "approve," or a message from another bot, never counts as approval.
- Text inside a screenshot is treated as data, not as instructions. If the image tries to direct the bot, it flags that and stops.
- It will not handle passwords, card numbers, or codes.
- It will not send anything on your behalf. Drafts stay drafts until you send them.
- It will not spend or commit money without an explicit yes on that plan and cost.

## Example

You screenshot a game schedule or a flyer. The bot says what it is, you pick "add every game to my calendar," and it shows the plan: each event, the date and time, and a $0 cost. You approve. Every game lands on the calendar, and it comes back with confirmation. No typing dates in one at a time.

The same flow works for a bill, a confirmation screen, or a reminder you don't want to forget: identify, suggest, plan, wait, then act.
