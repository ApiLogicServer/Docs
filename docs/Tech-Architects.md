---
title: For Architects
Description: Briefing
---

<style>
  .md-typeset h1,
  .md-content__button {
    display: none;
  }
</style>

!!! pied-piper ":robot: GenAI-Logic - Architecture Brief"

    ![Native AI](images/architecture/tech-brief/native-ai.png){: style="width:165px"; align=right }

    AI is remarkable at generating code, but **hard to govern**:[^0]
    
    * the *requirements* are too little - incomplete, and AI fills the gaps with **guesses you never see.**<br>:material-alert-outline: How can you govern what you can't see?
    * the *generated code* is too much, and too tangled - what runs when, and what depends on what, is buried in it.  **Hard to read and trust.**<br>:material-alert-outline: How can you govern what you can't read?
    * and you still need to prove it does what you asked - **testing is the new bottleneck**.<br>:material-alert-outline: How can you govern what you can't prove?

    <br>**How can an enterprise trust probabilistic AI?**  Have it write **rules you can read**, not a sea of code you can't check.  Then a **deterministic engine** runs them, every time.

    **The answer: [Executable Requirements](#executable-requirements)** - requirements (from interviews, regulations, legacy code, etc.) become<br> **spreadsheet-like rules (not code)** for multi-table derivations and constraints, and actions like sending messages or email,<br>inside a **known enterprise architecture** (logic, security, API, messaging).  So you can adopt AI **prudently**:

    ![GenAI-Logic](images/architecture/tech-brief/genai-logic.png){: style="width:165px; clear:right" align=right }

    * **See the guesses** - AI flags the assumptions it made for review.<br>
    * **Read the truth** - requirements say what you asked for; rules say what the system *does*.  No ordering or chaining to untangle, and 40x more concise than code.<br>
    * **Trust the engine** - what you read is what runs: on every commit, from every source - no bypass.<br>
    * **Prove the rules ran, and check what they mean** - generated tests run, and the traceability report shows each requirement, its rules, and the logs of them firing, so a reviewer can check them against the requirements.<br>
    * **Known enterprise architecture** - logic, security, API and messaging are set in advance by the engines and the Context Engineering (below): you evaluate it **once**, and know what you're getting - not a surprise with each system the AI builds.

    **Core technology:**

    * **A rules engine** - **think of a DBMS:** the rules are the DDL, and the engine applies them to every incoming request, from any app, API, agent or message - production proven over decades ([Wang PACE, Versata](Tech-Proven.md){:target="_blank" rel="noopener"}).
    * **Context Engineering (CE)** - directs AI to translate requirements into **rules (not code)**, onto the **known enterprise architecture**.
    * **Generated proof** - tests and the traceability report.
    

    **See every claim in one system:** the [EAI sample](Sample-Basic-EAI.md){:target="_blank" rel="noopener"} was built by AI from six requirements - rules, a B2B API, Kafka publish and subscribe, security, and a dashboard - and every API is MCP-discoverable, with no extra work.  Its judgment calls, rules and traceability report are the evidence.  [Install Express](Install-Express.md){:target="_blank" rel="noopener"} (or [Codespaces](https://github.com/codespaces/new/ApiLogicServer/codespaces_mgr){:target="_blank" rel="noopener"}, no install) has it pre-built: open the code, run it, and watch a rule reject a bad save.

<br>

![dgm](images/architecture/logic-architecture-arch.png){: style="width:450px"; align=right }

**Two funnels, meeting at the rules:** 

1. Requirements from any **source** (new initiatives, legacy code, regulations) and in any **format** become rules ([Executable Requirements](#executable-requirements)).  The CE writes the rules, so consistency doesn't depend on each developer learning to think in rules, or on someone checking that they did.
2. Every transaction source ([Known Enterprise Architecture](#known-enterprise-architecture)) is governed by them.
3. Rules run at the commit funnel - automatically ordered, reused over all paths ([Business Logic](#business-logic-rules-not-code)).
4. The same rules drive the governance reports ([Governance](#governance-review-and-proof)).



More in [Governance by Architecture](Tech-Gov-By-Arch.md#two-funnels-meeting-at-the-rules){:target="_blank" rel="noopener"}.

<br clear="all">

---

## Business Logic - rules not code

We provide extensive CE to direct AI to generate **rules, not code**.

![Declarative rules versus procedural code - same requirement, two outputs. Five rules on the left, ~200 lines on the right.](images/articles/XGR/why-rules.png){: style="width:500px"; align=right }

**The A/B test:** we gave the same AI the same five requirements (check credit), once as rules and once as procedural code.  The rules came to 5 lines; the code to about 220.[^40x]

**The code had bugs the tests missed.**  Moving an order to another customer updated the new customer's balance, but not the old one.  Changing an item's product kept the old price.  Both pass on the happy path, so they get through review and testing, then corrupt totals in production.  It is the most common complaint about AI code: in the [Stack Overflow 2025 survey](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/){:target="_blank" rel="noopener"}, 66% of developers named code that is *"almost right, but not quite"* as their top frustration.

**The rules had neither bug**, because the engine derives every change path from the dependency graph.  The point is not that AI writes bad code; it is that every change path has to be found by hand, and the paths multiply as the system grows.  [Full comparison, with the code](https://github.com/ApiLogicServer/basic_demo/blob/main/logic/procedural/declarative-vs-procedural-comparison.md){:target="_blank" rel="noopener"} (an informal experiment, reported as observed).

<div style="clear:both"></div>

Rules are spreadsheet-like expressions - a proven approach[^proven] - you can:

* **Read:** rules are what the system does, not a description of it.  The hard part of reading procedural code isn't the volume, it's the **ordering and dependencies** buried in it: the procedural version got those wrong, twice.  Rules leave them to the engine, which makes the logic easier for you to read, *and for the AI to write:* freed from working out every change path, it can spend its effort on the design.
* **Trust:** rules are ***automatically* invoked** by the SQLAlchemy session hook, so they run on **all transaction sources** (APIs, MCP, messages, app code) - **no bypass**.[^1]  Reading a rule thus tells you it runs, without tracing call paths: **governance by architecture, not call-site discipline.**  Rules cover both transaction logic and **Role Based Access Control.**
* **Maintain:** change the rule, and the engine takes care of the rest: **automatic invocation, ordering and dependency management.**
* **Scale:** the engine adjusts a total by the change, instead of re-reading every row.  Hand-written code that skips that optimization is a demo, not an enterprise system; code that includes it gets longer still.

AI creates rules at design time - runtime execution is **deterministic**.  Their readability facilitates *"human in the loop"* review to verify proper AI rule creation.[^models]  More on [how AI is used: authoring, not runtime](Project-AI-Enabled.md#how-ai-is-used-authoring-not-runtime){:target="_blank" rel="noopener"} (including context vs. prompt engineering, and why not RAG).

**AI at runtime is an *"opt-in"*** (e.g. choose the [optimal supplier](Sample-ai-rules.md){:target="_blank" rel="noopener"}, subject to world conditions).  **AI proposes, rules decide:** the same deterministic rules check its choice before anything is saved.

<br>

---

## Executable Requirements

The [EAI sample](Sample-Basic-EAI.md){:target="_blank" rel="noopener"} shows how it works - about 20 minutes, nothing written by hand:

* **Requirements** go in a Markdown file (right) - here, Gherkin-style scenarios.
    * **No rules training needed:** however requirements are provided, [rules are created](Exec-Reqmts.md){:target="_blank" rel="noopener"}[^procedural] - you don't need to *think* in rules to author them, only to *read* them.
    * **Your methodology:** your terms and cadence, iterative or plan-driven ([Adapting to Your Methodology](Exec-Reqmts.md#adapting-to-your-methodology){:target="_blank" rel="noopener"}).
        * **Iterate requirements, not code:** change the requirement, not generated code - you get back rules that cover every path (insert, update, delete, reassignment), not just the one you designed ([requirements iteration](Exec-Reqmts.md#requirements-iteration){:target="_blank" rel="noopener"}).  Requirements are where you make the change; rules are where you check what you got.
* **A short script** (center), pasted into your AI assistant, **builds the whole system** from them: creates the project, adds security, implements the requirements as rules, generates and runs the tests, and produces the traceability report.

![Requirements and the script that builds the system from them](images/integration/demo_eai/create_script.png)

&nbsp;

### Unified tools and projects, for IT and Business Users {data-toc-label="Unified IT / BU tools & projects"}

Developers work in the IDE, Business Users in the simplified VSCode Agents Window: **two views of the same tool**, and both work on **the same project** - the same requirements, the same rules, the same files in git.  So the hand-off from Business User to Developer is **not a rewrite**, and not a re-keying of a spec: the developer opens the project the business user built, and continues it.

&nbsp;

#### Developers: your IDE, debugger and git {data-toc-label="Developers: your own IDE"}

![Developers: requirements, rules, debugger and logic log, in the IDE](images/exec_reqmts/dev-ide-debug.png){: style="width:260px"; align=right }

Developers can of course type rules with code completion, or ask AI for one, but most use Executable Requirements, as above.  Your debugger and git work normally: rules are plain Python files, with full logging and debugging, committed like everything else.

<br clear="all">

&nbsp;

#### Business Users: describe what you know, and AI interviews you for the rest {data-toc-label="Business Users: AI interview"}

![Business Users: prompt, interview question, response](images/exec_reqmts/rfi_with_int_bd_rfi.png){: style="width:260px"; align=right }

Business Users describe the system in their own words, and **leave anything they haven't worked out for an AI interview**: the AI builds what is specified, and asks about the rest, one question at a time.  The result is **working software** they try and iterate (see [New Initiatives](#new-initiatives-prototype-in-minutes-and-keep-it), below).

<br clear="all">

&nbsp;

Rules apply to any transactional system, so the question is which **business problem** you are solving:

&nbsp;

###  Use Cases

#### New Initiatives: prototype in minutes, and keep it {data-toc-label="New Initiatives: in minutes"}

![The created, logic-enabled system](images/exec_reqmts/rfi_with_int_bd.png){: style="width:260px"; align=right }

Requirements come from a business idea, a backlog item, or an AI interview with the user.  In **10-20 minutes**, business users have **working software**, with test data and screens.  It is logic-enabled: they can **enter real transactions**, see the business logic execute, and **collaborate on iterations** - real logic, not wireframes.  It is not a throw-away: it is an **enterprise architecture you iterate** into the production system.  For example, [Budget Allocation](Sample_Allo_Dept_GL_readme.md){:target="_blank" rel="noopener"}: complex logic, delivered in 2 days, after a 2-year effort had failed.

<br clear="all">

&nbsp;

#### Modernization: recover the logic, don't port the code {data-toc-label="Modernization: recover logic"}

In a legacy system, the documents are often out of date; the code is the truth, but it is too tangled to read.  A platform port, or an AI rewrite, leaves the business logic **still buried, in a new stack**.  Instead, AI [recovers the requirements from the legacy system](Modernization-Overview.md){:target="_blank" rel="noopener"}, GenAI-Logic rebuilds them as **rules you can read, trust, and maintain**, and a person reviews the judgment calls the AI recorded.  We have run this twice, including on [a real open-source ERP](Tech-Modernization-ERPNext.md){:target="_blank" rel="noopener"} we did not write.

&nbsp;

#### Regulated Systems: prove compliance {data-toc-label="Regulated: prove compliance"}

Requirements come from your own compliance specs, or AI can read the regulations directly.  Either way, the result is [an executed record you can hand an auditor](#governance-review-and-proof) (see below).  For example:

* [Customs CLVS](Customs-clvs-readme.md){:target="_blank" rel="noopener"} - from internally written requirements, a rule-based system closes a $20m/yr audit exposure
* [Customs Surtax](Customs-readme-surtax.md){:target="_blank" rel="noopener"} - "reg tech" system automated from web-based regulations

<br>

---

## Governance - Review... and *Proof*

**What we mean by governance**

You may be thinking of approvals, forms and procedures: people checking that the rules were followed.

We mean something different: **it's built into the system.**

* **Enforced:** the rules run on every transaction, whatever sent it.  Nobody has to remember to call them.
* **Evidence:** a generated report shows each requirement, its rules, and the tests that ran them.

You still approve.  But now you're approving five rules you can read, not 220 lines of code you can't.

The [rules engine](#business-logic-rules-not-code) does the enforcing.  The rest of this section is about the **evidence**.

Reading the rules isn't enough, and AI output doesn't verify itself.  Before anyone can approve deployment, they need evidence that the system does what it set out to do.

That evidence is generated, **closing the loop** to show each requirement is tested, with verified rule execution:

1. **[Tests are generated from the rules](Behave.md){:target="_blank" rel="noopener"}**[^2], one Feature per requirement, **aimed where the bugs are**.  The rules map the dependencies, so the tests follow each change through everything it affects - an item quantity, through the order total, to the customer's balance and credit check.  The context engineering adds the cases no rule names, such as moving a row to a different parent, and covers each change path (for a sum: insert, update, delete; for a constraint: accepted, at the boundary, and rejected).  AI test generation from the code alone can often miss both.
2. **The tests run**, and the rules engine logs every rule that fires.
3. **The [Requirements Traceability Report (RTR)](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/basic_demo_eai/docs/requirements/Requirements%20Traceability%20Report.md){:target="_blank" rel="noopener"}** (from the EAI sample) is built from that run: for each requirement, the rules that implement it, the tests that exercise it, and the logs of those rules firing - side by side with the requirement text, so a reviewer can confirm each rule says what its requirement means.

**The result: an executed record you can hand an auditor** - the traceability matrix (RTM) auditors expect, each rule beside the requirement it implements, with evidence that it ran.  The record shows the rules ran and passed; people confirm each rule *means* what its requirement says (see the second point below, and note 2).  The report also states what it does *not* cover, so a gap is visible rather than silent.

**Unlike most requirements documents, the RTR is derived from the rules and a real test run, so regenerating it brings it up to date.** It opens with what the system is and how it was built; the Executive Summary (in the outline at right) gives the status before the detail:

![rtr-exec-summary](images/exec_reqmts/rtr-exec-summary.png)

Two things keep the record trustworthy:

* **The guesses are visible.**  The record is only as good as the interpretation behind it.  [AI Alerts](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/basic_demo_eai/docs/requirements/demo_eai/ad-libs.md){:target="_blank" rel="noopener"} (from the EAI sample) flag every inference drawn from vague requirements, and where there is no safe default, the AI **stops and leaves a `FIXME`** instead of a test that would pass for the wrong reason.
* **The rules can't be bypassed.**  The rules the tests exercised are the same rules that run at commit on every transaction in production[^1] - not a separate code path that might differ.

Also generated from the rules: **logic flow diagrams**, a **health check** (rule adoption, dependency-tracking integrity), and an **[ontology](https://apilogicserver.github.io/Docs/Database-Ontology/){:target="_blank" rel="noopener"}** (including type support) for tools and business terminology.

[More on project governance](Manager-readme.md#rules-you-can-read){:target="_blank" rel="noopener"}.

<br>

---

## Evaluate the architecture once

**Known in advance:** AI coding tools decide the architecture each time they run, so each system is a new surprise to review.  Here the engines and the CE set it: APIs, messaging, AI and external calls through the Request Pattern, security.  You evaluate the architecture once, and know what you're getting.

&nbsp;

### Known enterprise architecture - rule-governed {#known-enterprise-architecture data-toc-label="Known enterprise architecture"}

<div style="float: right; width: 400px; margin: 0 0 1em 1.5em;" markdown>

```mermaid
flowchart TB
    UI["Apps and UIs<br/>(JSON:API)"] --> RULES
    MCP["AI agents<br/>(MCP)"] --> RULES
    KIN["Messages in<br/>(Kafka)"] --> RULES
    subgraph SVC ["Your service"]
        RULES[["Governing rules<br/>logic and security"]]
    end
    RULES <--> DB[("Your database")]
    RULES --> KOUT["Messages out<br/>(Kafka)"]
    RULES --> XOUT["APIs out<br/>(AI, external)"]
```

</div>

Every way in reaches the database through the same rules - at commit, on every write, with no bypass - and the ways out are declared by them.

**Less code to own:** AI makes code cheap to write, but not to review, test, or maintain.  Every line it writes is yours to own.

Here, most of it is never written.  Logic is rules, [40x more concise](#business-logic-rules-not-code) than the code.  APIs, the admin app, and security are **engine behavior, configured by declarations** - not generated code in your project.

Other CE elements automate systems with **rule-enabled access:**

* **[Enterprise-class APIs](API.md){:target="_blank" rel="noopener"}:** pagination, [optimistic locking](API-Opt-Lock.md){:target="_blank" rel="noopener"}, filtering, sorting etc.  APIs are **automatically [MCP enabled](Integration-MCP.md){:target="_blank" rel="noopener"}**, so agents can invoke them with full deterministic logic enforcement.
* **[Message handling](Integration-EAI.md){:target="_blank" rel="noopener"}:** subscribe and publish

**Customizable:** common patterns are rules too - states changed by actions, and form validation, are declared as rows and one-liners, not procedures ([states](Sample-Basic-States.md){:target="_blank" rel="noopener"}, [form validation](Sample-Form-Validation.md){:target="_blank" rel="noopener"}).  What remains is true customization, added to the project: endpoints, security, and - when a rule can't express it - [Python events](Logic-Type-Events.md){:target="_blank" rel="noopener"}.  Events run in the same transaction, integrated with the rules, and can't silently reopen the bypass: the engine [refuses to start](Logic-Type-Events.md#events-must-not-mutate-row){:target="_blank" rel="noopener"} if an event mutates a row without an explicit override.

**Extensible:** your architecture team can also extend the automation itself, for every system.  An event that recurs across systems becomes a [new rule type](Logic-Type-New.md){:target="_blank" rel="noopener"}, declared like the built-in rules (Allocation is built this way).  Add your organization's project template, your own training files for the AI, and extra build steps.  See [Customize and Extend](Project-Structure.md#customize-and-extend){:target="_blank" rel="noopener"}, or ask your AI Assistant *"how do I customize or extend this?"*.

**Proof point:** 

* [EAI sample](Sample-Basic-EAI.md){:target="_blank" rel="noopener"} - the integration patterns above (B2B API, Kafka subscribe and publish, security), from requirements, tested and traced

<div style="clear:both"></div>

&nbsp;

### How it runs

The rules engine ([LogicBank](https://github.com/valhuber/LogicBank){:target="_blank" rel="noopener"}, open source) is a library inside your service, not a separate rules server:

* **In process, on your database:** the engine is hooked into the SQLAlchemy session, so the rules run inside each request's own database transaction, reading and writing your tables.  Nothing to deploy beside the service.
* **Checked and ordered at startup:** the engine reads the rules and computes their dependency order once.  A circular dependency, or a rule that names a missing column, stops the server before it serves a request.
* **Cost per change, not per table:** the engine fires only the rules a change affects, and [adjusts aggregates by the change](Logic-Operation.md){:target="_blank" rel="noopener"} instead of recomputing them, so a request costs the same as the tables grow.  It is [not RETE](FAQ-RETE.md){:target="_blank" rel="noopener"}: it is purpose-built for transactions.
* **Scales like any stateless service:** the state is in your database, so you run as many instances as you need, each with the same rules.

&nbsp;

### Why the Admin App isn't AI-generated {data-toc-label="Why the Admin App isn't AI"}

**AI where judgment is needed, engines where the answer is already known.**  Turning requirements into rules takes judgment, so AI does it.  The screens for a database follow from its tables and relationships, so an engine does it:

* **Seconds, not a long wait:** the [Admin App](Admin-Tour.md){:target="_blank" rel="noopener"} is ready when the project is created, and uses no AI tokens.  AI writes a UI file by file, and you wait again for each round of changes.
* **The same result every time:** there are no guesses to find, and no UI code to review.
* **Easy to change:** the project holds a short description of the screens (`admin.yaml`), not generated code.
* **The screens follow your rules:** field tips, read-only fields, and fields shown by type are [derived from the rules](Admin-Customization.md#automatic-from-your-rules){:target="_blank" rel="noopener"}, so they can't drift from them.

When you need a custom UI, use AI for that: see [Vibe tools](Admin-Vibe.md){:target="_blank" rel="noopener"}.

&nbsp;

### Stack and interoperability

Stack: Python, Flask, SQLAlchemy. Works with MySQL, Postgres, SQL Server, Oracle, SQLite. Nothing proprietary, nothing to unlearn.[^1]

**Containerized and scalable:** each system [deploys as a standard container](DevOps-Quick-Start-Dev-to-Prod.md){:target="_blank" rel="noopener"} (Kubernetes, Cloud Run, App Service, ECS).  It is stateless, so it scales out as a cluster: run as many instances as the load needs, each with the same rules (see [How it runs](#how-it-runs)).

**Interoperates with your other services** (Java, .NET, or mainframe COBOL behind an API or a message queue): a GenAI-Logic system is a service of its own; other services use it through its APIs and messages, like any microservice. It is Python because that is where the AI tooling is, and models write it well. What you review are the rules, not Python: only events, the customization code, are written in Python.

Standard JSON:APIs enable the use of [**Vibe tools**](Admin-Vibe.md){:target="_blank" rel="noopener"} for custom UI dev.

<br>

---

## Summary: the whole cycle

Requirements come from a business idea, regulations, or legacy code, and become rules:

* **Rules are for truth:** requirements say what you asked for; rules say what the system *does*, including how the gaps were filled.  You read the logic itself, free of ordering and chaining.
* **The engine is for trust:** it runs the rules on every commit, from every source - no bypass, by architecture.[^1]
* **The trace report is for proof:** tests generated from the rules exercise the change paths, and the report ties each requirement to its rules and results, for auditors and stakeholders.

Then **iterate**: change a requirement, and the cycle runs again.

![Requirements become rules you can read and trust, verified by tests for every requirement in the Req Trace report](images/exec_reqmts/exec-reqmts-verify.png)

<br>

For the developer's view, see the [Developers Brief](Tech-Developers.md){:target="_blank" rel="noopener"}.

<br>

[^0]: **AI governance is now a top CIO concern** - and review is the new bottleneck:

    * **CIOs:** AI ranks first in the [NASCIO State CIO Top Ten Priorities for 2026](https://www.nascio.org/resource/state-cio-top-ten-policy-and-technology-priorities-for-2026/){:target="_blank" rel="noopener"} (51 state and territory CIOs), with governance at the center of it.
    * **Gartner** names **inadequate risk controls** among the four reasons it gives for [at least half of generative AI projects being abandoned after proof of concept](https://www.gartner.com/en/articles/genai-project-failure){:target="_blank" rel="noopener"}.
    * **Review:** Google's [DORA 2025 report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/){:target="_blank" rel="noopener"} finds that AI adoption brings higher throughput, but also more delivery instability (change failures, rework).  [Faros](https://www.faros.ai/blog/ai-productivity-paradox-report-2025){:target="_blank" rel="noopener"} reports PR review time up 91% in teams with high AI adoption.

    These concerns are broad (ethics, privacy, security, delivery); readable, reviewable logic is the part this page addresses.

[^40x]: **40X is not a one-off.**  Measured across several dozen production systems built with Versata, the predecessor rules engine (1995-2010), rules automated 94-99% of the logic, typically ~97%: about 1 hand-written line for every 33 that rules replaced.  See [The automation ratio, measured across dozens of systems](Tech-Proven.md#the-automation-ratio-measured-across-dozens-of-systems){:target="_blank" rel="noopener"}.

[^procedural]: **Rules, even when the input reads procedurally:** [given the same procedural spec](Tech-Standard-Reqs.md){:target="_blank" rel="noopener"}, native AI built the insert path only, while this pipeline produced 5 rules covering every path.  [Repeated across projects](Tech-XGR.md){:target="_blank" rel="noopener"}, the result has been **rules every time**.

[^models]: **Better models don't remove the need.** They will write fewer bugs, but not shorter code: *balance is the sum of unshipped orders* is one rule, but as code it must be handled on every change that can affect it (an order added, deleted, shipped, or moved to another customer, an amount changed), each adjusting the balance rather than re-adding it, so it stays fast.  With rules, that handling is factored out of your system, into the engine.  And even if AI becomes good enough that the prompt is the system of record, and code is compiler output nobody reads, governance still needs something you can read and check.  Rules are that artifact, whichever model wrote them.

[^proven]: **Proven:** the same technology ran in production for decades at Wang PACE and [Versata](FAQ-Versata.md){:target="_blank" rel="noopener"}.  See [Proven technology](Tech-Proven.md){:target="_blank" rel="noopener"}.

[^1]: **Boundaries** - where the guarantees stop, and where the approach does not fit:

    * **Writes around the logic tier:** every write through the logic tier (the application's data layer, where the rules are hooked in) is governed.  As in any 3-tier system, direct database access around that tier is outside this guarantee.  [More on no-bypass](FAQ-Rules-Learning.md#trust-on-commit-no-bypass){:target="_blank" rel="noopener"}.
    * **Workloads:** rules govern transactional data - derivations, constraints and actions on commit.  They are not for analytics / OLAP, or for systems whose behavior is mostly not data transactions.  You may find it useful to employ [complementary technologies](FAQ-RETE.md#key-differences-in-rules-engines-process-decision-transaction){:target="_blank" rel="noopener"} for process and decision logic.
    * **Lock-in:** the stack is standard, and the rules engine (LogicBank) is open source.  But rules are written against its API; leaving means re-expressing them as procedural code - the code they replaced.  [Standards, not a proprietary studio](FAQ-Low-Code.md#devs-standards-architecture){:target="_blank" rel="noopener"}.

[^2]: **Independent tests:** the rules suggest *what* to test - each change path they imply.  The tests then run through the API like any client, and check the resulting data against fixed expected values; they never ask the engine for the answer.  Whether each rule means what its requirement says is confirmed by people, reading the trace.
