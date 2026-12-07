# bolt.new reddit: what are users actually complaining about, how big should a file get before you export, and can the generated code ship to production? (official line limits and a handoff checklist)

Reddit's argument about Bolt.new splits along project size, not product quality. Builders praise it for prototypes, UI work and fast iteration, then describe error loops, blown context and failed builds once the app grows past a few thousand lines. The rule that settles most of it: export while files are still small, or at the first sign the agent is losing track of your codebase.

Bolt's own documentation puts that threshold at roughly 500 lines per file. Users who have shipped say they push closer to 1,000–1,200 before pulling the ripcord. Both numbers are below where most people export, which is why the complaints cluster where they do.

> **Quick pick:** if you plan to publish anything, start on Pro at $25/month, or about $18/month on yearly billing. The Free plan's 1M monthly tokens are capped at 300K a day, custom domains are locked, and the Supabase integration only works on Pro or Teams. 👉 [See Bolt.new's current plans and token allowances](https://bolt.cello.so/1jCAVtlxjfe)

## What the four plans cost, and which one covers a real project

Bolt sells Free, Pro, Teams and Enterprise. The differences that decide a purchase are token volume, the daily cap, custom domains and the Supabase integration, not the marketing copy.

| Plan | Tokens and core limits | Price | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | 1M tokens/month, 300K/day cap, no rollover, 10MB uploads, up to 3 collaborators, Made in Bolt badge, no custom domain | $0 | Monthly, no card required | [Open Bolt.new's Free plan details](https://bolt.cello.so/1jCAVtlxjfe) |
| Pro | From 10M tokens/month, no daily cap, rollover included, 100MB uploads, custom domains, branding removed, Supabase integration | $25/month, or $18/month billed yearly | Monthly or yearly | [Check Bolt.new's Pro plan and token tiers](https://bolt.cello.so/1jCAVtlxjfe) |
| Teams | From 10M tokens per member, everything in Pro plus central billing, admin controls, SSO, private npm registries | $30 per member/month, $27 on yearly billing | Monthly or yearly | [Compare Bolt.new's Teams seats and admin features](https://bolt.cello.so/1jCAVtlxjfe) |
| Enterprise | Custom token volume, audit logs, dedicated infrastructure, data governance, 24/7 priority support | Custom quote | Annual contract | [Request Bolt.new's Enterprise pricing](https://bolt.cello.so/1jCAVtlxjfe) |

A few limits live below the table and matter more than they look:

- **Rollover.** Paid plans roll unused tokens over; Free does not. Reportedly paid tokens stay valid for two months, so a heavy week followed by a quiet one doesn't waste the spend.
- **Supabase.** Using a Supabase database requires Pro or Teams. Free projects can create databases, but the integration itself is gated.
- **Free hosting.** Published free sites get up to 10 GB of bandwidth and 333,333 requests a month. Go over and the site goes offline until the month resets. There is no way to raise that limit without upgrading.
- **Collaborators.** Free allows three per project. Anyone who edits uses tokens from their own account, on any plan.
- **Model access.** Free doesn't include the newest and best models. That alone changes how well prompts land on complex files.

Yearly billing saves close to 28%. Pro runs $300 on monthly billing versus $216 on yearly, and Teams runs $360 per member versus $324. If you're unsure whether Bolt fits your workflow, pay monthly for one cycle and decide with real token data from your own project.

Bolt also sells larger Pro tiers at $50 and $100 a month with bigger token allotments. Those make sense once you're building most days on a growing app and the per-token price starts to matter more than the headline subscription.

## What Reddit is arguing about, and why the two camps describe different products

The loudest negative thread is from February 2025, titled around Bolt becoming a dumpster fire after cancelling. The author still had over 115 million tokens and reported "complete garbage code output with unterminated lines and loops", black or white screens with no error reported, and constant npm build failures on a five-file project. Others in the same thread added that all app files disappeared leaving only directories, that the Diffs feature was "buggy as hell" and better turned off, and that Diffs sometimes switched itself back on between sessions.

Treat those as individual reports from early 2025, not a current verdict. StackBlitz staff replied in that thread under the account u/StackBlitz, signed Alex, with a direct denial: "I can confirm we absolutely do not treat paid VS free requests any differently," plus a recommendation to use the Locking & Targeting feature when the agent edits the wrong part of a project.

The more useful thread is from June 2026, where a builder describes a working split: Bolt for prompts, iteration, UI and core structure, then Cursor for production, with VS Code plus Claude when more horsepower is needed. The same post lists the post-export order that keeps projects alive: fix security, break up monolithic files, clean up logic and edge cases.

Both accounts are consistent once you look at what a token buys. Bolt spends tokens reading your prompt and syncing project files, so the same instruction costs more as the codebase grows, and the agent has more surface area to get wrong. A five-file project failing in 2025 and a 40-file project slowing down in 2026 are the same curve at different points.

## The handoff rules worth copying

**500 lines, not 1,200.** Bolt's troubleshooting docs advise keeping files under ~500 lines and will prompt you to "Refactor [filename] by splitting it into multiple files" once a file grows. The 1,000–1,200 figure circulating on Reddit is one user's personal pain threshold, and it sits well past the official guidance. Split earlier than you think you need to.

**Export before you're forced to.** Open the project title menu, choose Export, then Download. You get a zip that opens in any editor. Do this at milestones, not once at the end, so a broken session never costs you the working version.

**Clean before export.** Run `npx knip --production --fix --allow-remove-files` in the Bolt terminal to strip unused files. Smaller exports mean less context for whatever tool picks the project up next.

**Reset context between big tasks.** Use `/clear` so a new feature doesn't drag the previous conversation along with it.

**Split frontend and backend.** Bolt's token-efficiency guidance recommends running them as two separate projects connected by an API, then managing both outside Bolt. That structure keeps each project's context small.

**Refactor in the right order after export.** Start with the largest file, not the messiest one. As one user put it: "a 2500-line file costs you on every single prompt even if most of it is irrelevant to what you're fixing." Split by feature rather than by type, since a folder holding every component in one place recreates the same context problem. Do one file per session, test it, commit it, then move to the next.

👉 [Start a Bolt.new project on the plan that fits your build volume](https://bolt.cello.so/1jCAVtlxjfe)

## Security and type checks before anyone else touches the app

API keys sitting in client code, missing rate limiting and absent error handling are the three things to fix first after export. Supabase row-level security is the one that hides longest. In the words of one Reddit user: "It's the thing that looks fine until you have two real users and one can see the other's data." Bolt creates the tables; the policies are usually incomplete. Another user noted that Bolt will flag Supabase security issues before publishing, with the caveat that you shouldn't leave it too long.

Type errors accumulate silently. Bolt won't surface them, so run `npm typecheck` in the terminal on a schedule. One builder reported accumulating hundreds of typecheck errors that had to be cleared before production hardening. A few minutes per session beats a weekend of cleanup.

## When to leave Bolt, and where people go

Move out when refactoring starts costing more tokens than it saves: files creeping past a few hundred lines, the agent re-introducing bugs it already fixed, or formatting breaking on every other prompt. Cursor is the common destination for production-phase refactoring, with VS Code plus Claude for heavier work. Others in the threads moved to Lovable, v0 or Creatr, or drafted code in ChatGPT, Claude or DeepSeek and pasted it back into Bolt to tidy up. Which tool wins depends on how much control you want over files, not on which one demos better.

## FAQ

**Does cancelling change how Bolt responds?**
No, according to StackBlitz's public statement that paid and free requests are handled identically. What changes is your limits: the plan stays active until the end of the billing period with your tokens usable, then the account drops to Free-tier limits. Allocated tokens, including rolled-over ones, are lost at that point.

**Can I get a refund?**
Subscription fees are non-refundable except where local law requires otherwise, and metered AI usage isn't refundable even if you dislike the output. Consumer rights in the EU and UK aren't limited by that clause.

**My file is already 2,000 lines. Is the project ruined?**
No, but every prompt now carries that file. Export it, split the largest file by feature, test, commit, then repeat on the next one.

**Can I ship Bolt's output as-is?**
Not to real users with real data. Keys, row-level security, rate limits and error handling need attention first, and type errors need clearing.

**I'm not a programmer. Can I fix the errors myself?**
Partly. Simple build failures and type errors are fixable with a well-scoped prompt in an external model. Auth policies and payment flows are where non-technical founders should bring someone in.

## The decision rule

Prototype, landing page, internal tool, something to show a client this week: Free gets you started and Pro gets you a custom domain and a real token budget. A published app with logins, user data or payments: build in Bolt, then export around the 500-line mark and finish in a full IDE with the security pass done first.

Two things to confirm before you pay: the current token allowance on the tier you're choosing, and the cancellation terms, since tokens don't survive the end of the billing period and fees don't come back.

👉 [Review Bolt.new's live pricing and pick a plan](https://bolt.cello.so/1jCAVtlxjfe)
