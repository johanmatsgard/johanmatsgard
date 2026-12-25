<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png"><img src="assets/banner-light.png" alt="Johan Matsgård. Brand, growth and the AI behind them. Head of Marketing at Elvy, 20 years in growth and brand, 12 as agency co-founder and CEO." width="100%"></picture>

<p align="center"><a href="https://johanmatsgard.com">johanmatsgard.com</a> · <a href="https://www.linkedin.com/in/johanmatsgard/">LinkedIn</a> · <a href="https://github.com/johanmatsgard/vaken">vaken</a></p>

**I lead growth and brand, and I build the AI that scales it.** Today I am Head of Marketing at Elvy in Stockholm, part of its leadership team, where I lead a small team. Since I joined in March, our website conversion rate grew 4.8× (we can't pin that on any single change) and website leads per day grew 15×. Before that, I co-founded Digital Fans and led it as Nordic CEO for twelve years. We combined with NORD DDB to become a group of 300+ people across the four Nordic countries, where I also led growth strategy and digital transformation. Along the way my teams and I have worked with McDonald's, Vattenfall, Klarna, Nordea, SKF, Volkswagen Group, Telenor, Verifone, MTG, ABBA The Museum and many more exciting brands, among them some of the region's award-winning campaigns.

**What I lead.** Brand, growth and demand generation at Elvy: positioning, every acquisition channel, partnerships, and the customer journey from first visit to signed contract. I own the growth numbers on the leadership team.

I direct the AI agents that write the code, and I own the result. Since joining I have shipped three systems: elvyenergy.com, which converts 4.8× better than the old site; Apollo, the AI marketing crew I build for our team; and, on my own time, vaken, a small open-source side pane for Claude Code. I set the plan, agents build, a gate checks every change, and nothing ships without my sign-off.

### Featured

<table>
<tr>
<td width="33%"><a href="#elvyenergycom-a-website-marketing-runs-without-a-developer-queue"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/featured-elvy.webp"><img src="assets/featured-elvy-light.webp" alt="elvyenergy.com: 4.8× the conversion"></picture></a></td>
<td width="33%"><a href="#apollo-a-small-team-with-the-reach-of-a-big-one"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/featured-apollo.webp"><img src="assets/featured-apollo-light.webp" alt="Apollo: a small team with the reach of a big one"></picture></a></td>
<td width="33%"><a href="#vaken-a-small-side-pane-for-claude-code"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/johanmatsgard/vaken/main/docs/pictures/banner-dark.webp"><img src="https://raw.githubusercontent.com/johanmatsgard/vaken/main/docs/pictures/banner-light.webp" alt="vaken: a small side pane for Claude Code"></picture></a></td>
</tr>
</table>

## elvyenergy.com: a website marketing runs without a developer queue

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/elvy-hero.webp"><img src="assets/elvy-hero-light.webp" alt="elvyenergy.com: marketing ships the site itself" width="100%"></picture>

The new site, built on a new design system, went live on 10 July. I have run it end to end since: pages, SEO, conversion, content, tracking, and the links to Apollo and our sales tools.

Every change ships the same way: an agent edits the code, opens a pull request with a preview, and a gate checks it.

- **No CMS.** Every page is code, managed through Claude Code. Marketing moves without waiting in a developer queue.
- **One journey.** Onboarding looks up the house from the address, so visitors start with their own home. The path runs on to the offer and the Elvy app.
- **One gate.** No change merges without lint, types, tests, contrast and a token check. Off-brand styling cannot slip in.
- **Built for campaigns.** Wired to Apollo: a new campaign gets its own landing page fast, tracked from day one.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/uplift-dark.webp"><img src="assets/uplift-light.webp" alt="Conversion rate: 4.8× the old site." width="100%"></picture>

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/elvy-site.webp"><img src="assets/elvy-site-light.webp" alt="Scrolling through elvyenergy.com"></picture><br><b>The site.</b> Swedish and English, with an onboarding flow that looks up your house from your address. <a href="https://www.elvyenergy.com/">Visit it</a></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/elvy-ds.webp"><img src="assets/elvy-ds-light.webp" alt="The Elvy design system: tokens and components"></picture><br><b>The design system.</b> The tokens and components the whole site is built from.</td>
</tr>
</table>

<details>
<summary><b>How the site is built and run</b></summary>
<br>

- **Figma first.** The design system came first, then mockups built from it. Then it became code: tokens for colour, type, spacing, radii and shadows, and components that use only those tokens.
- **Styling is never invented.** All tokens live in one file. A lint rule blocks any value that is not a token, so no person or model can slip in a one-off colour or margin.
- **No CMS.** You ask an AI coding agent for a change and drop in the images. It edits the right file and opens a pull request with a preview link. Nothing goes live on its own.
- **One gate for every change.** Formatting, lint, type check, tests, contrast and document structure, and a check that the generated CSS still matches the tokens.
- **Leads flow straight on.** Each lead from the onboarding flow goes to sales with the house data attached, and quiet leads get a planned follow-up in HubSpot.

Stack: Next.js (App Router), React 19, TypeScript, Tailwind v4, next-intl, React Email, Vercel. [Full write-up](https://github.com/johanmatsgard/elvy-web-case-study)
</details>

## Apollo: a small team with the reach of a big one

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-hero.webp"><img src="assets/apollo-hero-light.webp" alt="A small team. The reach of a big one. The Apollo ship flies from Earth toward the Moon." width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-proof.webp"><img src="assets/apollo-proof-light.webp" alt="Takes the routine, so people spend their time on ideas. Spots things first, better calls, more reach." width="100%"></picture>

**Apollo takes the routine, so a small team can do the work of a big one.**

I build the tools our team needs, and Apollo is the biggest. It spots an angle early and helps us react while a moment still matters. Every ad channel sits next to signed customers, so each call rests on real numbers, and every recommendation gets a verdict. As Elvy grows, the same team covers more ground, so we hire for ideas, not for routine. People keep the ideas, the bold tests and the customers.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-climb.webp"><img src="assets/apollo-climb-light.webp" alt="Every week, more of marketing flies itself. Areas move from Apollo watches, to Apollo drafts, to Apollo runs it." width="100%"></picture>

### 1. It listens

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-act1.webp"><img src="assets/apollo-act1-light.webp" alt="It listens. Spots the angle before anyone else. No customer question waits. Turns every sales call into better marketing. Every meeting ends with a plan." width="100%"></picture>

### 2. It makes and sells

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-act2.webp"><img src="assets/apollo-act2-light.webp" alt="It makes and sells. Makes the ads while the moment is hot. Writes the pages people search for. Keeps every ad channel working, day and night. Follows up every lead at the right moment." width="100%"></picture>

### 3. It tests and learns

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-act3.webp"><img src="assets/apollo-act3-light.webp" alt="It tests and learns. Always has the next test running. Makes the call, then keeps score. One memory for the whole company. Flies the company toward one number." width="100%"></picture>

### 4. The team goes further

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/apollo-act4.webp"><img src="assets/apollo-act4-light.webp" alt="The team goes further. Hours back for the work that matters: Apollo takes the routine; people take the bets. Keeps every week pointed at the goal. Tells leadership the story, every Thursday." width="100%"></picture>

**What comes next: Orbit Workspace.** Apollo began as a way to scale myself, while I was alone in marketing. In September I got colleagues, and I adapted it for the team. To future-proof it, I am now building the next version from the ground up: Orbit Workspace, in parts that can be improved one at a time. [More about it](https://johanmatsgard.com/work/orbit/)

Marketing is the first part of Elvy where we let AI take us this far. We approach every other part of Elvy the same way.

<details>
<summary><b>Under the hood</b></summary>
<br>

- Meta, TikTok, Google and LinkedIn in one view, next to signed customers straight from the company's own data. Nobody types numbers in by hand.
- Channels that count conversions differently are never ranked against each other.
- Every recommendation gets a verdict: implemented, skipped or watching. Nothing is forgotten.
- Built in Claude Code loops (ship, data, brain, adoption) that I orchestrate. Every change is reviewed by hand before it ships.
- The new look: a calm night sky with Earth and the Moon, built to feel like a ship's computer.

Stack: Next.js 16, Supabase (EU), Firestore (company data), Inngest, Anthropic SDK, Vercel. [Full write-up](https://github.com/johanmatsgard/apollo-case-study)
</details>

## vaken: a small side pane for Claude Code

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/johanmatsgard/vaken/main/docs/pictures/film-dark.webp"><img src="https://raw.githubusercontent.com/johanmatsgard/vaken/main/docs/pictures/film-light.webp" alt="An afternoon in fast motion: the pane is folded while four chats work, and opens when one of them needs you" width="100%"></picture>

**Which chat needs you, how full this one is, and how much of your plan is left.** Run many Claude Code sessions and see it at a glance, beside the chat.

- **It only reads and shows.** It never sends a message, never stops a step and never changes a setting.
- **Private by design.** No server, no telemetry and no network requests. It never reads the messages of your chats.
- **Free and open source** (MIT), for macOS and Windows 11.
- **Built by one person**, on my own time, with Claude Code agents that I plan, run and review.

The first vaken did much more: it stopped risky commands and kept copies to undo from. It did too much on its own, so I started again with less.

```
claude plugin marketplace add johanmatsgard/vaken
claude plugin install vaken@vaken
```

[See vaken on GitHub](https://github.com/johanmatsgard/vaken) · [What it reads and stores](https://github.com/johanmatsgard/vaken/blob/main/PRIVACY.md)

vaken is an independent project and isn't affiliated with Anthropic.

## How I work

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/how-i-work.webp"><img src="assets/how-i-work-light.webp" alt="One person. Many agents. One gate. I plan, agents build in parallel across elvyenergy.com, Apollo, vaken and the design loop, a gate checks every change, and I review and ship." width="100%"></picture>

I lead the way I always have: set the goal, make the team's work count, and take away the routine. Today part of that team is AI agents. I split the goal into tasks and run many Claude Code agents side by side. A gate checks every change, and I read each one before it ships. The same method built elvyenergy.com, Apollo and vaken.

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/design-loop.webp"><img src="assets/design-loop-light.webp" alt="A design team that never stops: CONVERT, VOICE and CRAFT loops feed a review card, then I steer or it forks a new idea"></picture><br><b>Design loop.</b> A design team that never stops. Claude Code loops design new screens from the design system, test them against a goal, and fork a fresh idea after two cycles. It is how new pages for the site get designed. <a href="https://github.com/johanmatsgard/design-loop">How it works</a></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/huskartan.webp"><img src="assets/huskartan-light.webp" alt="Huskartan: building, energy and roof data show which kinds of homes gain most, with one PDF report per address"></picture><br><b>Huskartan.</b> Shows which kinds of Swedish homes gain most from a new heating system or solar, from public building, energy and roof data. One PDF report per address. <a href="https://github.com/johanmatsgard/huskartan-case-study">How it works</a></td>
</tr>
</table>

<details>
<summary><b>More on the design loop</b></summary>
<br>

A design system gives you the parts. The loop decides what a page should do with them. It starts from a goal, like getting a customer to book a visit, and designs answers using only parts from the system.

- **CONVERT** gets the key action done. **VOICE** checks copy and numbers. **CRAFT** adds the details that make it feel distinct.
- Each run ends with a review card: what changed, why, and what to try next. I read it and steer.
- After two cycles the version is frozen, and the loop must try a new idea, not a restyle.
- Judged on a phone first. Mock data only.
</details>

**Now testing:** [an AI moderator on 100 Swedish social media comments](https://github.com/johanmatsgard/jev-svenska-triage). The comments are made up, and there is no result yet.

Happy to compare notes on AI in marketing teams. [LinkedIn](https://www.linkedin.com/in/johanmatsgard/)
