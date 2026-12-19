# Muse Skill: Bounty Ratio Selector

**Tier: High** — a decision skill, not a text generator. It forces arithmetic before effort: every bounty is scored on participants-per-paid-place, entry fee, deadline pressure, and fit, so work goes to contests that can plausibly pay instead of lotteries dressed up as tasks.

## When to use it

- You face a list of open bounties, contests, or paid tasks and limited hours.
- Small prizes attract thousands of entries and you keep entering them anyway.
- Entry fees quietly eat the expected value of otherwise good entries.
- You want an enter / skip / watch verdict with the numbers shown, not a vibe.

## What it does

1. Computes the core ratio: `participants / paid_places` for each bounty.
2. Estimates a crude expected value: `(paid_places / participants) x average_payout - fee`, labelled as a rough prior, never a promise.
3. Applies hard skip rules (for example: tiny prize, ratio above a set ceiling, fee above a set share of the prize).
4. Rewards early entry: bounties in their first hour, before the field floods, get a timing bonus in the ranking.
5. Returns a ranked shortlist with one clear verdict per bounty and the reason in one line.

## Install as a Muse skill

Copy this folder into your Muse skills directory, keeping the folder name:

```text
~/workspace/custom-skills/muse-skill-bounty-ratio-selector/
  SKILL.md
  README.md
  examples.md
  LICENSE
```

Muse reads `SKILL.md` frontmatter (`name` + `description`) to decide when the skill activates. No scripts, no dependencies, no network calls — it is instructions plus rubrics only.

## Use

Paste or describe the bounty list with, per bounty: prize, paid places, current participants, entry fee, deadline, and category. Then ask:

> Rank these bounties. Skip the lotteries, show the ratio and fee math, and tell me which three deserve my next two hours.

See `examples.md` for worked prompts and outputs.

## Guardrails

- Expected value is a planning heuristic, not a forecast of winning or income.
- Never recommends spending a fee the user has not approved.
- Never suggests multiple accounts, fake entries, or any rule evasion; one legitimate entry per person, per the platform rules.
- If participant counts are missing or stale, it says so and downgrades confidence instead of inventing numbers.

## License

MIT, copyright 2026 Alkhasyyatulloh. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
