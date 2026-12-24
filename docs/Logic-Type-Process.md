---
title: Process (Tasks)
version: 1.00 (12/23/2026) - first version
---

!!! pied-piper ":bulb: TL;DR - Process: approvals as tasks, built from rules"

    "When an Order over 1,000 is submitted, it goes to the sales managers for approval, to respond within 2 days" is a **task**: work waiting for a person, in a team queue, with a deadline.

    **There is no process engine.** A task is a row, built from rule types you already have: a rule creates it, a [state rule](Logic-Type-State.md) moves it (claim, release, approve, reject), and a [timer](Logic-Type-Timer.md) escalates it when nobody decides in time.

    See it in the sample: [Process](Sample-Basic-Process.md) (two team queues on one Order: approval and fulfillment).

&nbsp;

### The task table

Each process has its own task table, named **`sys_task_<process>`**, such as `sys_task_order_approval`. The `sys_` prefix marks tables the system creates to support a larger objective, not business objects, and groups them at the end of the menu.

The task is a child of its subject (the Order), so the Admin App links them both ways. Its columns:

- **State:** `task_status` (Queued, Claimed, Approved, Rejected), moved by actions.
- **Who and when:** `claimed_by`, `decided_by`, `decided_on`, `decision_comment`.
- **Deadline:** `respond_by`, a date.
- **Snapshots:** the values the decision depends on, when the task was created and when it was decided (`created_amount_total`, `decided_amount_total`), so the record shows what was approved.

&nbsp;

### The rules, by job

| Job | Rule |
|---|---|
| **Create the task** when the subject reaches a state (Awaiting Approval) | an event on the subject (or `copy_row`) |
| **Claim, release, approve, reject** | `Rule.state` on the task's status |
| **Only one holder; only the holder decides** | constraints that read the logged-in user |
| **Reject needs a comment** | [`Rule.required`](Logic-Type-Required.md) |
| **Pass the decision to the subject** (Ready to Ship, or Cancelled) | an event that requests the subject's own action |
| **Snapshots, who and when** | formulas with `when_condition` |
| **Escalate when the deadline passes** | a [`DeadlineTimer`](Logic-Type-Timer.md) requesting `escalate` |
| **Email** (optional, for occasional approvers) | an event that inserts an email row |

**The subject's rules still govern.** "Ship only once approved" is the Order's own transition; the task only requests it. So the policy holds on every path: Admin App, API, message or AI agent.

&nbsp;

### Working the queue

**Approvers work from the task list,** filtered by status (the team queue) or by their own name (my work). Email is optional, for people who approve only occasionally. The task links to its subject, so no URL is needed.

&nbsp;

### Testing it: the walkthrough

**A process is hard to test by reading the rules:** it takes several people, in order, and a deadline that's days away. So the build writes a walkthrough for each process with tasks or timers: `docs/requirements/<process>/walkthrough.md`, linked from the readme.

It's a numbered script, one step per hand-off:

- **who logs in** (passwords are all `p`), which page and row, and which button;
- **what you'll see,** including the refusals (a second claim, Reject with no comment, Mark Paid before approval);
- **"What did this show?"** at the end, naming the rules at work.

**The build checks it** before finishing: it copies the database, does each step through the API as that user, corrects any "You'll see" that's wrong, and restores the copy.

&nbsp;

### Simulating an escalation

**Nobody waits 2 days.** In development (`APILOGICPROJECT_TIMER_DEBUG = true` in `config/default.env`), debug services set one task's deadline into the past and run its timer on that task only:

```bash
curl "http://localhost:5656/timers/debug/approval_escalation"                   # the tasks it could escalate
curl -X POST "http://localhost:5656/timers/debug/approval_escalation?key=4"     # escalate task 4 now
```

Add `-H "Authorization: Bearer <token>"` when security is on. The first change saves a copy of the database (`database/db_before_timer_debug.sqlite`), to restore it afterwards.

**Or ask the AI: "simulate a missed deadline".** It lists the tasks, asks which one, warns that the data will change, and runs the POST. Then it tells you who to log in as and what you'll see, such as "log in as pat: task 4 is in the sales director's queue, with a new Respond By". The walkthrough's deadline step points here, and Behave tests use the same POST. See [Timers](Logic-Type-Timer.md#testing-without-waiting).

&nbsp;

### What this is not

This is **light workflow**: tasks, queues and deadlines on your data. It doesn't model control flow (diagrams of steps, parallel branches and joins), long-running orchestration across systems, or a process designer. For those, use a workflow product, which can call this system's API; the rules still guard the data.
