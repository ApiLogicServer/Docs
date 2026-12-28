---
title: Transitions (States)
version: 1.00 (12/23/2026) - first version
---

!!! pied-piper ":bulb: TL;DR - Transitions: states moved by actions, as one rule"

    A **state** is where a document is in its life (Started, Submitted, Shipped). Users press **actions** (Submit, Ship), and **`Rule.state`** checks each action and computes the next state.

    **The transitions are data,** a table you can edit in the Admin App: adding a state or a route is a row, not code.

    See it in the samples: [States](Sample-Basic-States.md) (order to cash) and [Process](Sample-Basic-Process.md) (the Order's status, and the status of each approval and fulfillment task).

&nbsp;

### Declare a State Rule

```python
Rule.state(column=models.Order.fulfillment_status, action="fulfillment_action",
           transitions=models.SysFulfillmentTransition,      # rows: from_state, action, to_state, condition
           conditions={"green": lambda row: row.green_quantity > 10})
```

The arguments:

- **`column`:** the state column.
- **`action`:** the name of a virtual attribute (not a column) that requests an action. It's in the API, rules can read it in the same transaction, and it's cleared after the save.
- **`transitions`:** a table with from state, action, to state and condition, or a list of tuples. From empty is the initial state; an empty action allows setting the state directly.
- **`conditions`:** named tests that choose between two routes for the same action. A condition never changes the state by itself.

&nbsp;

### What it does, on every path

**One transaction:** the button, the API (`POST /api/Order/6/submit`), a message and an AI agent all set the action and save. `Rule.state` then:

- changes the state, or rejects an action that has no transition from the current state;
- rejects any other change to the state column;
- starts a new row in its initial state.

**Other rules react** to the new state like any derived column, for example a formula with `when_condition` that records the date an Order entered Shipped.

&nbsp;

### Two people at once

**If two people act on the same row at the same moment, only one succeeds.** The other is told that the state has already changed. This holds for every action (Claim, Submit, Ship), whether it comes from a person, the API, a message or a timer. There's nothing to declare.

Requires LogicBank 1.36.6, included in release 17.07.09.

&nbsp;

### Several states on one row

**Each process has its own state column,** with its own transitions. Processes coordinate through constraints that read the other column, such as "ship requires Paid". This avoids multiplying the states (5 fulfillment states times 3 payment states is 15 combinations).

&nbsp;

### Asking before acting

For a message from another system that may request an action too early, or twice, `Rule.state_allows(row, column, action)` returns the state the action would go to, or None, without changing anything. That lets you keep the message and record why it was ignored.

&nbsp;

### Related

- [Process (Tasks)](Logic-Type-Process.md): approval tasks use a state rule on the task.
- [Timers](Logic-Type-Timer.md): a timer requests an action when a deadline passes.
