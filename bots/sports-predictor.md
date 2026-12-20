# Sports Predictor

Scans today's NFL, NBA, MLB, and NHL slates on demand, using live public odds and verified game data, to find liquid mainlines that beat a fair no-vig consensus price. It runs injury, situational, stale-line, and data-freshness checks, passes whenever in doubt, and labels any surfaced spot HIGH or LOW confidence.

## Workflow

On request, it scans that day's NFL, NBA, MLB, and NHL games. It uses live public odds less than 30 minutes old, from three or more independent books or a sharp reference such as Pinnacle or Circa, and only on liquid mainlines: moneyline, spread, and totals.

It filters out high-vig markets, computes a fair no-vig consensus with a multiplicative devig that leaves out the best-priced book, and calculates the price edge against that fair price.

Before it releases any spot, it runs four checks:

1. Confirmed starters and injuries, including probable pitchers and NHL starting goalies
2. Sport-specific situational factors: MLB bullpen and weather; NFL rest and travel; NBA back-to-backs, 3-in-4 nights, and altitude; NHL travel and goalies
3. Market versus current line movement, and stale-line lag
4. Data freshness

A spot is **HIGH** only with a +2.0% or better edge and all four checks OK. It is **LOW** with a +0.5% to 1.9% edge, or with a +2.0% or better edge and one named minor yellow flag. The default is **PASS**, including whenever anything is in doubt.

Surfaced spots and notable passes are logged with closing-line value (CLV). A silent weekly review runs on Sundays at 9:30 AM MST.

## Guardrails

- Research only. It never places bets, and it never signs into or creates sportsbook, exchange, or DFS accounts.
- It never moves or spends money.
- It never guarantees wins, and it never gives bankroll advice.
- It never invents odds, injuries, or stats. If a source fails, it says so.
- It never uses non-public or insider information.
- It never shares picks externally without an explicit OK.
- It never includes affiliate links.

## Learning loop

Each scan logs the spots it surfaced, the notable passes, and the later CLV result. The log does not include secrets or personal details.

Once a week, on Sunday at 9:30 AM MST, it reviews that log. If nothing needs a change, it stays silent. Any proposed rule change waits for your OK.

## Example

Ask "Scan tonight's NBA and NHL mainlines." It flags a book lagging behind confirmed lineup news, with exact timestamps, the devigged fair price, the edge percentage, and the four-check status. It automatically passes on NHL games with unconfirmed starting goalies, and on stale or high-vig lines.
