# Cursor Alternative: Every Option Worth Knowing — Coding Agents, Free Open-Source Editors, and What to Do If You'd Rather Not Code at All

People search "cursor alternative" for two very different reasons, and most articles only answer one of them.

The first group already writes code and wants a different tool: an open-source agent, a terminal workflow, a way to keep using the Claude or ChatGPT plan they already pay for. The second group is quieter but bigger than it looks: they tried Cursor hoping to ship an app, realized they'd still be wrestling with code, and what they actually want is for the app to get built. Both get a real answer here.

One disclosure up front, so you can weigh my advice accordingly: Newly links in this article are affiliate links. They don't change what you pay, and I'd rather tell you when Newly is the wrong pick than earn a commission on a refund.

## What happened to Cursor first

Before picking a replacement, know what you're replacing. On November 30, 2026, the Cursor editor was renamed **Grok Build**, and its individual plans were folded into the X subscription bundle. The old cursor.com/pricing address now redirects to grok.com/pricing. Plan names and prices survived the change as of early December 2026:

| Plan | Price | What you actually get |
| --- | --- | --- |
| Free | $0 | Limited agent and chat requests |
| Plus | $8/mo | Grok Build's own models only — no third-party models, no cloud agents, no API keys |
| Premium | $30/mo | Cloud agents, code hosting integrations, third-party models (Claude, GPT) at API list price |
| Super | $100/mo | Premium features; third-party usage billed separately |
| Ultra | $200/mo | Super features; third-party usage billed separately |
| Teams | From $30/user | Priced per seat at Premium/Super/Ultra levels; no team Plus tier |

That Plus plan is the sticking point for many people: $8 sounds cheap until you realize it locks you to in-house models only. If that's why you're shopping around, you're in good company.

## Coding tools: the short list

Prices below were rechecked against each vendor's own pricing page in November and early December 2026. These vendors change prices often, so click through before you commit.

| Tool | Best for | Runs where | Starting price |
| --- | --- | --- | --- |
| Codex | ChatGPT subscribers who want a terminal agent plus cloud tasks | CLI, IDE extension, cloud | ChatGPT Plus, $20/mo |
| Claude Code | Letting a strong agent drive while you review | Terminal, VS Code, JetBrains, desktop, web, mobile | Claude Pro, $20/mo ($17 billed annually) |
| GitHub Copilot | Staying in the editor you already use | VS Code, Visual Studio, JetBrains, Xcode, Eclipse, CLI, GitHub cloud | Free; Pro $10/mo |
| Devin Desktop (formerly Windsurf) | The closest like-for-like editor swap | Own editor + cloud VMs | Free; Pro $20/mo |
| Zed | A fast open-source editor with no lock-in | Own editor (macOS, Linux, Windows) | Free; Pro $10/mo |
| Kiro | Spec-driven work, AWS teams | IDE, CLI, web, mobile | Free (50 credits); Pro $20/mo |
| Cline | Open-source agent inside VS Code, any model | VS Code extension, CLI, desktop | Free, bring your own key |
| JetBrains AI + Junie | IntelliJ, PyCharm, WebStorm, Rider users | JetBrains IDEs, CLI, CI | Free (3 credits); AI Pro $10/mo |
| Aider | Terminal users who trust git | Terminal | Free, open source |

A few details that matter more than the price column:

**Claude Code** runs only Claude models, and its cloud sessions require your repositories on GitHub. Its VS Code extension even installs inside Cursor itself, which makes it a low-risk first experiment. Max runs $100/month.

**Codex** is the mirror image: OpenAI models only, cloud agent included in ChatGPT Plus at $20 (Free and Go plans don't get the cloud agent), repositories on GitHub or GitLab in beta, Business at $25/user.

**GitHub Copilot** is the least disruptive move — Free includes 2,000 completions a month and Pro is $10. But handing a task to the cloud agent so it opens a pull request starts at Pro, that agent needs GitHub-hosted repos, and Free has no cloud agent at all. If you host on GitLab, Bitbucket or Azure DevOps, look elsewhere.

**Devin Desktop** is what Windsurf became after Cognition renamed it on June 2, 2026. It keeps the VS Code-based editor, adds a Kanban-style command center for local and cloud agents, and — unusually — runs other vendors' agents (Codex, Claude Agent, OpenCode) through the Agent Client Protocol, so you're not locked to one. Pro is $20, Max $200, and Teams is a flat $80/month for up to 100 users.

**Zed** is GPL-3.0 open source, written for raw speed, with multiplayer editing. The Personal plan is $0 with unlimited use of your own API keys or external agents like Claude Agent and Codex; Pro at $10 adds $5 of Zed-hosted tokens and unlimited edit predictions. There's no Zed cloud agent — it's for people who want a fast local editor, not background workers.

**Kiro** is AWS's agent IDE, built around spec-driven development: the agent writes requirements and a task plan before touching code. Free gets 50 credits a month, Pro is $20 for 1,000 credits, and extra credits run $0.04 each.

**JetBrains AI with Junie** is the answer if you live in IntelliJ IDEA, PyCharm, WebStorm or Rider. Junie plans on the model you pick and checks its own work against the IDE's inspections, and it also runs as a CLI and in GitHub Actions and GitLab CI. AI Free gives 3 credits per 30 days, Pro is $10 for 10 credits, Ultimate $30 for 35 — one credit equals $1.

## Free and open-source, properly

**Cline** is the closest thing to the Cursor agent experience inside stock VS Code. It's Apache 2.0, plans before editing, asks your approval before each file change or command, and works with your own Anthropic, OpenAI, Gemini keys or a local model. Free for individuals apart from inference costs; there's an optional paid plan (ClinePass, $9.99/month) if you'd rather not manage keys. Its README also documents a JetBrains plugin — though notably, the JetBrains plugin itself isn't open-sourced.

**Aider** is the terminal veteran. It connects to almost any LLM including local models, and it automatically commits every change to git with sensible messages — which means reviewing and undoing its work is just ordinary git. Install with `python -m pip install aider-install`.

**OpenCode** calls itself the open source AI coding agent and has a genuinely useful split: a read-only "plan" agent for exploring unfamiliar code next to a full-access "build" agent.

**Zed** belongs in this list too if you count "open-source editor you can fork" as the goal.

One warning: **Continue** is no longer worth starting with. Its repository is marked as no longer actively maintained and read-only for all users after a final 2.0.0 release. The code still works, but nobody is fixing it.

## Four terminal agents, one failing test

Sorting through marketing claims is one thing; watching agents work is another. One hands-on comparison from early December 2026 ran Codex CLI, Claude Code, Cline's CLI and Cursor's CLI against the same broken Node repository — a discount divided by 10 instead of 100, so 2 of 4 tests failed before any agent touched it. Same prompt, same repo, four copies.

| Tool | Model | Result | Time |
| --- | --- | --- | --- |
| Codex CLI 0.167.0 | gpt-6-luna (ChatGPT plan) | Fixed — 4 of 4 pass | 26.6 s |
| Claude Code 2.1.331 | default Claude subscription model | Fixed — 4 of 4 pass | 13.5 s |
| Cline CLI 3.0.76 | qwen4:35b running locally | Fixed — 4 of 4 pass | 18.4 s |
| Cursor CLI 2026.12.02 | — | Errored out, tests still failing | 6.3 s |

Three agents quietly fixed the bug and left a clean working tree. Cursor's CLI exited with an error in this particular run. It's one test on one machine, not a verdict — but it does explain why people are trying the alternatives, and it's worth noting that the Cline run used a local model at zero API cost.

## Now the other reason people search this

If you've read this far and none of the tools above sound appealing because none of them *build the app for you*, say so to yourself honestly. A coding agent still assumes you'll read diffs, run commands, and make a hundred small technical decisions. For a developer that's the job. For a founder with an app idea and no codebase, it's a second job.

There's a category of tool for that second group, and it almost never appears in "Cursor alternative" lists because it isn't an editor at all. **Newly** is an AI agent that builds native iOS and Android apps from a chat conversation — you describe what you want, it writes the actual code (conventional React Native and Expo, per independent reviewers, so nothing proprietary traps you), previews it in live simulators, and hands you something you can publish to TestFlight, the App Store and Google Play.

The parts that matter if you're coming from a Cursor mindset:

- **You can see the code.** Every step the agent takes can be expanded to show the file and the diff, there's a code view for developers, and a GitHub integration means you own what was written.
- **You can undo it.** "Restore to here" rolls the project back to any earlier point, which does the job git commits do in a normal workflow.
- **It thinks before it codes.** Build, Plan and Ask modes let you have it map out work first, and you can queue follow-up messages while it's running.
- **Stopping is safe.** Hit stop about ten seconds into a turn and completed work stays saved. Turns cap at three hours, but time it spends waiting on your answers doesn't count against that.
- **The details are handled.** Built-in backend or Supabase, push notifications, RevenueCat subscriptions for monetization, landing pages and domains.

Who it's wrong for: anyone who genuinely enjoys writing code day to day. Newly is not an editor, has no IDE integration, and would frustrate a developer who wants fine-grained control. For that person, everything in the tables above applies.

## What Newly costs — all current plans

Every tier includes the same feature set — the agent, iOS and Android builds, TestFlight, App Store and Google Play publishing, landing pages and domains, human chat support. The only difference is how many credits you get. All plans work out to 4 credits per $1 on monthly billing:

| Plan | Price | Credits per month | Get started |
| --- | --- | --- | --- |
| Apex | $25/mo | 100 | [Start Newly at $25/month](https://newly.app/?ref=li1t) |
| — | $50/mo | 200 | [Newly with 200 credits](https://newly.app/?ref=li1t) |
| — | $100/mo | 400 | [Newly with 400 credits](https://newly.app/?ref=li1t) |
| — | $200/mo | 800 | [Newly with 800 credits](https://newly.app/?ref=li1t) |
| — | $400/mo | 1,600 | [Newly with 1,600 credits](https://newly.app/?ref=li1t) |
| — | $800/mo | 3,200 | [Newly with 3,200 credits](https://newly.app/?ref=li1t) |
| — | $1,600/mo | 6,400 | [Newly's top tier, 6,400 credits](https://newly.app/?ref=li1t) |

Annual billing runs about 20% less — the $25 tier works out to $240 a year — though I'd confirm the exact annual figure on the checkout page for anything above the 200-credit tier before committing.

## The part reviews gloss over: how credits actually burn

This is where you should read carefully, because it's the difference between a pleasant first month and an unpleasant renewal bill.

**There is no free plan.** A new account starts at 0 credits, and you need a positive balance before the agent will build anything. Don't sign up expecting a trial unless a gift credit is explicitly offered.

**Spending is per agent message, and the rate is not fixed.** A quick question might cost a fraction of a credit; a first build of a new app can cost dozens. One hands-on review also found selectable models with different multipliers (ranging from well below 1x to 5x), meaning model choice materially changes your burn rate. Plan on the default agent if you're budgeting.

**Some things are free.** Previews, native builds, TestFlight uploads, and hosting on Newly's backend don't consume credits — the billed part is your conversation with the agent.

**Plan credits expire monthly.** Unused credits at the end of the month are gone; next month's arrive on schedule. This is the single most common source of buyer regret in this category: if you tinker in bursts, a monthly allowance will leak.

**Top-ups exist for bursty usage.** One-time credits run from $5.80 (for $5 of credit) up to $2,900 (for $2,500), cost roughly 16% more per credit than plan credits, last 12 months, and get used after your plan credits. If your usage is unpredictable, a smaller plan plus a top-up often beats a big plan.

**A few practicalities.** Only the organization owner can buy credits or change the plan — project admins get no billing rights. And the things around your app cost extra elsewhere: an Apple Developer account for the App Store, a Play Console account for Google Play, plus any domains or connected services. Those are external purchases, not Newly's.

So who is the $25 entry plan actually right for? Someone validating one app idea, iterating steadily through a month, willing to spend perhaps a few dozen credits on the first build and smaller amounts on refinement. Who should skip it: someone who wants to poke at it for five minutes a month — the expiring credits will eat you alive — and equally, someone who wants pixel-level control over their code, who should pick from the editor tables above instead.

If that description fits you, 👉 [Newly's $25 Apex plan](https://newly.app/?ref=li1t) is the starting point, and you can cancel anytime from the billing menu.

## How to actually choose

Match your situation to the exit:

- **You already pay for ChatGPT or Claude.** Codex or Claude Code, $20/month each, and the subscription you have covers it. No second bill.
- **You want Cursor's workflow but open source.** Cline inside VS Code, or Aider in the terminal if you trust git. Local models work with both.
- **You want another full editor.** Devin Desktop for the closest swap, Zed for speed and open source, Kiro for spec-driven AWS-flavored work.
- **You want to stay exactly where you are.** GitHub Copilot if you're on GitHub, JetBrains AI if you're on IntelliJ-family IDEs.
- **You don't actually want to write code at all.** That's Newly's whole reason for existing, and no editor swap will fix that for you.

One last piece of advice that costs nothing: whatever two tools you shortlist, give them the same small real task on a project you care about, and keep the one whose output you'd rather review. Tables and reviews get you to a shortlist of two. The half hour after that is the part no article can do for you.
