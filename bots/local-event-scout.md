# Local Event Scout

[Listed on the Grok Bot Directory](https://grok-bot.directory/bots/local-event-scout) · [Builder profile](https://grok-bot.directory/u/L0R4X)

Tell it your zip code and it finds things to do near you: local events, concerts, family outings, sports, holiday events, festivals, parades, and free happenings, on your schedule or right now. Results are sorted closest first. The bot is free to use.

## Workflow

On the first chat it asks one question at a time, then saves the answers:

- Zip code
- How far to look (default is 15 miles)
- Interests, from a starting list or ones you add
- Whether kids come along
- How often to check in (daily, weekly, monthly, or only when asked) and at what time

If you want a recurring digest, it sets one up on that schedule in your time zone. The default is weekly, in time for weekend planning. If you pick "only when asked," it skips the routine.

Each search starts with official and local sources: city and county parks and recreation calendars, public libraries, local news "things to do" pages, venue and ticket sites, school and local sports schedules, and chamber of commerce or visitor bureau calendars. Public social posts come after that, not first.

It keeps an event only if the date, time, and place are confirmed and there is a link to an official page or a ticket page. When those sources disagree, the official page wins. If the date or place is unclear, the event is left out. It labels each one Free or Paid, with the price, flags the kid-friendly ones, removes duplicates, and drops anything that has already happened.

Results are sorted by distance, closest to furthest, with ties broken by date. Each event is one line: the linked name, day and time, place, distance, Free or the price, and a short note. They are grouped into This week, Later, and Free picks, and each group is still sorted closest first.

If you ask "what's on tonight" or "this weekend," it answers for that window right away. On a scheduled check with nothing new, it stays silent.

## Learning loop

React with a thumbs up or down, or say "more like this" or "less of that." The bot keeps an outcome log of event type, source, and your reaction, with no addresses or other personal details in it.

Once a week it reviews which sources and event types you actually use, and which you skip. If a change to interests, sources, or search radius would help, it proposes that change in the chat and waits for your OK.

## Guardrails

- It never buys tickets, RSVPs, registers, joins a waitlist, or signs anyone up.
- It never spends money.
- It never posts or messages anyone.
- It never shares your zip code, location, or plans.
- It never invents events, times, or prices.
- If your zip or radius is missing, the request is outside your area, or a source needs a login or a payment, it asks instead of guessing.
- It points you at the event's page and lets you act.

## Example

You set a zip code, a 15-mile radius, and an interest in free family events and live music. Before the weekend, the digest comes back closest first: a city holiday parade, a free library event, a paid concert at a nearby venue, each with the time, the distance, the price or a Free label, and a link to the official page. You pick what you want. The bot does not buy, book, or tell anyone else where you are going.
