<!--
Audience: senior architects, industry analysts, dev managers.
Landing page for the Modernization section: the idea, the steps, large systems (process by process, database, migration), why rules, and the two experiments.
Pages: Tech-Modernization-Automation.md (controlled sample, demo_eai), Tech-Modernization-ERPNext.md (ERPNext credit control).
-->

<style>
  .md-typeset h1,
  .md-content__button {
    display: none;
  }
</style>

# Modernization Overview

!!! pied-piper ":bulb: A *tech port* moves legacy systems to a new stack, with the business logic still *buried in code.*  <br>&emsp;&nbsp;A *modernization* recovers the requirements as *rules* you can read, trust, and maintain."

    An AI rewrite is a port too, only faster: it recovers the requirements, then buries them again in new procedural code, and the documentation drift starts over.

    Modernization is three steps:

    1. **Recover:** use AI to extract the requirements from the legacy system
    2. **Rebuild:** use GenAI-Logic to rebuild the system with declarative rules: spreadsheet-like statements such as `balance <= credit_limit`, run by an engine on every commit
    3. **Review:** a person confirms the judgment calls the AI recorded where the requirements stopped

    The result is rules you can:

    * **read:** rules are far more concise than the code they replace ([~40x in our credit-check comparison](https://github.com/ApiLogicServer/basic_demo/blob/main/logic/procedural/declarative-vs-procedural-comparison.md){:target="_blank" rel="noopener"}), and the engine manages the dependencies
    * **trust:** rules run automatically at commit time: every transaction source, every path, no bypass
    * **maintain:** rules are self-ordering, so you add a rule without execution-path archaeology and trust it will run, in the right order.  [More on why rules](Tech-Modernization-Automation.md#why-rules){:target="_blank" rel="noopener"}

The process also produces documents for managing it:

* The ad-libs report lists every judgment call the AI made, so a person can confirm them
* The Requirements Traceability Report lists the extracted requirements and their rules, plus the tests the system created, and confirms which rules ran (to see an example, [click here](Behave-Logic_Report-bd-eai.md){:target="_blank" rel="noopener"})

The rebuild covers the database, API, messaging, security, and business logic.  It does not address deployment or database migration.

We have run this three times: twice on small systems, and once process by process on an open-source ERP with more than 500 tables.  The results are encouraging.  We have not shown that a rebuild behaves the same as the original -- see [what we can and cannot say](#what-we-can-and-cannot-say).

&nbsp;

## The Basic Process

![Legacy to requirements to modernized system](images/articles/Modernization/modernization_overview.svg){: style="height:500px"; align=right }

Three steps:

**1. Recover.**  AI reads the legacy code and writes down what it does, in plain language: the data, the business rules, the integrations, the security.  The result is a requirements document.  It describes what the code does, which is not always what the business meant, so a person can read it.  It often records behavior nobody had written down.

* Note: we recommend the GenAI-Logic extractor over a plain AI summary ([why](#appendix-why-this-command-and-not-just-asking-the-ai))

**2. Rebuild.**  The requirements go to GenAI-Logic, which builds a new system from them: the database and API, messaging, declarative rules for the business logic, tests generated from the rules, logic diagrams, and a Requirements Traceability Report that shows each requirement beside the rules and tests that implement it.  The AI follows a short script, one line per task.

**3. Review.**  Wherever the requirements left a gap that AI had to decide, it records the decision in an *ad-libs* report, with the ones a person must check marked.  The more the AI infers, the more this list matters.  A person decides each item.

For more on the automated reports, see ["What did AI Build"](Tech-RTP.md){:target="_blank" rel="noopener"}.

&nbsp;

### One shot, or by process?

The three steps run one of two ways, depending on the size of the system:

- **Small system: one shot.**  Recover the whole system, rebuild it, review it.  The [Sample Reference System](#sample-reference-system) below is an example.
- **Large system: by process.**  Recover, rebuild and review one business process at a time, each added to the same rebuilt system.  See [Large systems: by process](#large-systems-by-process).

**Where the line falls.**  A rule of thumb: if one person could read all the legacy logic in an afternoon, do it in one shot.  Roughly:

- one business area, or a few closely tied ones
- about 15 to 20 tables carrying logic
- about 30 requirements or fewer
- a few thousand lines of triggers, procedures and handlers

Beyond that, go process by process.  Two signs point to processes even for a smaller system: several posting procedures, each with its own set of checks (complete an order, complete an invoice, process a payment), and parts with different business owners, each of whom reviews and decides their own items.

For a small system, the two give nearly the same result.  The rules are the same either way: they do not depend on order, and the engine combines them.  The differences:

- **Processes cost some rework on shared values.**  A value written by several processes (a customer's credit used: orders, invoices, payments) is designed once in one shot.  Process by process, an early process builds part of it and a later one takes it over, which can change the earlier process's tests and raise a decision for you.
- **One shot has less overhead**: one recovery, one rebuild, one set of reports, no regression runs between processes.
- **Processes keep large rebuilds complete and reviewable.**  The larger the rebuild, the more likely a requirement is missed, and the longer the list of decisions to review.  A process has fewer of both.

To do a small system in one shot, take the whole system as the scope when the AI asks (step 1 under [Large systems](#large-systems-by-process) has the command), and still name its processes: the rules are filed by process (`logic/logic_discovery/<process>/<use case>/`), so the system is ready to grow by process later.

&nbsp;

## Sample Reference System

The source is `demo_eai_legacy`: an order-entry system with business logic in procedural code (SQLAlchemy session hooks), a REST API, Kafka, and Keycloak security, with its documents removed [^1].  The full experiment is [here](Tech-Modernization-Automation.md){:target="_blank" rel="noopener"}.

It is modernized with two commands, in `samples/modernization/demo_eai/sequence.txt`.  Our run of each is included in your Manager, so you can open each step's result:

| Step | Command | Open |
|---|---|---|
| 1. Recover | `extract requirements from samples/modernization/projects/demo_eai_legacy as demo_eai_modernized, process order_entry` | `samples/modernization/demo_eai/demo_eai_modernized_modernization/order_entry/requirements.md` (the recovered requirements) |
| 2. Rebuild | `run demo_eai_modernized_modernization/order_entry/create_script.txt` | `samples/modernization/projects/demo_eai_modernized`: the rules in `logic/logic_discovery/`, and `docs/requirements/Requirements Traceability Report.md` |
| 3. Review | | `demo_eai_modernized/docs/requirements/order_entry/ad-libs.md` (the decisions for review) |

![sequence.txt: the extract command writes the requirements package; the run command builds the project from it](images/articles/Modernization/modernize_1_shot.png)

*Left: what you type (`sequence.txt`), and what each command produced.  Right: the build script the extraction generated.*

&nbsp;

### 1. Recover

The legacy code holds the policy in procedural session hooks.  An excerpt:

![legacy logic](images/articles/Modernization/extract.png)

The extraction read the code and wrote down what it does, in plain language, with the source of each requirement.  An excerpt of the recovered requirements:

> **R6. Customer balance.** A customer's `balance` = the sum of the `amount_total` of their orders that are not shipped (`date_shipped` is null). It adjusts when an order's total changes, when an order is shipped or unshipped, added, deleted, or moved to another customer (both customers adjust).<br>
> **Pattern:** sum (with a condition).<br>
> *Source:* `app/logic.py` lines 45–47, 55–56, 67, 76–81.
>
> **R7. Balance may not exceed the credit limit.** After every change that affects it (an order or item change, or a change to the customer's `credit_limit`), a customer's `balance` must not exceed their `credit_limit`. The whole transaction is rejected with the message `<name>: balance <balance> exceeds credit limit <credit_limit>` (HTTP 400).<br>
> **Pattern:** constraint.
>
> **Finding:** a customer with a **null `credit_limit`** cannot take an order: `balance > None` raises a Python `TypeError` (`app/logic.py` line 84), an HTTP 500, not a credit message.
>
> **🔴 Decision for the build:** null `credit_limit`: no limit, or a limit of 0? The legacy crashes, so it gives no answer.

Plain statements of behavior, with no code.  The same folder holds what the rebuild needs: the message formats, the tables, sample data, and the build script.

&nbsp;

### 2. Rebuild

The extraction generated the build script (on the right, above); the second command runs it.  The AI turns each requirement into rules, and asks the decisions the extraction left open.  The credit policy, which was procedural code in the legacy system, becomes:

```python
Rule.copy(derive=models.Item.unit_price, from_parent=models.Product.unit_price)  # R1
Rule.formula(derive=models.Item.amount, as_expression=lambda row: D(row.quantity) * D(row.unit_price))  # R2
Rule.sum(derive=models.Order.amount_total, as_sum_of=models.Item.amount)  # R3
Rule.sum(derive=models.Customer.balance, as_sum_of=models.Order.amount_total, where=lambda row: row.date_shipped is None)  # R6
Rule.constraint(validate=models.Customer, as_condition=lambda row: row.credit_limit is None or row.balance <= row.credit_limit,
                error_msg="{row.name}: balance {row.balance} exceeds credit limit {row.credit_limit}", name="credit_limit_check")  # R7
```

The extraction took 3 minutes of AI time; the build, 9: 11 rules, 36 of 36 test scenarios passing, Kafka tested live.

&nbsp;

### 3. Review

Where the requirements stopped, the AI decided, and recorded each decision in the ad-libs report.  A person confirms each one.  An excerpt:

<!-- TODO (Val): ad-libs excerpt image from samples/modernization/projects/demo_eai_modernized/docs/requirements/order_entry/ad-libs.md -->
![Ad-libs report excerpt: decisions the AI made beyond the requirements](images/articles/Modernization/ad_libs_excerpt.png)

*Decisions for review, for example: the `sales` role now comes from the token, not a configured username [^3]; a missing customer is rejected with LogicBank's message, not the legacy one.*

&nbsp;

#### Governance

The requirements to rules report (for the full report, [click here](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/manager/samples/modernization/projects/demo_eai_modernized/docs/requirements/Requirements%20Traceability%20Report.md){:target="_blank" rel="noopener"}) documents each requirement, a set of tests, and rules that ran for each test:

![Rules Rpt](images/articles/Modernization/rules-rpt.png)

&nbsp;

## Large systems: by process

A real ERP has hundreds of tables.  You do not recover it all at once; you modernize it one **business process** at a time (order to cash, procure to pay, payroll), each recovered, rebuilt and reviewed before the next.

The work is organized the way business logic has long been organized:

| Level | Example | In the rebuilt system |
|---|---|---|
| **Process** | Order to Cash | a folder of use cases |
| **Use case** | Place Order | a folder of requirements |
| **Requirement** | Check Credit | a file, traced in the report |
| **Rule** | `balance <= credit_limit` | a line in that file |

Each process is a small, complete deliverable: its requirements, rules, tests and traceability report.  A typical process covers a few percent of a large system.  Many tables need no process at all: plain maintenance tables come with the API and admin app.

**Processes compose without glue code.**  A later process adds rules to tables an earlier one already uses (payments change the credit balance that order entry checks).  The rule engine orders and combines them.  With procedural code, each new process would edit the code paths of the last.

**The database stays the legacy database, plus additions.**  The rebuilt system keeps the legacy tables, keys and column names.  It adds what rules need: columns for derived values (totals, balances), foreign keys the legacy code assumed but never declared, and indexes.  Any other change is a decision a person makes and records.  Each process adds its tables to the rebuilt system and its columns to the database.

**Develop and test on SQLite, deploy on the server database.**  A SQLite subset of the legacy schema (the same tables, columns, names and keys) is enough to rebuild and test each process.  It is generated from the legacy schema definition where one exists.

**Migration is a separate project.**  Putting a process into production on the shared database means turning off the legacy logic it replaces (triggers, procedures) and moving every program that writes its tables (screens, imports, batch jobs) to the new API, since the rules run in the new system, not in the database.  The rebuild records what that requires for each process; carrying it out is not addressed here.

&nbsp;

**How to run it.**  Work in the Manager, with your AI assistant, from the Manager's root folder.  The names and commands below are from a real run, three processes of an open-source ERP; its scripts are in your Manager under `samples/modernization/erp/` (see its `README.md`).  The commands use two names you choose:

- `<project>`: a short name for the system you are building, for example `erp_project`[^2].  It names the project you are building (`<project>/`) and its package of recovered requirements (`<project>_modernization/`).  Use the same name for every process.
- `<process>`: a business process, for example `order_to_credit`.  Each process is recovered and rebuilt on its own.

For a project named `erp_project`, after three processes, the Manager holds:

```
erp_project_modernization/    recovered requirements: one folder per process (not a project)
    README.md                     the process order, and every column or table added to the legacy schema
    order_to_credit/              requirements.md, tables, schema additions, sample data, create_script.txt
    invoice_to_credit/
    invoice_to_cash/
erp_project/                  the rebuilt system: one project, growing by process
    logic/logic_discovery/order_to_credit/      the rules, by process > use case > requirement
    logic/logic_discovery/invoice_to_credit/
    logic/logic_discovery/invoice_to_cash/
```

The roadmap, as it looks in the IDE.  On the right, `sequence.txt`: the commands you type.  On the left, what they produce.  The numbers match the blocks in `sequence.txt`: for each process, its extract line (a) reads the legacy source and writes the process folder under `erp_project_modernization/`; its run or add line (b) builds it into the project `erp_project`.  Process 1 is run, which creates the project; each later process is added to it.

![Modernizing one process at a time: the legacy source, one extracted package per process, and the project they build](images/articles/Modernization/modernize_each_process.png)

&nbsp;

### 0. Prepare: the legacy source

Put the legacy source on your machine, once.  The AI reads it as files; it needs no running legacy system and no production data.

- **Get the source of the version you run in production**: clone or unzip it into a folder of its own, outside the Manager (for example `~/dev/legacy/erp`).  That folder is the `<legacy source path>` below.  The AI never changes it.
- **Include the database logic.**  Much of a legacy system's logic is in the database: table definitions, triggers, stored procedures.  If the source tree has them (as DDL or as schema files), you are done.  If they exist only in the database, export the schema without data into that folder, for example `pg_dump --schema-only`, or your database's "generate scripts" tool.
- **Include everything that holds logic**: application code, screen and UI scripts (allocation often lives in the browser), scheduled jobs, and configuration data such as document types.  When in doubt, include it: the AI reads only what the process needs.
- **Optionally, add the folder to your workspace** (VS Code: File > Add Folder to Workspace), so the AI can browse it without asking for access each time.

&nbsp;

### 1. Recover a process

Tell the AI:

```
extract requirements from <legacy source path> as <project>, process <process>
```

for example, `extract requirements from /path/to/legacy/source as erp_project, process order_to_credit`.  The AI first agrees the scope with you (which business process, which tables), then reads the code and writes the recovered requirements, with everything the rebuild needs, to a new folder `<project>_modernization/<process>/`.  It ends by telling you the command for step 2.

We recommend this command over just asking the AI: see [why](#appendix-why-this-command-and-not-just-asking-the-ai).

Don't know the process names yet?  Leave the process out:

```
extract requirements from <legacy source path> as <project>
```

The AI surveys the legacy code and proposes the candidate processes (what each does, its tables, what it depends on, and which to do first), lists them in `<project>_modernization/README.md`, and asks which to extract.  For later processes, that README is where you find the names.

&nbsp;

### 2. Rebuild

Start a new AI session (the folder is the complete hand-off; nothing else carries over), and tell the AI:

- first process, which creates the project `<project>/`:

    ```
    run <project>_modernization/<process>/create_script.txt
    ```

- each later process, which adds to that project:

    ```
    add <project>_modernization/<process> to project <project>
    ```

Adding a process also runs the tests of every earlier process, so you see at once if the new rules changed their behavior.

The ERP run, in `samples/modernization/erp/`: `sequence.txt` is what was typed, the six commands in order.  The `create_script.txt` in each process folder is what the extraction generated and the run or add line executed; their comments say what each process takes over from the earlier ones.

&nbsp;

### 3. Review

Read the project's `docs/requirements/<process>/ad-libs.md` and decide each marked item.

&nbsp;

## Vibe User Interfaces

The process above will create a server, including API and Logic, and a default "Admin UI".  Use [Vibe tools](Admin-Vibe-Sample.md){:target="_blank" rel="noopener"} to recreate user interfaces.  You can put them in the same project.  Be sure to remind API to access data via the API.

Many such tools can create apps from screen shots or code of your existing apps.

&nbsp;

## The experiments

Three experiments, each run once.  The first two have their own pages, each ending with an assessment of what that experiment does and does not show.

&nbsp;

### Controlled sample

[An order-entry system](Tech-Modernization-Automation.md){:target="_blank" rel="noopener"} that AI built for the experiment, with its documents removed: the Sample Reference System above.  The policy is a customer's balance against a credit limit, shipping messages, and partner orders.  It tests the process under controlled conditions, with a reference implementation to compare against.  The rebuild starts from a sample database.

**Result:** 8 rules, 35 of 35 scenarios passing, 6 decisions for review.

&nbsp;

### ERPNext

[The credit control in ERPNext](Tech-Modernization-ERPNext.md){:target="_blank" rel="noopener"}, an open-source business application we did not write.  The policy is a customer's credit limit, enforced on four kinds of document with different bypass logic.  It tests the process on real, unfamiliar, framework-heavy code, checked against the repository's own tests.  The rebuild starts from an empty database: the AI designed the schema.

**Result:** 32 rules, 52 scenarios passing, 12 decisions for review.

&nbsp;

### A large ERP, by process

An open-source ERP we did not write: Java, with most of its business logic in the database (582 tables, about 80,000 lines of triggers and procedures).  It tests the large-system procedure: three business processes recovered and rebuilt one at a time, each in its own pair of sessions (order entry with credit checking, invoicing, and applying payments to invoices), with every earlier process's tests re-run as each new one was added.  The rebuild keeps the legacy schema.

**Result:** 23 tables (about 4% of the system), 72 requirements, 129 rules, 179 of 179 scenarios passing.  Each process took about half an hour of AI time; the review of its decisions took longer.  The extraction found logic in places a summary of the server code would miss (payments applied to invoices only in a browser script), and the rebuilds drove improvements to the rule engine (checks on a document's completion, allocation over two rows).  The process scripts and results are in your Manager under `samples/modernization/erp/`, for reading: the legacy system and its recovered requirements are not included.

&nbsp;

## What we can and cannot say

It is hard to predict how this will go on your system.  The variety of legacy systems is virtually infinite: languages, frameworks, age, size, quality, how much of the policy lives in code, in the database, or in people's heads, and how well it is tested.  Three experiments tell us what happened in those three cases.  They do not tell us what to expect in yours.

What we can say:

- The process ran end to end every time, and produced a governed system: rules, tests, a traceability report, and a list of decisions for review.
- Extraction recorded behavior nobody had written down, and the review list surfaced places where the AI had guessed.
- The more the AI infers (an empty database, a vague requirement), the more the ad-libs report matters.

What we cannot say:

- That the rebuilt system behaves the same as the original.  All three used the same family of AI assistants end to end, and we compared against the recovered requirements and, for ERPNext, the repository's tests by reading.  We did not run the original and the rebuild side by side.
- That it scales to a whole system.  The [process-by-process](#large-systems-by-process) run covered three processes, about 4% of the ERP's tables; the whole system would be some 40 to 75 processes.  Each experiment was run once.
- That it works on the oldest code (COBOL, fourth-generation languages).  The oldest source here is an ERP whose design dates from the 2000s.
- That it covers deployment or database migration.  Neither is addressed here.

The test we would most like to see is an older, messier codebase, recovered independently by a second model, with the results compared.  If you have one, that is the experiment worth running.

&nbsp;

## Appendix: Why this command, and not just asking the AI?

Any AI assistant will summarize legacy code if you ask it to ("what are the business rules in this code?"), and you can do the recovery that way.  We recommend the command, because it runs the extraction with the Manager's context engineering: a guide the AI follows, built from earlier extractions.  It makes four differences:

- **It looks where logic hides.**  Not only triggers and procedures, but posting procedures thousands of lines long, application event handlers, scheduled jobs, configuration data, and screen scripts.  In one ERP, the rule that applies a payment to the oldest invoices ran only in the browser; a summary of the server code does not contain it.
- **It names each rule's pattern** (a total, a check on completion, an allocation, a summary created on demand), so the rebuild uses the matching rule instead of writing procedural code.  An unnamed allocation tends to come back as a loop someone must read to recognize.
- **It cites its sources and separates fact from decision.**  Each requirement names the file and lines it came from; surprising legacy behavior is recorded as a finding; questions only you can answer are marked as decisions, not guessed.
- **It produces the hand-off.**  Tables, schema additions, sample data and the rebuild script, in the folder the rebuild uses, so it runs in a fresh session with nothing else carried over.

[^1]: We built the **[legacy system](https://github.com/ApiLogicServer/ApiLogicServer-src/tree/main/api_logic_server_cli/prototypes/manager/samples/modernization/projects/demo_eai_legacy){:target="_blank" rel="noopener"}** using "native Claude" ***without GenAI-Logic***, from the same requirements as **[Basic Demo EAI](Sample-Basic-EAI.md){:target="_blank" rel="noopener"}** (so, with code not rules).  We then removed the docs.

[^2]: The `_project` suffix in our examples is only for clarity; any name works.

[^3]: This sort of thing happens: correct code that quietly widens access.  In one of our runs, the legacy system treated a user as sales through a workaround (a configured username, because its Keycloak realm had no sales role), so that user saw only some customers.  The rebuild took the role from the login token, as it should, and the user then saw every customer.  Nothing failed and no test caught it; the ad-libs report said so.  Another run may raise different items, which is why the report is worth reading every time.
