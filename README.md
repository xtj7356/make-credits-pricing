# make.com credits pricing: what 10,000 credits cost, how one credit gets spent, and whether annual credits roll over

Make charges **$12 a month for 10,000 credits on Core when you pay yearly**, or **$16 month to month**. Pro at the same credit level is $21 yearly or $28 monthly; Teams is $38 or $51. One credit pays for one module action on one item, and a scheduled trigger spends a credit every time it checks for new data, including the checks that come back empty.

That last detail is where most bill surprises start, so the rest of this page covers the full plan table, three worked monthly bills, the point where extra credits stop being cheaper than the next tier up, what happens when the balance hits zero, how AI steps are metered on a second meter, and why the same Core plan shows $9, $11 or $12 depending on where you read it.

> **Most readers should buy Core at 10,000 credits.** It has unlimited active scenarios, schedules down to one minute, and the Make API, which covers personal builds and small team workflows. Pro ($21 yearly) only pays off if you need priority execution during peak hours, custom variables, or full-text log search. Teams ($38 yearly) only pays off when several people share scenarios and you need roles to separate them. Enterprise is quoted per company.
>
> 👉 [See current Core, Pro and Teams pricing on Make](https://www.make.com/en/pricing?pc=mation)

## Every Make plan at 10,000 credits

Prices below are the ones Make's pricing page displays as of late 2026, with annual figures shown per month and billed once a year. Every plan includes unlimited users, so you are paying for credits and features, not seats.

| Plan | Price at 10,000 credits | What it adds | Best for | Buy |
| --- | --- | --- | --- | --- |
| Free | $0, 1,000 credits/mo | Visual builder, 3,500+ apps, routers and filters, 2 active scenarios | Testing one or two automations | [Start on the Free plan](https://www.make.com/en/pricing?pc=mation) |
| Core | **$12/mo yearly, $16 monthly** | Unlimited active scenarios, one-minute scheduling, Make API, higher data transfer | Solo builders and small teams past the Free limits | [See Core at 10,000 credits](https://www.make.com/en/pricing?pc=mation) |
| Pro | **$21/mo yearly, $28 monthly** | Priority execution, custom variables, full-text execution log search | Workflows that queue at peak times or need faster debugging | [Check Pro's yearly credit pool](https://www.make.com/en/pricing?pc=mation) |
| Teams | **$38/mo yearly, $51 monthly** | Team roles and shared scenario templates | Several people building in one organization | [Compare Teams for shared scenarios](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | Custom quote | SSO, audit logs, custom functions, 24/7 support, overage protection | Departments running automation as shared infrastructure | [Ask about Enterprise pricing](https://www.make.com/en/pricing?pc=mation) |

Credit ceilings differ by plan: **Core tops out at 300,000 credits a month, Pro and Teams go to 8,000,000**. The price slider moves in steps, and the per-credit rate falls as the step gets bigger, so a 100,000-credit Core plan costs less per credit than the 10,000 one.

The second table holds the limits you only notice after you hit them.

| Limit | Free | Core | Pro | Teams | Enterprise |
| --- | --- | --- | --- | --- | --- |
| Active scenarios | 2 | Unlimited | Unlimited | Unlimited | Unlimited |
| Shortest schedule | 15 min | 1 min | 1 min | 1 min | 1 min |
| Longest single run | 5 min | 40 min | 40 min | 40 min | 40 min |
| Largest file | 5 MB | 100 MB | 250 MB | 500 MB | 1,000 MB |
| Execution log retention | 7 days | 30 days | 30 days | 30 days | 60 days |
| API calls per minute | None | 60 | 120 | 240 | 1,000 |

Data transfer scales with your credits at **5 GB per 10,000 credits a month** on paid plans, so 100,000 credits come with 50 GB. Free gets 512 MB. Free also cannot buy extra credits, has no Make API and no Make Code App.

One footnote on that first table: the annual figure has read **$11, $20 and $36** on the same slider in some US sessions in October and December 2026, with the monthly prices unchanged. Make appears to be testing or regionalizing the annual display. Confirm the total on the checkout screen before you pay, and treat $12 as the current published number.

## What one credit actually buys

Make replaced “operations” with credits on 27 August 2025 at a 1:1 rate, so older guides that talk about operations describe the same unit under an old name. The billing rule fits in one sentence from Make's own tooltip: each module action in a scenario, like adding a Google Sheet row or fetching Gmail data, counts as one credit.

Four details turn that sentence into a budget.

**Triggers are not free.** A polling trigger spends one credit every time it wakes up, whether or not there is new data. A scenario set to check every 15 minutes burns 96 credits a day, roughly **2,880 a month**, doing nothing. Every minute instead of every 15 pushes that to **43,200 credits a month**, more than the entire 40,000 tier.

**Actions multiply by items.** A trigger that returns 10 rows into a scenario with two action modules costs 1 + (2 × 10) = **21 credits**, not 3. Any iterator over a list multiplies every module after it.

**Some steps cost nothing.** Routers, filters and error handlers are free, which is why filtering before an expensive module saves real money.

**Code and webhooks have their own rates.** Make Code costs **2 credits per second** of run time and is available on paid plans only; Make says most uses finish under a second. An instant webhook trigger costs 1 credit per run that arrives, and unlike polling it never spends credits waiting.

## Three monthly bills worked out

These are arithmetic on the published rules, not measured invoices, and they show how much the trigger type changes the total.

| Workload | Instant triggers | All triggers polling every 15 min |
| --- | --- | --- |
| Small business: 5 scenarios, 750 runs/mo, 2 actions each | 750 × 3 = **2,250 credits** | 14,400 checks + 1,500 actions = **15,900 credits** |
| Team of three: 5 scenarios, 5,000 runs/mo, 3 actions each | 5,000 × 4 = **20,000 credits** | about **29,400 credits** |

The first business fits Core at 10,000 credits either way, but the polling version eats three quarters of the allowance before a single useful action runs. The second needs the 20,000 step at $21 yearly, and would need 40,000 if every trigger polled.

A mixed case makes the same point. Four scenarios covering web-form leads, an invoice inbox checked every 15 minutes, a morning sales summary and an order sync every 5 minutes add up to **14,080 credits a month, of which 11,520 is two schedules checking for new data**. The automations themselves use under a fifth of the plan.

Free's 1,000 credits cover a scenario that checks hourly (720 credits) with about 280 left for actual work. The 15-minute minimum interval Free allows costs 2,880 credits on checks alone, so that schedule does not fit.

## Extra credits or the next tier up

When a month runs over, Make sells extra credits on paid plans in bundles of 1,000 or 10,000 at **25% above your plan's per-credit rate**. On US Core at 10,000 credits that works out to roughly **$1.50 per 1,000 on yearly billing and $2.00 on monthly**. Auto-purchase adds 10,000 at a time by card, capped at your plan's own credit count per cycle, and a failed payment pauses your scenarios. The 25% surcharge only applies to purchases made after 6 November 2025.

Buying extras is not always the cheap fix. The crossover sits at roughly **two thirds of the gap to the next step**, and past that the bigger plan costs less than your plan plus bundles:

- Core 10,000 → 20,000: about **16,000 credits**
- Core 20,000 → 40,000: about **33,000 credits**
- Core 150,000 → 300,000: about **250,000 credits**

At 14,080 credits, Core 10,000 plus five 1,000-credit bundles costs $12 + $7.50 = **$19.50 a month**, still under the $21 you would pay for the 20,000 step. At 17,000 credits it takes seven bundles, $22.50, and the 20,000 step wins. On monthly billing the same 14,080 credits cost $26 in extras against $28 for the bigger step.

One trap sits at the bottom of Core: leave auto-purchase off there. It buys 10,000 credits for about $15 at the yearly rate, while moving from 10,000 to 20,000 costs only $9 more.

## What happens when the credits run out

Scenarios stop. Make's own wording is that your scenarios won't continue to run until credits are added again. Incoming webhooks queue instead of dropping, up to **667 queued runs per 10,000 credits, capped at 10,000**, and polling scenarios pick up from the last successful run once the balance is topped up.

Unused credits expire at the end of the term and do not carry over, and that rule treats annual plans differently depending on which plan you bought:

- **Core yearly billing still resets monthly.** Paying for a year of Core does not give you a 120,000-credit pool; you get 10,000 each month, and extra credits bought along the way expire with that month.
- **Pro, Teams and Enterprise yearly billing form a 12-month pool.** At the 10,000 step that is 120,000 credits to spend across the year, so a heavy January can borrow from a quiet July.
- **Enterprise is the only plan with overage protection**, which keeps scenarios running past the limit instead of stopping them.

If your volume swings by more than a month-to-month margin, the annual pool is the main reason to move from Core to Pro, and it is worth pricing before you commit to a year of Core.

👉 [Compare yearly billing and the 12-month credit pool on Make's pricing page](https://www.make.com/en/pricing?pc=mation)

## AI steps are billed on a second meter

AI modules draw from the same credit balance but are counted twice: once for the operation, once for the tokens.

Connect your own OpenAI or Anthropic key on a paid plan and each operation costs **1 credit**, with the token bill going to the provider directly. Use Make's own AI Provider, available on every plan including Free, and you pay **1 credit per operation plus credits converted from tokens**. On the small model, one credit buys **18,080 input or 2,260 output tokens**; on the large model (GPT-5 mini in Make's example) one credit buys **3,616 input or 452 output tokens**.

Make cut the token side of that arithmetic on 25 August 2026. A step handling 2,000 input and 100 output tokens fell from about 0.6 credits to about **0.16 credits, a 73% drop**. That 0.16 is the token charge only; the per-operation credit still applies on top, and AI Toolkit and AI Agents steps add their own operation credits. AI Web Search and AI Content Extractor price some modules at 2 or 10 credits per operation, so check the module before you build a workflow around it.

Two things to budget for separately. **Maia**, Make's conversational builder, spends from the same pool, and Make's own screenshots show single replies at **140.04 and 160.18 credits**, roughly 17 cents on Core's annual rate. Free accounts get a 30-day Maia trial with 45 messages; the extra 70 free messages described in Make's October 2026 Maia article were a temporary promotion, not a standing allowance. **Make AI Agents** are in open beta, and Make states their pricing may change, so do not lock a year of budget to a beta rate.

👉 [Check how AI credits are priced across Make plans](https://www.make.com/en/pricing?pc=mation)

## Why the same plan reads $9, $11 or $12

Make shows three price lists in US dollars, chosen by where the visitor is. On 30 November 2026 the US list read $12 / $21 / $38 for Core, Pro and Teams at 10,000 credits; Western Europe, Canada and Israel saw **$11 / $20 / $36**; Spain, Italy, Portugal, Poland, the Gulf, Latin America and most of Asia and Africa saw **$9 / $16 / $29**.

That is the whole explanation for the $9 figures scattered across older articles. It is not a discount code, and adding a US country setting to the page address is how some reviewers produce the $12 number from abroad. Annual sessions in the US have also shown $11 for Core, which is the discrepancy noted under the plan table.

If the price you see differs from the one quoted here, the checkout total for your account and country is the one that matters.

## FAQ

**Is 1,000 credits enough on Free?**
For one scenario checking hourly plus a modest amount of real work, yes. A 15-minute schedule costs 2,880 credits a month in checks alone and will not fit. Free also caps you at 2 active scenarios and 5-minute runs.

**Do Make credits roll over?**
No. Unused credits expire at the end of the term. Pro and Teams on annual billing define the term as 12 months, so those plans pool. Core resets every month even when you pay yearly.

**Can I buy extra credits without changing plans?**
Yes on Core, Pro and Teams, in bundles of 1,000 or 10,000 at a 25% premium, manually or through auto-purchase. Free cannot buy extras at all.

**Is Make cheaper than Zapier?**
For short workflows, usually. The same five automations running 750 times a month cost $12 a month on Core billed yearly, against **$39 a month for Zapier Professional** on annual billing. The counting differs, though: Zapier charges per action step and does not bill trigger checks, Make bills both. A workflow built on frequent polling can close that gap quickly, which is why webhooks matter more on Make.

**Who qualifies for the Startup Program?**
New customers with up to $5 million in funding that do not sell automation as a service and have not paid for a Make plan in the previous three months. The benefit is up to **6 months of Teams free, then 50% off any plan for 3 months**. Make's pricing page still shows an older line offering 50% off “Business,” a plan name that does not appear on the plan cards; the Startup Program page is the version to trust.

## Pick by rule, then check the total

- One or two automations, testing the tool: stay on **Free** and watch the credit counter for a week.
- More than 2 active scenarios, schedules faster than 15 minutes, or a need for the Make API: **Core at 10,000 credits**, $12 a month billed yearly.
- Same volume but your scenarios queue at peak hours, or you debug by searching execution logs: **Pro**, which also gives you the 12-month credit pool on annual billing.
- Several people sharing scenarios who need roles and templates: **Teams**.
- Compliance requirements, SSO, audit logs, or a workflow that must not stop at the limit: **Enterprise**.

Before you pay, confirm two things on the checkout screen: the annual total for your country, and whether the billing period is monthly or yearly. Annual billing on Core does not pool credits, so a spiky workload can still run dry in a busy month.

👉 [Open Make's pricing page and pick your credit tier](https://www.make.com/en/pricing?pc=mation)
