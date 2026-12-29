---
title: See It in Six Pictures
version: 1.15 (12/28/2026) - pictures retaken for the demo's new wording; comparison table uses read, trust, maintain. Screenshots of the demo in samples/basic_demo_process (ui/tour/index.html)
source: docs/Sample-Basic-Process-Tour.md
Maintenance: if the demo's wording or the Admin App's look changes, retake images/basic_demo_process/tour-*.jpg (page area 1200 x 852, fresh data)
---
<style>
  .md-typeset h1, .md-content__button { display: none; }
</style>

!!! pied-piper ":bulb: TL;DR - One prompt, one running system, in six pictures"

    GenAI-Logic turns requirements into working database systems. Here is one, in six pictures: it prices orders, checks credit, moves work between teams, and tells another system when an order ships.

    This is the **Live Demo**, for when you can't run it yet.

    In each picture: the **running app** on the left, a **map** at the top right, and the **guide** below it.

    AI wrote the **rules**. A **rules engine** guarantees them, on every change: **what you read is what runs**.

&nbsp;

## 1. It starts with a prompt

![The one-page prompt: credit, approval, fulfillment and integration requirements, tagged Transactions, Process or Integration](images/basic_demo_process/tour-1-prompt.jpg)

This page of **Executable Requirements** is everything the AI was given. It asks for three kinds of logic:

- **Transactions:** what must be true, such as prices, totals and the credit limit.
- **Process:** who does what next, such as approvals, team queues and deadlines.
- **Integration:** telling other systems, such as the shipping company.

&nbsp;

## 2. Requirements become rules

![Order 12 in the app, the five credit rules beside their requirements, and a database diagram with live values](images/basic_demo_process/tour-2-rules.jpg)

Sam, in sales, orders 10 Gadgets for Alice. Sam enters only a product and a quantity. The rules work out the price, the amount, the Order total, and Alice's new balance.

**Think of a spreadsheet:** change one cell, and everything that depends on it updates. Rules do that for transactions, across tables.

**Five requirements, five rules: that's all the code.** AI alone wrote about 220 lines, and *you* unravel the order and dependencies.

How it works:

- **AI** translates the requirements into rules, not code.
- **At startup,** the rules engine finds the rules, and works out what depends on what. Nobody puts them in order.
- **At each ORM commit,** it runs just the rules that the change affects. Nobody calls them.

Architects: this is [not a RETE engine](FAQ-RETE.md). It's built for transactions.

&nbsp;

## 3. The same rules cover every change

![A table of changes to the Order, with the totals and balances after each one, and the two that AI-written code missed](images/basic_demo_process/tour-3-changes.jpg)

Now edit the Order, change its product, delete an Item, or move it to another customer. **Which rules do we add? None.** In code, each change is another case to write and test. Here, the same five rules govern every path, automatically and consistently.

See the shaded row, **Move the Order to Bob**: Alice's balance goes down *and* Bob's goes up. Nobody had to think of that case. In one test, we observed AI-written code miss it.

These were **real transactions**, sent through the MCP-enabled API that was created automatically. AI agents can use it too, under the same rules.

&nbsp;

## 4. Rules move the work, too

![Order 12 is Awaiting Approval, and its marker is on Approval on the workflow map](images/basic_demo_process/tour-4-submit.jpg)

Each process you define gives you three things:

- **States:** a column, here **Order Status**. Its values are the boxes on the map.
- **Actions:** buttons on the screen, such as **Submit**. They're the arrows on the map.
- **Rules:** an action sets the new state, and puts a task in the next team's **work queue**.

Here, Sam presses **Submit**. The Order is over 1,000, so the rules send it to Approval, and create a task for the sales managers, Joe and Ann. The orange marker shows where the Order is now.

&nbsp;

## 5. A queue is just a table

![Joe's list of approval tasks, with the new task for Order 12](images/basic_demo_process/tour-5-queue.jpg)

This list is the sales managers' **work queue**. Each row is a task, and the rules added the one for Order 12. There's no separate process engine: the queue gets the same rules, security, API and screens as everything else.

**What if nobody decides?** After two days, a **timer** notices, and the rules hand the task to the sales director. Nobody presses a button.

Here, Joe claims the task and approves it. The rules then put a new task in the **warehouse's** queue.

&nbsp;

## 6. It ships, and another system hears about it

![Order 12 is Shipped on the map, with the message rule and the message it sent](images/basic_demo_process/tour-6-message.jpg)

Wes, in the warehouse, ships the Order. **One more rule** sends a message to the shipping company, on a Kafka topic. It carries the Order's id, and you can customize it to carry more.

There's no Kafka on this machine, so the message was logged, not sent. Set one value, and it's sent.

Alice's balance drops, too, because a shipped Order no longer counts. That's still rule 2, from the first five.

&nbsp;

## What you just saw, and what else it does

- **You get a whole system:** database, API, Admin App, security and rules, in a standard Python project you own. Extend it in your IDE.
- **Start from what you have:** a prompt, or your existing database.
- **Beyond this sample:** receiving messages from other apps, AI agents that follow the same rules, and moving logic out of legacy systems.

&nbsp;

## How is this different from AI alone?

AI alone writes **code**. Here, AI writes **rules**, and a **rules engine** guarantees them.

| For the five credit requirements | AI alone | AI + rules |
|---|---|---|
| **Read** | About 220 lines of **tangled** code: you unravel the order and dependencies | Five rules: the engine handles the order and dependencies |
| **Trust** | It missed two kinds of change, and the tests missed them too | What you read is what runs, on every change |
| **Maintain** | Every new path is more code to write, check and untangle | Already covered |

**Suppose AI alone gets it all right. How would you know?** The requirements are too little to review, because AI fills the gaps with guesses you don't see. The code is too much. **The rules are just right.**

The two kinds of change it missed, in the one test we ran: a new product on an Item, and an Order moved to another customer. Both were found only by asking about them.

See for yourself:

- **[The A/B test](https://github.com/ApiLogicServer/basic_demo/blob/main/logic/procedural/declarative-vs-procedural-comparison.md){:target="_blank" rel="noopener"}:** the same requirements, as rules and as AI-written code.
- **[The Requirements Traceability Report](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/basic_demo_process/docs/requirements/Requirements%20Traceability%20Report.md){:target="_blank" rel="noopener"}:** each requirement in this system, its rules, and the tests that ran them.

&nbsp;

## Now run it live

Pictures can be staged. In the Live Demo you press the buttons, on real data, and watch the marker move.

1. [Install GenAI-Logic](Install-Express.md), or use Codespaces
2. Follow **[First Time Here?](Manager-readme.md#1-see-it-the-live-demo)**: start the sample's server, and click **Run the Live Demo**

Then explore it with your AI assistant, and have it build the same system from the same prompt.
