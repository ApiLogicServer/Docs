---
title: Home Draft
Description: Draft of the genai-logic.com home page, to evolve the structure here before copying it to Google Sites
---

<!--
Draft of the genai-logic.com home page (Google Sites), mocked in mkdocs so the structure can evolve fast.
Audience: IT executives.  Readers have never seen a declarative rule: show before claiming.
Layout mimics the site: text left; on the right, slide 1 of a Google Slides deck (readers can open it full size and click
through).  Each section's "Detail slides" comment lists what the click-through slides must cover.
This page is public: no customer names, no private notes in these comments.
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

## Governance by Architecture.  Not Discipline. {data-toc-label="Gov by Architecture"}

**The missing infrastructure layer for enterprise AI:** we teach AI to turn your requirements into **rules, not code** - spreadsheet-like rules you can read, trust and maintain.

**AI writes the rules. The engine enforces them.**  AI works at design time, with a person reviewing what it wrote; at runtime, the rules engine - not AI - decides, the same way every time.

**[See how it works](#see-how-it-works)** &nbsp;·&nbsp; [Run it live - no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"} &nbsp;·&nbsp; [Install and start](Install-Express.md){:target="_blank" rel="noopener"}

<div class="traction" markdown>
<strong>Proven in production for decades</strong> &nbsp;·&nbsp; <strong>1.3M</strong> downloads &nbsp;·&nbsp; <strong>Fortune 50</strong> live engagement &nbsp;·&nbsp; <strong>Free and open source</strong>
</div>

<br clear="all">

</div>

&nbsp;

## Adoption is universal.  Success is rare. {data-toc-label="Adoption vs. success"}

![AI-generated code: logic bypassed, missed paths, dependency errors, intent](images/home-draft/1b.png){: style="width:400px"; align=right }

**95%** of GenAI pilots deliver no measurable P&L impact (MIT NANDA, 2025).  Developers got faster; delivery didn't.  **Review is the new bottleneck** (PR review time up 91% - [Faros, 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025){:target="_blank" rel="noopener"}).

The gap isn't the models.  It's governance: generated code scatters each requirement across every path that can change the data, so to read it you have to mentally run it - and nothing shows the paths it missed, or the guesses the AI made.

<!-- Detail slides ($1b): Gartner "half abandoned after PoC"; DORA 2025 (throughput up, delivery instability up); the 5 causes
     of stalled pilots and which two we address (Summary deck slide 4); read / trust / prove before deploy. -->

<span class="slide-note">Slide note - deck: $1b AI Creates Demo-ware.  Candidate slide 1: the statistics (Summary deck, slide 3).  [Open the deck](https://docs.google.com/presentation/d/1ZMDSMQl_w1x62GTGmQIpI2Yk2cll7IdbzK4DBZKowOM/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Requirements are too little.  Code is too much.  Rules are just right. {data-toc-label="Rules: just right"}

![Declarative rules versus procedural code - same requirements, two outputs](images/articles/XGR/why-rules.png){: style="width:560px"; align=right }

**Think of a spreadsheet:** a total cell says what it is, and when any input changes, the total follows - nobody writes code to update it.  Rules are **declarative** the same way: they say *what* must be true, not *how*, and the engine keeps it true on every change.

Same AI, same five requirements (at right): as code, it missed two paths - missed by the tests, too.  **The rules had neither bug.**  Asked why, the AI diagnosed itself: *"Business logic is not a coding problem.  It's a dependency graph problem."*

Rules remove the review bottleneck at its source: **40x less to review, test and maintain**.

<!-- Detail slides ($2 Distill Rules): the bug itself (moving an order to another customer left the old balance wrong);
     where rules live (logic/logic_discovery/, plain Python, in git); too little / just right / too much (Summary deck 29-31);
     dependency handling: change one quantity and amount, order total, balance follow, in order. -->

<span class="slide-note">More: [Distill Rules (slides)](https://docs.google.com/presentation/d/1aavZrj2tG9PaJ9GAACWBBQi2AFwJ252LZ8Tk-oduxdE/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## You can't govern paths.  You can only govern commits. {data-toc-label="Govern commits: no bypass"}

![Logic architecture: design time and runtime](images/home-draft/logicarch.png){: style="width:400px"; align=right }

Governance here isn't a review board or a sign-off form: it's **built into the system**, and it runs on every change.  Every change - from an app, an API, an AI agent, a message, even your own custom code - ends in a commit.  The rules run there: **no bypass**.  This is the **missing infrastructure**: the same way a database enforces its schema, the rules enforce your business logic.  It is the **transaction-logic layer** - what must be true on every commit - beside the workflow and decision services you already run.

And no one has to train or police developers to write rules: AI turns requirements into rules **project after project**.  Governance at scale.

Your work is deciding *what* to build; the governance is automatic.  With AI on its own, it's yours to build and police.

<!-- Detail slides (3 Logic Arch): design funnel (any source and format -> context engineering -> rules) and runtime funnel
     (all sources -> commit listener -> engine); deterministic ordering; no bird-dogging developers. -->

<span class="slide-note">Slide note - deck: 3 Logic Arch (the two funnels).  [Open the deck](https://docs.google.com/presentation/d/1BKNllh3O4QmlZ5xlqkEBehAAHfil2dENqeZWwhWZ-4Y/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Executable Requirements: requirements in, governed system out {#see-how-it-works data-toc-label="Executable Requirements"}

![Requirements and the script that builds the system from them](images/integration/demo_eai/create_script.png){: style="width:560px"; align=right }

**The input:** whatever you have - a spec, a conversation, legacy code.  A short script, pasted into your AI assistant, builds the system from it in about 20 minutes - nothing written by hand.  AI writes down the requirements it implemented, for you to check; iterate until it fits.

**The output** is a complete, enterprise-class system - every path governed by the same rules:

* **AI agents (MCP):** agents read and update your data, under the rules.
* **Integration:** messaging (Kafka) and B2B APIs, for enterprise application integration.
* **Admin app, instantly:** try every rule the moment the system is built, and show your stakeholders working software, not slides.
* **Vibe UIs:** for customer-facing screens, use the tools you like, on a governed API.
* **Ready to run:** security, and a standard, scalable container.


<!-- Detail slides - must show:
     * The AI interview (RFI), step by step: the business user's prompt, the AI's question, the answer, then working software
       (images/exec_reqmts/rfi_with_int_bd_rfi.png, rfi_with_int_bd.png).  A key differentiator: keep it prominent.
     * Same tools, same project: the Agents Window (business users) and the IDE (developers) on the same files; the hand-off
       is not a rewrite.  Developers: plain Python, breakpoints, logging, git (images/exec_reqmts/dev-ide-debug.png).
     * The EAI sample (Sample-Basic-EAI.md) step by step; the complete system: JSON:API, MCP, Kafka, Admin App, container. -->

<br clear="all">

---

## From a business idea to production, without a rewrite {data-toc-label="Idea to production"}

![Business users: prompt, interview question, response](images/exec_reqmts/rfi_with_int_bd_rfi.png){: style="width:400px"; align=right }

Business users and IT, on the same tools and the same project:

1. A business user describes a new idea in the Agents Window - what they know.  **The AI interviews them for the rest.**
2. In about 30 minutes: **working software**.  They try it, and iterate.
3. IT takes over **the same project**, in their own IDE - the rules, tests and traceability report already there - and adds integration, security and hardening.
4. To production, governed from the first commit.

<br clear="all">

---

## Proof, not promises: generated governance reports {data-toc-label="Proof: gov reports"}

![The Requirements Traceability Report](images/exec_reqmts/rtr-exec-summary.png){: style="width:560px"; align=right }

Governance that is **visible, measurable and reportable** - generated from the running system, not managed by hand.

**The proof: tests aimed where the bugs are.**  The rules map the dependencies, so the generated tests exercise exactly the changes that ripple - like an item quantity, all the way through to the customer's balance and credit check - which AI test generation on its own can often miss.

Then a **Requirements Traceability Report**: each requirement beside its rules and the evidence they ran.  **A record you can hand an auditor.**

**The guesses are visible:** the AI lists every judgment call it made, for a person to review.

<!-- Detail slides ($8a Gov Rpts): RTR executive summary, ad-libs (AI judgment calls), logic diagrams, ontology/lineage,
     health check. -->

<br clear="all">

---

## Modernization: recover the logic, don't port the code {data-toc-label="Modernization"}

![Legacy to requirements to modernized system](images/articles/Modernization/modernization_overview.svg){: style="width:280px"; align=right }

Your legacy systems hold decades of business logic, buried in code no one wants to touch.  A platform port, or an AI rewrite, leaves it **still buried, in a new stack**.  And the old code rarely met its requirements to begin with.  Port the code, and you **port its gaps**.

Instead, AI **recovers the requirements** from the legacy code, and they are rebuilt as **rules you can read** - the logic finally in plain sight.  Proven on [a real open-source ERP](Tech-Modernization-ERPNext.md){:target="_blank" rel="noopener"} we did not write: credit policy spread across four modules, with no written requirements, came back as requirements traced to rules, **52 test scenarios passing**, and twelve judgment calls listed for review.

<!-- TODO: replace the overview image with a real result (pending a field trial).  No size claim for ERPNext: its credit code is
     well-factored, so LOC vs rules + function code is about even.  Re-run with newer rule types (Rule.state, Rule.required) may shift it. -->

<!-- Detail slides: one process at a time (extract -> requirements package -> build); legacy code read blind to its tests;
     the modernization report (declarative share); cutover alongside the legacy system.  See Modernization-Overview.md. -->

<br clear="all">

---

## Results

![Strategic use cases](images/home-draft/7a.png){: style="width:400px"; align=right }

* **Customs compliance:** a months-long effort missed an **8-figure exposure**.  The governed version, built in a day, caught it.
* **Complex allocation:** <!-- TODO: reconcile: deck says "4 devs / 2 yrs -> 1 day"; Architects Brief says "2 days, after a 2-year effort had failed" --> a 2-year effort, replaced in days.
* **Performance:** 4-minute transactions became 2-second ones, with no code changes.
* **Decades in production:** rules automated **~97%** of the logic in dozens of Versata systems.

<!-- TODO: replace 7a slide 1 (a command table) with a results slide.
     Detail slides ($7a): regulation in, system out (customs surtax, cited as written); modernization (requirements recovered
     from legacy code, ERPNext / Openbravo); 8-figure exposure = cost of ~100 staff. -->

<details markdown>
<summary><b>What partners say</b></summary>

<!-- TODO: paste the four testimonials from the current site, word for word, with headshots. -->

* **Fernando Vazquez Nuñez**, CEO, Strategic Partner - *quote from current site*
* **Mark McLellan**, Director, Partner - *quote from current site*
* **Thomas Peters**, Founder, Imagery Business Systems - *quote from current site*
* **César Quinteiro Rendo**, CTO, Intergal - *quote from current site*

</details>

<span class="slide-note">Slide note - deck: $7a Case Studies  [Open the deck](https://docs.google.com/presentation/d/1WdTWS2U7X-0pSwuOms2qYrbEVJ9EwXPv1xhiibpwwbs/present){:target="_blank" rel="noopener"}</span>

<br clear="all">

---

## Why it's a safe bet {data-toc-label="A safe bet"}

<details markdown>
<summary><b>Safe now:</b> AI works only at design time, and a person reviews it - at runtime, the engine decides.  No hallucinations.</summary>

<div style="float: right; width: 300px; margin: 0 0 1em 1.5em;" markdown>

```mermaid
flowchart TB
    AI["<b>Design time</b><br/>AI writes the rules"] --> REV["A person reviews them"]
    REV --> ENG["<b>Runtime</b><br/>the engine decides:<br/>every commit, no bypass"]
    classDef design fill:#fff8e1,stroke:#b08900
    classDef run fill:#e0f2f1,stroke:#00695c
    class AI,REV design
    class ENG run
```

</div>

**Safe to use now.**  AI at runtime makes live decisions no one can predict.  Here AI works at **design time**, and its work is short enough to check: **a person reviews it before anything runs** - human in the loop once, not on every transaction.

At runtime the engine decides, deterministically.  **No hallucinations at runtime:** the engine doesn't guess (opt in to AI for a judgment call, and AI proposes; the rules decide).  You get AI's speed without betting the business on it.

<br clear="all">

</details>

<details markdown>
<summary><b>Built to last:</b> better AI won't make it obsolete · no lock-in · decades in production</summary>

**Safe as AI improves.**  Better models will write fewer bugs, but **not shorter code**: one rule - *balance is the sum of unshipped orders* - is, as code, a handler for every change that can affect it.  With rules, those handlers are factored out of your system, into the engine.

**Fits what you have.**  On your existing database, with standard Python, containers, APIs and messaging.  Open source: **no lock-in**.

**Proven.**  Decades in production, before AI; **AI made it easy to adopt.**

</details>

<br clear="all">

<details markdown>
<summary><b>Common questions</b>: low code, learning rules, code generation, custom code</summary>

* **Isn't this low code?**  It keeps what low code got right - a model you can read - without the proprietary platform: rules in standard Python, in your IDE and git.
* **Will my developers have to learn rules?**  No: AI writes them.  People only need to read them, like a spreadsheet.
* **Isn't this just code generation?**  No: the rules stay the source.  Change the requirement, and the system follows.
* **What if a rule can't express it?**  Write a Python event: it runs in the same transaction, and the rules still govern what it changes.

[More questions](#) <!-- TODO: link to the site's FAQ page (category, AI security, RETE, 4GL, Versata, LAC, strategic investment) -->

</details>

<!-- Detail slides ($3 Architecture, images/home-draft/3arch.png): transaction vs process vs decision logic (Summary deck slide 5);
     category FAQ (slide 25); RETE case: 4 minutes to 2 seconds; events: the 4 phases, extensibility (new rule types);
     AI agents via MCP, every result audited; vibe decks (Cursor, Vision). -->

<!-- Detail slide (performance: brute force vs. adjustment): native AI's credit logic (samples/modernization/projects/
     demo_eai_native/app/logic.py, the same code as demo_eai_legacy) re-adds totals with SQL SUM on every flush - an item
     change re-reads all the customer's unshipped orders - and prunes nothing (a notes change still recomputes totals and
     reruns the credit check).  Correct, but cost grows with the data.  The engine adjusts each sum by old/new values and
     skips rules whose columns didn't change: the "4 minutes to 2 seconds" class of result.  Show the SUM queries beside
     the one Rule.sum. -->

<!-- Detail: the changes (order added, deleted, shipped, moved to another customer, amount changed), each adjusting rather
     than re-adding; even if the prompt becomes the system of record, governance needs something you can read: rules. -->

---

## Next step

![The whole cycle: requirements from any source become rules you can read and trust, proven by tests and the traceability report, then iterated](images/exec_reqmts/exec-reqmts-verify.png){: style="width:400px"; align=right }

* **Pilot one process, on your own database, in days:** [talk to us](#) <!-- TODO: contact link (form or email) -->.
* **See it in 10 minutes:** [run it live, no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"}, or [install and start](Install-Express.md){:target="_blank" rel="noopener"}.
* **Architects:** [the Architecture Brief](Tech-Architects.md){:target="_blank" rel="noopener"}.  **Developers:** [the Developers Brief](Tech-Developers.md){:target="_blank" rel="noopener"}.

*The whole cycle (at right): read, trust, prove - and maintain, by changing requirements, not code.*

<br clear="all">

[GitHub](https://github.com/ApiLogicServer#readme){:target="_blank" rel="noopener"} · [Documentation](index.md){:target="_blank" rel="noopener"} · [Discord](https://discord.gg/HcGxbBsgRF){:target="_blank" rel="noopener"}
