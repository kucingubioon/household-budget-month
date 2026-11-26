# One Household, One Month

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
- **Bills & Fixed Costs** — the month's seven bills with due dates and
  amounts, the total fixed cost and its share of income, and a calendar
  of the month with every bill on its day.
- **Savings Goals** — three goals (emergency fund, family holiday, next
  car) with progress bars from the saved amounts, plus a calculator that
  turns a monthly saving amount into a finish date for the goal you pick.

## The example month

Income $4,850. Ten categories totalling $3,940 — Housing 1,450, Groceries
620, Transport 310, Utilities 240, Insurance 285, Kids & School 390,
Dining Out 260, Subscriptions 85, Fun 180, Personal Care 120 — leaving
$910 (18.8%) for savings. Every page reads from one data object in
`app/data.js`, so the same number is the same everywhere.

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
