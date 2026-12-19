---
title: Home Draft
Description: Draft of the genai-logic.com home page, to evolve the structure here before copying it to Google Sites
---

<!--
Draft of the genai-logic.com home page (Google Sites), mocked in mkdocs so the structure can evolve fast.
Layout mimics the site: text on the left; on the right, a Google Slides deck (slide 1 is what readers see;
they can open it full size, and click through slides 2-n for detail).  Decks are embedded with /embed;
where a deck does not exist yet, a Docs image stands in (marked "stand-in").
Structure: hook, problem, show a rule, use cases by problem, proof, what falls out for free, partners, next step by role.
Not a published page: it is listed only under Personal in the nav.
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
    margin-top: 0;
  }
  .hero a {
    color: white;
    text-decoration: underline;
  }
</style>

<div class="hero" markdown>

## Executable Requirements: AI builds the system from your requirements, as rules you can read - with proof they run.

AI writes code fast, but you can't govern it: the guesses are hidden, the code is too long to read, and testing is the new bottleneck.  GenAI-Logic turns requirements - from a business idea, regulations, or legacy code - into **spreadsheet-like rules (not code)**, enforced on every commit, inside a **known enterprise architecture** (API, messaging, security).

**[Run it - live, no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"}** &nbsp;·&nbsp; [Install and start](Install-Express.md){:target="_blank" rel="noopener"} &nbsp;·&nbsp; Free and open source

</div>

<div class="slide-right" markdown>

![Requirements become rules you can read and trust, verified by tests, traced in the report](images/exec_reqmts/exec-reqmts-verify.png)

<span class="slide-note">Stand-in: the cycle diagram.  Candidate for a hero deck's slide 1.</span>

</div>

&nbsp;

**The whole cycle, in one picture:** requirements become rules that developers and business users can **read**, and **trust**, because the engine enforces them on every commit.  Tests generated from the rules exercise every change path, and the Requirements Traceability Report is the **proof**, for auditors and stakeholders.  Then **iterate**: change a requirement, and the cycle runs again.

<br clear="all">

---

## AI delivers.  One thing was missing: governance.

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1ZMDSMQl_w1x62GTGmQIpI2Yk2cll7IdbzK4DBZKowOM/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $1b AI Creates Demo-ware</span>

</div>

AI can turn intent into working software - database, API, app.  Deploying it is another matter:

1. **Path bypass:** a new agent, endpoint or developer does not inherit the rules.
2. **Not auditable:** translated into procedural code, five rules become ~200 lines.
3. **Not correct:** the code passes on the happy path and misses change paths.  In the [Stack Overflow 2025 survey](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/){:target="_blank" rel="noopener"}, 66% of developers named code that is *"almost right, but not quite"* as their top AI frustration.
4. **Not scalable:** at 500 rules - a modest enterprise system - missed dependencies are inevitable.

This is not a prompt problem.  It is a structural limitation.

<br clear="all">

---

## Rules, not code

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1aavZrj2tG9PaJ9GAACWBBQi2AFwJ252LZ8Tk-oduxdE/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $2 Distill Rules.  Candidate slide 1: the A/B picture (images/articles/XGR/why-rules.png).</span>

</div>

**The A/B test:** the same AI, the same five requirements (check credit).  As rules: 5 lines.  As procedural code: about 220 - with two bugs the tests missed.  Moving an order to another customer left the old customer's balance wrong; changing an item's product kept the old price.

**The rules had neither bug.**  Rules are spreadsheet-like: declared once, and the engine works out every change path - invoked automatically on every commit (no bypass), ordered by their dependencies, and chained across tables.  As the AI itself put it: *"Business logic is not a coding problem.  It's a dependency graph problem."*

Proven in production for decades (Wang PACE, Versata), and [not RETE](FAQ-RETE.md){:target="_blank" rel="noopener"}: purpose-built for transactions.  [How it works](https://www.genai-logic.com/product/logic-architecture){:target="_blank" rel="noopener"}.

<br clear="all">

---

## Which problem are you solving?

Rules apply to any transactional system.

### New initiatives: working software in minutes, and keep it

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1LitfXMTwmnIAeZMeHDpeJ8gwMiU7ytjquSTEf7yaDA8/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $3 Architecture ("Create Systems With a Prompt")</span>

</div>

Requirements come from a business idea, a backlog item, or an **AI interview** with a business user.  In minutes there is **working software** - logic, test data and screens - to try with real transactions.  It is not a throw-away prototype: developers open the same project in their IDE and continue it.  **Not a rewrite.**

[Budget Allocation](Sample_Allo_Dept_GL_readme.md){:target="_blank" rel="noopener"}: complex allocation logic, delivered in 2 days, after a 2-year effort had failed.

<br clear="all">

### Modernization: recover the logic, don't port the code

<div class="slide-right" markdown>

![Legacy to requirements to modernized system](images/articles/Modernization/modernization_overview.svg)

<span class="slide-note">Stand-in: no deck yet.</span>

</div>

A platform port, or an AI rewrite, leaves the business logic still buried, in a new stack.  Instead, AI **recovers the requirements** from the legacy code, and GenAI-Logic rebuilds them as rules you can read and maintain - with the AI's judgment calls listed for review.

Run on [a real open-source ERP](Tech-Modernization-ERPNext.md){:target="_blank" rel="noopener"} we did not write.  [Modernization overview](Modernization-Overview.md){:target="_blank" rel="noopener"}.

<br clear="all">

### Regulated systems: prove compliance

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1WdTWS2U7X-0pSwuOms2qYrbEVJ9EwXPv1xhiibpwwbs/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $7a Case Studies</span>

</div>

Requirements come from your compliance specs, or AI reads the regulations directly.

* **[Customs CLVS](Customs-clvs-readme.md){:target="_blank" rel="noopener"}:** a months-long team effort, rebuilt as a governed system in a day - which caught an 8-figure compliance exposure.
* **[Customs Surtax](Customs-readme-surtax.md){:target="_blank" rel="noopener"}:** a Canadian customs regulation, cited as written, compiled into a running governed system.

<br clear="all">

---

## Governance you can prove, not just assert

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1XMRxfIBKab6YvjVS8sI5t4ojC0L1QPQ6BlpMtMJGF-Y/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $8a Gov Rpts.  Candidate slide 1: the RTR Executive Summary (images/exec_reqmts/rtr-exec-summary.png).</span>

</div>

Tests are generated from the rules - every change path - and run.  The **Requirements Traceability Report** is built from that run: each requirement, the rules that implement it, the tests that exercise it, and the logs of those rules firing.  An executed record you can hand an auditor.

* **The guesses are visible:** the AI lists every judgment call it made, for review.
* **Logic diagrams and a health check:** one diagram per requirement; coverage and integrity scores.

<br clear="all">

---

## What falls out for free

<div class="slide-right" markdown>

<iframe src="https://docs.google.com/presentation/d/1KKrwptzTU2kNIAywGBfe9CsYEdEVgcrMFWJhYOGThQc/embed?start=false&loop=false" allowfullscreen></iframe>

<span class="slide-note">Deck: $7 EAI.  The other decks are linked at left.</span>

</div>

Because the rules govern every path, everything that writes through the API inherits them:

* **Governed MCP server:** every API is MCP-discoverable, so agents get full logic enforcement - in 10 minutes ([slides](https://docs.google.com/presentation/d/1G97RYuCaQC8fStnXrBtpTM5t0v23VdHW9k18RyzZVsM/present){:target="_blank" rel="noopener"}).
* **Governed integration:** APIs and Kafka messages, in and out, under the same rules, in the same transaction - one prompt each (slides at right).
* **AI rules at runtime:** the agent proposes - say, the optimal supplier when a canal is blocked - and the rules validate before anything persists ([slides](https://docs.google.com/presentation/d/1yaO1T_CYj5Mn-13HR1cyLLxhC5iSiiCG8y9ra098b-w/present){:target="_blank" rel="noopener"}).
* **Vibe-built UIs, enterprise-safe:** the logic is in the API, so any UI inherits it ([slides](https://docs.google.com/presentation/d/18aMiK2l24SfqGGssKVveH1hSWzuqokloIr2Zyd6LZvo/present){:target="_blank" rel="noopener"}, [business users](https://docs.google.com/presentation/d/1jGnthSC9uSxXhJpTKuK98NNt3KJ1W74JKqqbk2YpgHA/present){:target="_blank" rel="noopener"}).

*That's the test of an architecture: not how much you build, but how much you get for free.*

<br clear="all">

---

## Partners

<!-- TODO: paste the four testimonials from the current site, word for word, with their headshots. -->

* **Fernando Vazquez Nuñez**, CEO, Strategic Partner (Ontimize) - *quote from current site*
* **Mark McLellan**, Director, Partner (Rowbot) - *quote from current site*
* **Thomas Peters**, Founder, Imagery Business Systems - *quote from current site*
* **César Quinteiro Rendo**, CTO, Intergal - *quote from current site*

---

## Next step

* **Try it - 10 minutes:** [run it live, no install](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"}, or [install and start](Install-Express.md){:target="_blank" rel="noopener"}: one command, a few prompts, a running system.
* **Architects:** [the Architecture Brief](Tech-Architects.md){:target="_blank" rel="noopener"} - the case, the architecture, the boundaries.
* **Developers:** [the Developers Brief](Tech-Developers.md){:target="_blank" rel="noopener"} - rules, your IDE and debugger, the trade-offs.
* **Business users:** [describe a system, and let AI interview you](Exec-Reqmts.md#requirements-from-interview){:target="_blank" rel="noopener"}.

Free and open source: [GitHub](https://github.com/ApiLogicServer#readme){:target="_blank" rel="noopener"} · [Documentation](index.md){:target="_blank" rel="noopener"} · [Discord](https://discord.gg/HcGxbBsgRF){:target="_blank" rel="noopener"}
