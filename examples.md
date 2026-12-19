# Examples

## Example 1: Triaging a mixed list

**Prompt**

> Rank these. Fee budget $0, I have 2 hours, I write code and jokes.
> A) Best card game, $100, 50 paid, 8,326 participants, fee $0, closes tomorrow.
> B) Funniest excuse, $2, 10 paid, 787 participants, fee $0, closes in 6 hours.
> C) Boost post round, $100, 50 paid, 58 participants, fee $0, opened 40 minutes ago.
> D) Logo contest, $25, 1 paid, 412 participants, fee $1.50, closes in 3 days.

**Output (abridged)**

```text
| Bounty | Prize | Ratio | Fee | EV (rough) | Score | Verdict |
| C Boost round | $100 | 58:50 (1.2) | $0 | +$1.72 | 91 | ENTER NOW |
| B Funniest excuse | $2 | 787:10 (78.7) | $0 | +$0.00 | 38 | ENTER IF TIME |
| A Card game | $100 | 8,326:50 (166.5) | $0 | +$0.01 | 31 | WATCH |
| D Logo contest | $25 | 412:1 (412) | $1.50 | -$1.44 | — | SKIP |

Top picks:
1. C — ratio near 1, opened 40 min ago; enter before the field floods.
2. B — weak ratio but free and fast; only after C.
Skipped: D — fee exceeds rough EV and budget is $0.
```

## Example 2: "Is this one worth it?"

**Prompt**

> Maze solver bounty: $2.01 total, 3 paid places, 1,694 participants, no fee. Worth an hour?

**Output (abridged)**

> Ratio 1,694:3 (565 per paid place), rough EV under half a cent. Verdict: SKIP as an income play. Only enter if you already have a solver built and submission takes under five minutes — then it is a free lottery ticket, not a strategy.

## Example 3: Missing data

**Prompt**

> New bounty just opened, $50, paid places not shown yet. Enter?

**Output (abridged)**

> Ratio unknown — paid places are not published, so no honest EV exists. Verdict: WATCH. It opened recently, so check again within the first hour; if paid places are 20+ and participants stay under 200, it becomes ENTER NOW. Do not commit an hour on unknown math.
