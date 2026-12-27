---
title: See It in Six Pictures
version: 1.00 (12/26/2026) - first version. Screenshots of the tour in samples/basic_demo_process (ui/tour/index.html)
source: docs/Sample-Basic-Process-Tour.md
Maintenance: if the tour's wording or the Admin App's look changes, retake images/basic_demo_process/tour-*.jpg (window 1200 x 852, fresh data)
---
<style>
  .md-typeset h1, .md-content__button { display: none; }
</style>

!!! pied-piper ":bulb: TL;DR - One prompt, one running system, in six pictures"

    GenAI-Logic turns requirements into working database systems. Here is one, in six pictures: it prices orders, checks credit, and moves work between teams.

    This is the **Live Tour**, for when you can't run it yet.

    In each picture: the **running app** on the left, a **map** at the top right, and the **guide** below it.

    AI wrote the **rules**. A **rules engine** guarantees them, on every change: **what you read is what runs**.

&nbsp;

## 1. It starts with a prompt

![The one-page prompt: credit, approval and fulfillment requirements, tagged Transactions or Process](images/basic_demo_process/tour-1-prompt.jpg)

This page is everything the AI was given. It asks for two kinds of logic:

- **Transactions:** what must be true, such as prices, totals and the credit limit.
- **Process:** who does what next, such as approvals, team queues and deadlines.

&nbsp;

## 2. Requirements become rules

![Order 12 in the app, the five credit rules beside their requirements, and a database diagram with live values](images/basic_demo_process/tour-2-rules.jpg)

Sam, in sales, orders 10 Gadgets for Alice. Sam enters only a product and a quantity. The rules work out the price, the amount, the Order total, and Alice's new balance.

**Five requirements, five rules.** Nobody wrote code to call them, or to put them in order.

&nbsp;

## 3. The same rules cover every change

![A table of changes to the Order, with the totals and balances after each one](images/basic_demo_process/tour-3-changes.jpg)

Now edit the Order, change its product, delete an Item, or move it to another customer. **Which rules do we add? None.**

See the shaded row, **Move the Order to Bob**: Alice's balance goes down *and* Bob's goes up. Nobody had to think of that case. In one test, we observed AI-written code miss it.

&nbsp;

## 4. Rules move the work, too

![Order 12 is Awaiting Approval, and its marker is on Approval on the workflow map](images/basic_demo_process/tour-4-submit.jpg)

Sam presses **Submit**. The Order is over 1,000, so the rules send it to Approval, and create a task for the sales managers. The orange marker shows where the Order is now.

&nbsp;

## 5. A queue is just a table

![Joe's list of approval tasks, with the new task for Order 12](images/basic_demo_process/tour-5-queue.jpg)

This list is the sales managers' **work queue**. Each row is a task, and the rules added the one for Order 12. There's no separate process engine: the queue gets the same rules, security, API and screens as everything else.

Joe claims the task and approves it. The rules then put a new task in the **warehouse's** queue, where Wes ships the Order.

&nbsp;

## 6. And if nobody acts?

![Order 13 has moved to the Director on the map, and its task is assigned to sales_director](images/basic_demo_process/tour-6-timer.jpg)

This is a different Order: Bob's, sent by a web shop through the API. **Same rules, different source.**

Both managers are away, and the two-day deadline passes. A **timer** notices, and the rules hand the task to the sales director. Nobody pressed a button.

&nbsp;

## What you just saw, and what else it does

- **You get a whole system:** database, API, Admin App, security and rules, in a standard Python project you own. Extend it in your IDE.
- **Start from what you have:** a prompt, or your existing database.
- **Beyond this sample:** messaging between apps, AI agents that follow the same rules, and moving logic out of legacy systems.

&nbsp;

## How is this different from AI alone?

AI alone writes **code**. Here, AI writes **rules**, and a **rules engine** guarantees them.

| For the five credit requirements | AI alone | AI + rules |
|---|---|---|
| **What you review** | About 220 lines of code | Five rules |
| **How you check it** | Trace what runs when, and what depends on what | Read them: what you read is what runs |
| **Order and dependencies** | Tangled into the code | Handled by the engine |
| **A new kind of change**, such as moving an Order | Another case to think of, write and test | Already covered |

**Suppose AI alone gets it all right. How would you know?** The requirements are too little to review, because AI fills the gaps with guesses you don't see. The code is too much. **The rules are just right.**

It's not just theory. In one test, we observed AI-written code miss two kinds of change: a new product on an Item, and an Order moved to another customer. Both were found only by asking about them.

See for yourself:

- **[The A/B test](https://github.com/ApiLogicServer/basic_demo/blob/main/logic/procedural/declarative-vs-procedural-comparison.md){:target="_blank" rel="noopener"}:** the same requirements, as rules and as AI-written code.
- **[The Requirements Traceability Report](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/basic_demo_process/docs/requirements/Requirements%20Traceability%20Report.md){:target="_blank" rel="noopener"}:** each requirement in this system, its rules, and the tests that ran them.

&nbsp;

## Now run it live

Pictures can be staged. In the live tour you press the buttons, on real data, and watch the marker move.

1. [Install GenAI-Logic](Install-Express.md), or use Codespaces
2. Follow **[First Time Here?](Manager-readme.md#1-see-it-the-live-tour)**: start the sample's server, and click **Take the tour**

Then have your own AI assistant build the same system, from the same prompt.
