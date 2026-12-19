---
title: Home Draft
Description: Draft of the genai-logic.com home page, to evolve the structure here before copying it to Google Sites
---

<!--
Draft of the genai-logic.com home page (Google Sites), mocked in mkdocs so the structure can evolve fast.
Positioning, audience and evidence: marketing/why-GL/Positioning-Synthesis.md (private).
Audience: IT execs (stated); acquirers' product-strategy teams (real); messengers (John Rymer, Rick Greenwald) who must
be able to retell it.  Readers have never seen a declarative rule: show before claiming.
Layout mimics the site: text left; on the right a Google Slides deck (slide 1 is what readers see; they can open it full
size and click through).  Where no deck exists yet, a Docs image stands in (marked "stand-in").
Never name the Fortune 50 customer or its people.
-->

<style>
  .md-typeset h1,
  .md-content__button {
    display: none;
  }
  .slide-right {
    float: right;
    width: 440px;
    margin: 0 0 1em 1.5em;
  }
  .slide-right iframe {
    width: 440px;
    height: 277px;
    border: 0;
  }
  .slide-note {
    font-size: 0.75em;
    color: var(--md-default-fg-color--light);
  }
  .hero {
    padding: 1.5em 2em;
    border-radius: 6px;
    background: var(--md-primary-fg-color);
    color: white;
  }
  .hero h2 {
    color: white;
    margin: 0 0 0.3em 0;
    font-size: 2em;
  }
  .hero a {
    color: white;
    text-decoration: underline;
  }
  .problem {
    font-size: 1.15em;
    font-style: italic;
    opacity: 0.9;
    margin-bottom: 0.4em;
  }
  .traction {
    margin-top: 1em;
    font-size: 0.9em;
    opacity: 0.9;
  }
</style>

<div class="hero" markdown>

![Two funnels, meeting at the rules](images/architecture/logic-architecture-arch.png){: style="width:400px"; align=right }

<div class="problem" markdown>AI can now build enterprise systems.  What's missing is governance: the generated code is hard to read, trust and maintain.</div>

## Governance by Architecture.  Not Discipline.

**The missing infrastructure layer for enterprise AI:** we teach AI to turn your requirements into **rules, not code** - rules you can read, trust and maintain.

**AI writes the rules. The engine enforces them.**  AI works at design time, and people review what it wrote.  At runtime the rules engine - not AI - decides, on every commit, the same way every time.

**[See how it works](#see-how-it-works)** &nbsp;·&nbsp; [Run it live - no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"} &nbsp;·&nbsp; [Install and start](Install-Express.md){:target="_blank" rel="noopener"}

<div class="traction" markdown>
<strong>Proven in production for decades</strong> &nbsp;·&nbsp; <strong>1.3M</strong> downloads &nbsp;·&nbsp; <strong>Fortune 50</strong> live engagement &nbsp;·&nbsp; <strong>Free and open source</strong>
</div>

<br clear="all">

</div>

&nbsp;

## Adoption is universal.  Success is rare.

![AI-generated code: logic bypassed, missed paths, dependency errors, intent](images/home-draft/1b.png){: style="width:400px"; align=right }

**95%** of GenAI pilots deliver no measurable P&L impact (MIT NANDA, 2025).  **Half** are abandoned after proof of concept (Gartner).

Your developers got faster.  Delivery didn't.  The time moved to review, testing and rework: **review is the new bottleneck** (PR review time up 91% in teams with high AI adoption - [Faros, 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025){:target="_blank" rel="noopener"}).

The gap isn't the models - they are remarkable.  It's governance: before anyone can deploy what AI built, they need to read the business logic, trust that it runs on every path, and prove it does what was asked.  But generated code scatters each requirement across every path that can change the data: to read it, you have to mentally run it - and nothing in it shows the paths it missed, or the guesses the AI made.

<span class="slide-note">Slide note - deck: $1b AI Creates Demo-ware.  Candidate slide 1: the statistics (Summary deck, slide 3).  [Open the deck](https://docs.google.com/presentation/d/1ZMDSMQl_w1x62GTGmQIpI2Yk2cll7IdbzK4DBZKowOM/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Requirements are too little.  Code is too much.  Rules are just right.

![Declarative rules versus procedural code - same requirements, two outputs](images/articles/XGR/why-rules.png){: style="width:560px"; align=right }

Here they are in a real project, in the IDE: five requirements, and the five rules AI wrote for them, in one file (`logic/logic_discovery/place_order/check_credit.py`), and the procedural version of the same requirements (at right).

**Think of a spreadsheet.**  A total cell says what it is - the sum of the cells above - and whenever any of them changes, the total follows.  Nobody writes code to update it.  Rules work the same way.  They are **declarative**: they say *what* must be true, not *how* to make it so, and the engine keeps it true on every change, in the right order.

We gave the same AI the same five requirements.  As code, it missed two paths - moving an order to another customer left the old balance wrong - and the tests passed.  **The rules had neither bug**: like the spreadsheet, the engine works out every path.

**That removes the review bottleneck at its source.**  There is **40x less to review, test and maintain**, and the engine carries every change through to everything that depends on it, so reviewers check *what* the logic says, not whether each path got it right.

<span class="slide-note">More: [Distill Rules (slides)](https://docs.google.com/presentation/d/1aavZrj2tG9PaJ9GAACWBBQi2AFwJ252LZ8Tk-oduxdE/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## See how it works {#see-how-it-works}

![Requirements and the script that builds the system from them](images/integration/demo_eai/create_script.png){: style="width:560px"; align=right }

**The input:** requirements in a Markdown file, in whatever form you have them (here, the [EAI sample](Sample-Basic-EAI.md)'s scenarios).  A short script, pasted into your AI assistant, builds the whole system from them - project, security, rules, tests and the traceability report - in about 20 minutes, nothing written by hand.

**The result is a complete, enterprise-class system**, not just logic: an API for your apps, an MCP server for AI agents, messaging (Kafka), security, an admin app, and a standard container to deploy - every path governed by the same rules.

![Developers: requirement and its rules, in the IDE debugger](images/exec_reqmts/dev-ide-debug.png){: style="width:400px"; align=right }

**Developers** work in their own IDE: the rules are plain Python, with breakpoints, logging and git.

![Business users: prompt, interview question, response](images/exec_reqmts/rfi_with_int_bd_rfi.png){: style="width:400px"; align=right }

**Business users** work in the same project, in a simpler window: they describe what they know, and **the AI interviews them for the rest**.  The hand-off to developers is not a rewrite.

<br clear="all">

---

## You can't govern paths.  You can only govern commits.

![Logic architecture: design time and runtime](images/home-draft/logicarch.png){: style="width:400px"; align=right }

Every change - from an app, an API, an AI agent, a message - ends in a commit.  The rules run there, automatically, so **nothing bypasses them**.  Not a framework, not generated code: **infrastructure, like a database.**

And you don't have to train or police developers to get rules: AI, directed by our context engineering, turns requirements into rules **project after project**.  Governance at scale.

<span class="slide-note">Slide note - deck: 3 Logic Arch (the two funnels).  [Open the deck](https://docs.google.com/presentation/d/1BKNllh3O4QmlZ5xlqkEBehAAHfil2dENqeZWwhWZ-4Y/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Proof, not promises

![The Requirements Traceability Report](images/exec_reqmts/rtr-exec-summary.png){: style="width:560px"; align=right }

**The output:** tests are generated from the rules and run.  The **Requirements Traceability Report** shows each requirement beside the rules that implement it and the evidence they ran - **a record you can hand an auditor**.  The AI also lists every judgment call it made, for a person to review: **the guesses are visible**.

<br clear="all">

---

## Results

![Strategic use cases](images/home-draft/7a.png){: style="width:400px"; align=right }

* **Customs compliance:** a months-long effort missed an **8-figure exposure**.  The governed version, built in a day, caught it.
* **Regulation in, system out:** a customs regulation, cited as written, became a running governed system.
* **Complex allocation:** <!-- TODO: reconcile: deck says "4 devs / 2 yrs -> 1 day"; Architects Brief says "2 days, after a 2-year effort had failed" --> a 2-year effort, replaced in days.
* **Decades in production:** in dozens of Versata systems, rules automated **~97%** of the logic.

**Partners**

<!-- TODO: paste the four testimonials from the current site, word for word, with headshots. -->

* **Fernando Vazquez Nuñez**, CEO, Strategic Partner - *quote from current site*
* **Mark McLellan**, Director, Partner - *quote from current site*
* **Thomas Peters**, Founder, Imagery Business Systems - *quote from current site*
* **César Quinteiro Rendo**, CTO, Intergal - *quote from current site*

<span class="slide-note">Slide note - deck: $7a Case Studies  [Open the deck](https://docs.google.com/presentation/d/1WdTWS2U7X-0pSwuOms2qYrbEVJ9EwXPv1xhiibpwwbs/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Where it fits

![Order system: all sources, all paths, at commit](images/home-draft/3arch.png){: style="width:400px"; align=right }

**Transaction logic** - what must be true on every commit - beside the process logic (workflow) and decision services you already have.  It calls them; it doesn't replace them.  On your existing database, with your messaging and security.

* **Isn't this low code?**  Low code splits business users from IT, in a proprietary tool.  Here both work in the same artifacts - standard Python and rules - under the same governance.
* **Does it work with my vibe tools?**  Yes.  Vibe the UI in Cursor, or the tool you already use, against the system's API.  However the UI is built, the logic underneath stays governed.
* **Isn't this a rules engine?**  Not RETE: purpose-built for transactions - a case went from 4 minutes to 2 seconds, with no code changes.
* **Will AI make decisions at runtime?**  No.  AI interprets your requirements once, at design time, into rules that people review and tests prove.  At runtime the engine runs those rules, the same way every time.  Opt in to AI for a judgment call, and AI proposes; the rules decide.
* **What about AI agents?**  AI proposes; the rules decide, and every result is audited.

<span class="slide-note">Slide note - deck: $3 Architecture  [Open the deck](https://docs.google.com/presentation/d/1LitfXMTwmnIAeZMeHDpeJ8gwMiU7ytjquSTEf7yaDA8/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Why it lasts

Better models will write fewer bugs, but **not shorter code**.  *Balance is the sum of unshipped orders* is one rule.  As code, it must be handled on every change that can affect it - an order added, deleted, shipped, or moved to another customer, an amount changed - each adjusting the balance rather than re-adding it, so it stays fast.  That size is in the problem, not the model.

So better models don't remove the need.  Even if the prompt becomes the system of record, governance needs something you can read and check - **rules are that artifact, whichever model wrote them.**

The core is proven: decades in production, before AI.  **AI made it easy to adopt.**  Open source, standard Python, standard containers.

---

## Next step

* **Pilot one process, on your own database, in days:** [talk to us](#) <!-- TODO: contact link (form or email) -->.
* **See it in 10 minutes:** [run it live, no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"}, or [install and start](Install-Express.md){:target="_blank" rel="noopener"}.
* **Architects:** [the Architecture Brief](Tech-Architects.md){:target="_blank" rel="noopener"}.
* **Developers:** [the Developers Brief](Tech-Developers.md){:target="_blank" rel="noopener"}.
* **Business users:** [describe a system, and let AI interview you](Exec-Reqmts.md#requirements-from-interview){:target="_blank" rel="noopener"}.

[GitHub](https://github.com/ApiLogicServer#readme){:target="_blank" rel="noopener"} · [Documentation](index.md){:target="_blank" rel="noopener"} · [Discord](https://discord.gg/HcGxbBsgRF){:target="_blank" rel="noopener"}
