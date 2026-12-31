---
title: See It in Six Pictures
version: 1.18 (12/30/2026) - six pictures retaken, and two lines of text, for the demo's new wording (This prompt is all you write; Asked you, where it wasn't sure). 1.17 - picture 6 retaken: the requirement and its rules now come from the report (Requirements in detail). 1.16 - six new pictures and text, for the demo's new story: read, trust, maintain, then the organization and the evidence. Screenshots of the demo in samples/basic_demo_process (ui/tour/index.html)
source: docs/Sample-Basic-Process-Tour.md
Maintenance: if the demo's wording or the Admin App's look changes, retake images/basic_demo_process/tour-*.jpg (page area 1280 x 800, saved at 1200 x 750, fresh data). If Simple Browser or a browser shows old pictures, reload
---
<style>
  .md-typeset h1, .md-content__button { display: none; }
</style>

!!! pied-piper ":bulb: TL;DR - One prompt, one running system, in six pictures"

    GenAI-Logic turns requirements into working database systems. Here is one, in six pictures: it prices orders, checks credit, moves work between teams, and tells another system when an order ships.

    This is the **Live Demo**, for when you can't run it yet.

    In each picture: the **running app** on the left, a **map** at the top right, and the **guide** below it.

    AI wrote the **rules**. A **rules engine** guarantees them. So you can **read** the rules, **trust** they run, and **maintain** them.

&nbsp;

## 1. This prompt is all you write

![The one-page prompt: credit, approval, fulfillment and integration requirements, tagged Transactions, Process or Integration](images/basic_demo_process/tour-1-prompt.jpg)

We call it **Executable Requirements**. From it, you get a running system: database, business logic, security, screens, API and messaging.

It asks for three kinds of logic:

- **Transactions:** what must be true, such as prices, totals and the credit limit.
- **Process:** who does what next, such as approvals, work queues and deadlines.
- **Integration:** telling other systems, such as the shipping company.

&nbsp;

## 2. Read: five rules, not 200 lines

![Code that AI wrote alone, and beside it the real rules file: five requirements at the top, and the rules under them](images/basic_demo_process/tour-2-read.jpg)

At the far left is this same credit check, written by AI alone: about 200 lines of code. **Which lines are requirement 2?**

Beside it is the real file from this project. The five requirements are at the top, word for word, and the five rules are under them. *(AI added one more, to close a way around the credit limit. It's marked.)*

How it works:

- **AI** translates the requirements into rules, not code.
- **At startup,** the rules engine finds the rules, and works out what depends on what. Nobody puts them in order.
- **At each ORM commit,** it runs just the rules that the change affects. Nobody calls them.

Architects: this is [not a RETE engine](FAQ-RETE.md). It's built for transactions.

&nbsp;

## 3. Trust: every path, no bypass

![A table of changes to the Order, with the totals and balances after each one, the two that AI-written code missed, and the engine's guarantee](images/basic_demo_process/tour-3-trust.jpg)

The happy path is easy. We all know where the time goes: **the rest**. Change a quantity, change a product, move the Order to another customer, delete an Item. Here, that took **no new rules**.

See the shaded row, **Move the Order to Bob**: Alice's balance goes down *and* Bob's goes up. In one test, AI-written code missed it.

**The engine's guarantee:**

- **Every path, no bypass:** any change through the app or the API runs the rules.
- **In the right order:** the engine works it out, and again when the rules change.
- **Changes propagate, like a spreadsheet:** change one value, and everything that depends on it updates, across tables.

**But what about the AI that *wrote* the rules?** It fills in gaps you left, and keeps a list of what it decided, for you to check. For example, the one-page prompt never said a quantity must be more than 0. AI put that on the list.

&nbsp;

## 4. Maintain: you just change the requirement

![A conversation in the VS Code Agent window. One sentence asks for a discount; the AI adds the missing field, then lists the decisions it needs](images/basic_demo_process/tour-4-maintain.jpg)

A month later, the business wants a discount: 10% off for more than 5 of a carbon-neutral product. This is a real conversation, trimmed, with no folders and no files in sight.

From that one sentence, AI:

- Added the **missing column**: there was no carbon-neutral field before
- Changed the **rules**, and ran the 62 tests
- **Asked**, where it wasn't sure

It took under 2 minutes, with Claude Sonnet 5.5. **So business users can prototype.**

&nbsp;

## 5. Process rules move the work through the organization

![Order 12 is Shipped on the workflow map, with the message rule and the message it sent](images/basic_demo_process/tour-5-organization.jpg)

- **Sam**, in sales, submits the Order. It's over 1,000, so it needs approval.
- **Joe**, a sales manager, claims it from the team's work queue, and approves.
- **Wes**, in the warehouse, claims it, and ships.
- **A Kafka message** tells the shipping company.

Each has a login and a role. If nobody approves within two days, a timer passes it to the sales director.

There's no Kafka on this machine, so the message was logged, not sent. Set one value, and it's sent.

&nbsp;

## 6. Governance: enforced, with evidence

![From the report: the Check Credit requirement as written, its rules (one added by AI), and the 12 tests that ran and passed; beside it, a table comparing AI alone with rules](images/basic_demo_process/tour-6-evidence.jpg)

Governance is built into the system:

- **Enforced:** the rules run on every transaction. No bypass.
- **Evidence:** a [report](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/basic_demo_process/docs/requirements/Requirements%20Traceability%20Report.md){:target="_blank" rel="noopener"} your business users can read, and confirm: each requirement, its rules, and the tests that ran them.

One of those tests moves an Order to another customer: one of the two kinds of change that AI alone missed.

&nbsp;

## How is this different from AI alone?

AI alone writes **code**. Here, AI writes **rules**, and a **rules engine** guarantees them.

| For the five credit requirements | AI alone | With rules |
|---|---|---|
| **Read** | About 200 lines of **tangled** code: you unravel the order and dependencies | Five rules |
| **Trust** | In [one test](https://github.com/ApiLogicServer/basic_demo/blob/main/logic/procedural/declarative-vs-procedural-comparison.md){:target="_blank" rel="noopener"}, it missed two kinds of change | Every path |
| **Maintain** | Find and rework every place a change touches, then re-test it all | Change the requirement |

**Suppose AI alone gets it all right. How would you know?** The requirements are too little to review, because AI fills the gaps with guesses you don't see. The code is too much. **The rules are just right.**

&nbsp;

## Now run it live

Pictures can be staged. The Live Demo runs the real system: sit back while it presses the buttons, or press them yourself.

1. [Install GenAI-Logic](Install-Express.md), or use Codespaces
2. Follow **[First Time Here?](Manager-readme.md#1-see-it-the-live-demo)**: start the sample's server, and click **Run the Live Demo**

As you go, ask the AI beside you anything: it knows the product, not just the demo. Then have it build the same system from the same page.
