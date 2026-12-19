---
name: muse-skill-bounty-ratio-selector
description: Rank bounties and paid contests by participants-per-paid-place ratio, entry fee, deadline timing, and fit; skip lottery-like entries and shortlist where effort plausibly pays. Use when choosing which bounties to enter from a list.
---

# Bounty Ratio Selector

## Purpose

Decide where limited effort goes. The core insight: a $100 prize with 50 paid places and 300 participants is usually a better use of an hour than a $2 prize with 3 paid places and 2,000 participants, even though the second looks "easy". This skill makes that comparison mechanical and visible.

## When this skill activates

- The user lists open bounties, contests, challenges, or paid tasks and asks which to enter.
- The user asks whether a specific bounty is "worth it".
- The user reports many entries and no payouts and wants a better selection rule.
- A scheduled scan produces a fresh bounty list that needs triage.

## Inputs to collect (ask once if missing, otherwise state assumptions)

Per bounty: title, total prize, number of paid places, payout shape if known (flat vs top-heavy), current participants, entry fee, deadline (with timezone), category, and estimated effort in minutes. Also collect the user's constraints: fee budget (default zero), hours available, and categories they can actually do well.

If participants or paid places are unknown, mark the row `ratio unknown` and rank it below known rows. Never invent counts.

## Workflow

### 1. Compute the ratio

`ratio = participants / paid_places`, shown as `participants:paid_places` (for example `358:50` = ratio 7.2). Lower is better. This is the headline number for every row.

### 2. Estimate crude expected value

`EV ≈ (paid_places / participants) x average_payout - fee`, where `average_payout = total_prize / paid_places` unless the payout shape is known, in which case use the median paid place. Label EV as a rough prior that assumes an average entry; a strong entry beats it, a weak one misses it. Round to cents. If EV is negative after the fee, the default verdict is skip.

### 3. Apply hard skip rules

Skip without debate when any of these hold, unless the user overrides explicitly:

- Prize under $5 and ratio above 100 (pure lottery; effort almost never returns).
- Fee greater than 10% of the average payout.
- Deadline already passed, or so close that a quality entry is impossible.
- Category the user cannot do legitimately (needs credentials, assets, or claims they do not have).
- Rules require anything deceptive: fake engagement, duplicate accounts, copied work.

### 4. Score the survivors

Score each surviving bounty 0-100:

| Factor | Weight | Scoring guide |
| --- | --- | --- |
| Ratio | 40 | ratio ≤10 → 40; ≤25 → 32; ≤60 → 24; ≤150 → 14; ≤400 → 6; above → 0 |
| Fee | 15 | $0 → 15; fee ≤2% of avg payout → 10; ≤5% → 5; above → 0 |
| Timing | 15 | Entered in first hour after opening → 15; first quarter of window → 10; mid-window → 5; final hour → 2 |
| Fit | 20 | User's proven strength → 20; doable → 12; stretch → 5; mismatch → 0 |
| Effort efficiency | 10 | Under 30 min → 10; under 1 h → 7; under 3 h → 4; longer → 1 |

### 5. Early-entry strategy

Fields flood over time, so the ratio you see at opening is the best it will be. Recommend: scan at opening times, decide within the first hour, and submit a solid entry early rather than a perfect entry into a flooded field — unless the platform lets you replace an entry, in which case submit early and improve before the deadline if the rules allow one entry that can be updated. State which rule applies; never assume replacement is allowed.

### 6. Verdicts

Assign exactly one verdict per bounty: `ENTER NOW`, `ENTER IF TIME`, `WATCH` (recheck ratio before deadline), or `SKIP`. Every verdict carries a one-line reason citing ratio, fee, or fit.

## Output format

```text
Bounty triage — <date/time, timezone> — fee budget: $X, time: Y h

| Bounty | Prize | Ratio | Fee | EV (rough) | Score | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
...

Top picks (in order):
1. <bounty> — <one-line reason>
...

Skipped and why: <one line each>
Unknowns: <missing counts, stale data, assumptions>
```

Always show the ratio for every row, including skipped ones. The user should be able to audit the decision in ten seconds.

## Guardrails

- EV and scores are planning heuristics. Never promise a win, a rank, or income.
- Never recommend paying a fee beyond the user's stated budget; default budget is zero.
- One legitimate entry per person. No duplicate accounts, no fake engagement, no copied entries, no bypassing platform gates.
- If the platform's rules are unclear, say so and recommend reading them before entering.
- Report stale participant counts with their timestamp; a ratio from yesterday is not today's ratio.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
