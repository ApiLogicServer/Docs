---
title: Timers
version: 1.01 (12/23/2026) - What's guaranteed: downtime, once only, failures, clusters, the clock
         1.00 (12/23/2026) - first version
---

!!! pied-piper ":bulb: TL;DR - Timers: when a deadline passes, request an action"

    Rules react to changes. **A deadline passing is not a change,** so something has to notice it: a timer. Typical requirements are "escalate if not decided in 3 days" and "notify the customer when an order is 30 days past due".

    **A timer only requests an action;** the rules do the rest, exactly as when a person presses the button. Timers are a project component, in the `timers/` folder next to `logic/` and `api/`, not a LogicBank rule.

    See it in the sample: [Process](Sample-Basic-Process.md) (an approval escalates when nobody decides in time).

&nbsp;

### Declare a Deadline Timer

Put a `.py` file in `timers/` (subfolders by process are fine) with a `declare_timers()` function. It's found at startup, like logic discovery.

```python
from database import models
from timers.system.deadline_timer import DeadlineTimer

Task = models.SysTaskOrderApproval

def declare_timers():
    DeadlineTimer(name="approval_escalation", every="1h",
                  table=Task, deadline="respond_by",
                  condition=lambda q: q.filter(Task.task_status.in_(['Queued', 'Claimed']),
                                               Task.escalated_on == None),
                  action="escalate", action_attribute="task_action",
                  description="Approvals not decided by their Respond By date: escalate to the sales director")
```

Every hour, it finds the tasks whose `respond_by` has passed and that meet the condition, and requests `escalate` on each one, one transaction per row. The task's [state rule](Logic-Type-State.md) and other rules then assign it to the sales director and set a new deadline.

**Store dates, never flags or ages.** `respond_by` is a date; "is late" or "days overdue" would be wrong tomorrow. The condition makes sure each row is acted on once.

A plain **`Timer(name, every, calls=...)`** calls any function on a schedule, such as pulling exchange rates or a nightly export. For a deadline in a requirement, use `DeadlineTimer`.

&nbsp;

### What's guaranteed

- **Nothing is missed when the server is down.** A timer looks for deadlines that have *passed*, not ones passing right now. After a restart, each timer runs at the first check, and handles every row whose deadline passed in the meantime.
- **Each row is acted on once.** The condition excludes rows already handled (above: `escalated_on == None`), and each row is re-read with the condition just before its action.
- **A failure affects one row, and is retried.** Each row is its own transaction. If the action is refused (a rule rejects it) or fails, that row is rolled back and logged, and the next run tries it again. The other rows go ahead.
- **The rules still decide.** The timer only requests the action, so the same state rule and constraints apply as when a person presses the button.
- **No double runs in a cluster,** when set up as in [Clusters and production](#clusters-and-production) below.
- **One clock.** Timers, formulas and constraints all read the time from `now()` and `today()` (`timers.system.timer`): the server's local time, with no time zone. Run every server in the same time zone; containers are usually UTC.

&nbsp;

### Running timers

**`TIMER_MODE`**, in `config/default.env`. **The default is for development and test,** on one server:

- **`in_process`** (the default): a thread in the server checks the timers every minute (`TIMER_CHECK_SECONDS`).
- **`external`** (clusters and production): nothing runs in the server. A scheduler calls `POST /timers/run/<name>`.
- **`off`.**

&nbsp;

### Clusters and production

With several workers or replicas, **`in_process` would start a thread in each one,** so a timer would run several times. Instead:

1. **Set `TIMER_MODE=external` on every replica.**
2. **Schedule each timer in your scheduler,** such as a Kubernetes CronJob or GCP Cloud Scheduler: one entry per timer, calling `POST /timers/run/<name>` on its `every`. The scheduler decides when; `POST /timers/run` (run whatever is due) is refused in this mode, because each server only remembers its own runs.
3. **Give the scheduler a login** when security is on: a service account, with its token in a secret.

For example, a daily timer as a CronJob:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: past-due-orders}
spec:
  schedule: "0 2 * * *"                 # daily, 02:00
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: run
              image: curlimages/curl
              args: ["-fsS", "-X", "POST", "-H", "Authorization: Bearer $(TIMER_TOKEN)",
                     "http://<service>:5656/timers/run/past_due_orders"]
              env: [{name: TIMER_TOKEN, valueFrom: {secretKeyRef: {name: timer-credentials, key: token}}}]
```

**Overlapping runs are safe** (a manual call, a retry): each row is re-read with the condition and locked before its action is requested, and a row another run holds, or that no longer qualifies, is skipped. **Run ids include the host** (`past_due_orders@2026-12-23T02:00:00/<pod>`), so the logs tell replicas apart.

&nbsp;

### Testing without waiting

In development (`APILOGICPROJECT_TIMER_DEBUG = true`), a debug service sets one row's deadline into the past and runs the timer on that row only:

```bash
curl -X POST "http://localhost:5656/timers/debug/approval_escalation?key=4" -H "Authorization: Bearer <token>"
```

It saves a copy of the database first. You can also ask the AI to **"simulate a missed deadline"**: it asks which row, does the above, and tells you who to log in as and what you'll see. Behave tests use the same POST.

&nbsp;

### Logging

Timer runs are in `logs/timers.log`, and in `logs/als.log` with the logic they caused. The logic log shows `user=timer, run=<name>@<time>` on each transaction a timer started.

&nbsp;

### Related

- [Process (Tasks)](Logic-Type-Process.md): the deadlines on a task.
- [Transitions (States)](Logic-Type-State.md): the action a timer requests.
