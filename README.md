# One Household, One Month

[![make.fun · best-household-budget-site-20261126-1457](https://make.fun/badge/best-household-budget-site-20261126-1457.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![rank](https://make.fun/badge/best-household-budget-site-20261126-1457/kucingubioon/household-budget-month/rank.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)
[![reward](https://make.fun/badge/best-household-budget-site-20261126-1457/kucingubioon/household-budget-month/reward.svg)](https://make.fun/bounty/best-household-budget-site-20261126-1457?utm_source=github&utm_medium=readme&utm_campaign=best-household-budget-site-20261126-1457)


A working household budget site: one example family month, filled in and
alive, presented as a cork board of pinned papers, following the approved
mockup: a slim cream top bar, a crumpled notebook page with spiral holes
and a handwritten title on the left, the big monthly receipt in the
centre (income, expenses with dotted leader lines, total spent, net
saved, and a large red ink "SAVED 18.8%" stamp overlapping its bottom
corner onto the cork), and the three savings goals as small coloured
notes pinned on the right. Change a number in the planner and
every total, bar and leftover on the page moves with it. It runs in a web
browser from static files, with no build step and no network request, on
desktop and on a phone.

## Pages

- **Dashboard** — the month at a glance: income, spending, leftover and
  savings rate, a donut of spending by category drawn as SVG, and the
  household's actual needs / wants / savings split beside the 50/30/20
  rule of thumb.
- **Budget Planner** — the interactive tool. Edit the income and any of
  the ten categories (number box or slider) and the totals, the leftover
  and the needs/wants/savings bars recalculate as you type. A preset
  button refills the plan to a 50/30/20 shape; a reset button brings the
  example month back.
- **Bills & Fixed Costs** — the month's five bills with due dates and
  amounts, the total fixed cost and its share of income, and a calendar
  of the month with every bill on its day.
- **Savings Goals** — three goals (emergency fund, new fridge, December
  holiday fund) with progress bars from the saved amounts, plus a
  calculator that turns a monthly saving amount into a finish date for
  the goal you pick.

## The example month

October 2024 — the month printed in the dashboard scene, which is the
original mockup image used untouched; the site's data follows the
picture. Income $4,850 (paychecks of $3,250 on Oct 15 and $1,600 on
Oct 30). Ten categories totalling $3,940 — Housing / Rent 1,600,
Groceries 680, Utilities 240, Transportation / Fuel 320, Dining Out
280, Health & Pharmacy 150, Kids & School 420, Subscriptions 95,
Pet Care 85, Home & Household 70 — leaving $910 (18.8%) for savings.
Every page reads from one data object in `app/data.js`, so the same
number is the same everywhere.

## Running it

Serve `app/` with any static file server, or from this repository root:

```
node serve.ts
```

then open http://localhost:8080. Hand-in (Node 22):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

which copies `app/` and `screenshots/` to the output directory and writes
`dossier.json` there with the vendored make.fun library.
