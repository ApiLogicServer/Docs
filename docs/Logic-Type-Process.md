---
title: Process (Tasks)
version: 1.02 (12/23/2026) - TL;DR: built from two primitives, actions and a timer
         1.01 (12/23/2026) - What's guaranteed (the guards, each with its rule)
         1.00 (12/23/2026) - first version
---

!!! pied-piper ":bulb: TL;DR - Process: approvals as tasks, built from rules"

    "When an Order over 1,000 is submitted, it goes to the sales managers for approval, to respond within 2 days" is a **task**: work waiting for a person, in a team queue, with a deadline.

    **There is no process engine.** A process is built from two primitives:

    - **Actions:** a [state rule](Logic-Type-State.md). Its transition rows route each action (Submit goes to approval over 1,000, else to the warehouse), and allow it only from the right state.
    - **A [timer](Logic-Type-Timer.md):** it requests an action when a deadline passes, a button press nobody made.

    Everything else is rules you already have. A task is a row with its own state and actions (claim, release, approve, reject); constraints guard who may act, formulas record what happened, and an event links the task to its subject.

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

### What's guaranteed

**A task is the record of who decided what,** so the ways around it are closed. Each promise is a rule, checked at commit on every path (Admin App, API, message, AI agent), not a check in a screen:

| Guarantee | Enforced by |
|---|---|
| **A task is created only by the process** (the Order reaching Awaiting Approval), never posted directly | a constraint: a new task must be inserted by a rule |
| **Only the task's team can claim it** (sales managers, or the director once escalated) | a constraint on Claim: the user has the task's role |
| **Only one person holds it,** and only the holder can approve, reject or release | the state rule (Claim only from Queued, even if [two people press it at once](Logic-Type-State.md#two-people-at-once)), and a constraint on those actions: the user is the holder |
| **Who holds it, the team and the deadline change only by actions,** not by editing the row | a constraint: those columns change only on Claim, Release or Escalate |
| **The decision is recorded as it was:** who, when, why, and the amount approved | formulas set on the decision, and Reject needs a comment (`Rule.required`) |
| **Escalation happens only when the deadline passes** | a constraint on Escalate: only the timer may request it |
| **The Order is approved only through its task,** not by editing the Order | a constraint on the Order's Approve and Reject: only from the task |
| **The Order ships only once approved** | the Order's own transitions (Ship only from Ready to Ship) |
| **Cancelling the Order withdraws its open tasks,** and only that withdraws them | an event on the Order's Cancel; a constraint on Withdraw |

**See them refuse** in the sample's walkthrough: a task created directly, a second claim, the wrong team claiming, the Order approved without its task, Reject with no comment, acting on someone else's task, a second escalation, and Cancel on a shipped Order.

**The build checks these too.** For every task table, it lists the constraint for each guarantee before it finishes, and writes any that are missing, or flags the gap for your review. The tests use the buttons, so a missing guard would otherwise pass every test.

&nbsp;

### Controls you didn't ask for

Requirements for an approval rarely say what happens if the Order changes afterwards, or if people approve their own requests. So these are built in:

- **An Order is locked once it's submitted:** its Items and customer can't change
- **You can't approve your own request**
- **The record can't be rewritten:** who asked, who decided, when and why
- **Only an admin changes the controls:** limits, settings and the process itself

Each is a rule, so it holds on every path. Each is also listed in `ad-libs.md` as an assumption. To change one, say so in your requirements, for example "managers may approve their own Orders under 500".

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
