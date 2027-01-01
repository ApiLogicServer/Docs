---
title: Building from Requirements
Description: How GenAI-Logic builds a system from your requirements, and changes it when they change - what happens, step by step, and the report that shows it happened.
---

You describe what you need, in your own words, and AI builds it: the database, the rules, the API, the Admin App and
security. When a requirement changes, you edit it, and the same build changes only what is affected. This page shows the
steps you will see, for both, and the report each build writes.

&nbsp;

## Where you start

| You have | Say, in your AI assistant (in the Manager) |
|---|---|
| **An idea, no database** | "Create a system named *crm* from *requirements.md*", or paste the requirements |
| **An existing database** | "Create project *crm* from *my.sqlite*", then "implement reqs" |
| **An existing project** | Edit `docs/requirements/<name>/requirements.md`, then "implement reqs *name*" |
| **Not sure yet** | "I'd like to discuss a new system": the AI interviews you, and writes the requirements with you |

**The command line:** with an existing database, `genai-logic create --project_name=crm --db_url=...` makes the project
(API, Admin App, models) in seconds, with no AI. Add the logic afterwards with "implement reqs".

&nbsp;

## Create a system

```mermaid
flowchart TD
  Req([Your requirements]) --> Start{Where you start}
  Start -->|An idea, no database| Starter[Create the project<br>from a starter database]
  Start -->|An existing database| FromDB[Create the project<br>from your database]
  Starter --> Ask
  FromDB --> Ask
  Ask[Ask about the decisions<br>that shape it] --> Model{Data model}
  Model -->|No database| Design[Design every table]
  Model -->|Your database| Add[Add only what the<br>requirements need]
  Design --> Derived
  Add --> Derived
  Derived[Add the derived columns<br>the rules fill] --> Rules
  Rules[Write the rules,<br>one file per requirement] --> Seed[Load sample data,<br>if no database]
  Seed --> Check[Smoke-test the rules]
  Check --> Guesses[List the guesses]
  Guesses --> Summary[Write the summary<br>and walkthrough]
  Summary --> Offer([Offer to walk you<br>through the guesses])
```

What each step means:

- **Ask about the decisions that shape it.** Before building, the AI asks about the guesses that would shape the system:
  first the process (when a workflow starts, its states, who decides, what a rejection does), then the tables (a lookup
  or a text column, a link table, kinds of things). How much it asks is your choice: see *How much the AI asks*, below.
- **Data model.** With no database, it designs every table: lookups, settings (rates and limits you can change without
  code), states, work queues for approvals. With your database, it adds only what the
  requirements need (a column, a foreign key, a state table), and keeps your data.
- **Add the derived columns.** Sums, counts and formulas store their results in columns: a customer's balance, an
  order's total, a count of open items. A data model drawn from the requirements' nouns misses them, and a rule with
  nowhere to store its result cannot be written. So before writing any rule, the AI reads every requirement, lists
  each column the rules will fill, and adds the ones the tables lack. The creation report lists each column, with the
  rule that fills it.
- **Write the rules.** One file per requirement, named after it, whose first lines are the requirement's own words.
  Rules, not procedural code: sums, counts, formulas, constraints, states and events.
- **Load sample data.** With no database, it loads sample data through the rules, so totals like a balance are
  computed, not typed in. Your own database keeps its data.
- **Smoke-test the rules.** It starts the server and tries each requirement through the API, once. This is a quick
  check during the build, not the test suite (see *Tests and traceability*).
- **List the guesses.** Everything it decided that your requirements did not say, in `ad-libs.md`: 🔴 for you to review,
  🟡 for standard patterns.
- **Write the summary and walkthrough.** The project's readme opens with what this system does. A system with a process
  (approvals, work queues) also gets a walkthrough: who logs in, what they press, what they see.
- **Offer to walk you through the guesses.** One at a time, as questions; each answer goes back into the requirements.

&nbsp;

## Change a system

```mermaid
flowchart TD
  Edit([You edit a requirement]) --> Find[Find the rules the<br>requirement already has]
  Find --> Ask[Ask about the decisions<br>that shape it]
  Ask --> Model[Data model: add only what<br>the change needs]
  Model --> Derived[Add the derived columns<br>the rules fill]
  Derived --> Rules[Write the rules:<br>change only what changed]
  Rules --> Check[Smoke-test the rules]
  Check --> Guesses[List the guesses]
  Guesses --> Offer([Offer to walk you<br>through the guesses])
```

The same build, with two differences:

- **Find the rules the requirement already has.** By the requirement's own text, wherever the file is now, even if you
  renamed or moved it. A requirement that an existing rule already covers gets no second rule: it is linked to that one.
- **Change only what changed.** The rules of other requirements, and the decisions you made earlier, are left alone.

&nbsp;

## How much the AI asks

One setting, in the Manager's `system/style-guide.yaml` (`questions:`). Words in your requirements win over it ("don't
ask me anything", "interview me about the approval").

| Setting | What happens |
|---|---|
| **full speed ahead** | No questions: it builds, lists its guesses, and offers to walk you through them |
| **key decisions** | A few questions first, on what would shape the process and the tables; everything else is listed |
| **interview** | It works out the requirements with you before anything is built |

&nbsp;

## Tests and Traceability

When you ask ("create the diagrams, tests and report"):

- **Diagrams:** one per requirement, showing its rules and the data they read.
- **Tests:** a test plan first (one row per rule), then the tests, run against the server.
- **The Requirements Traceability Report:** each requirement, its rules, the tests that ran them, and the result.

More: [creating tests from your rules](Behave-Creation.md), [running them, and the report](Behave.md), and a [sample report](Behave-Logic_Report-bd-eai.md).

&nbsp;

## The creation report

Every build writes `docs/requirements/project_creation_report.md`, with one section per step of the charts above, so you
can check what happened. It opens with the chart itself, with the path this build took highlighted.

An excerpt, from a CRM built from one page of requirements (no database; the questions setting was *key decisions*):

!!! example "project_creation_report.md (excerpt)"

    **Where you start:** an idea, no database (a starter database).

    **Ask about the decisions that shape it:** 3 questions, answered before the build: people are one Staff table; an
    opportunity's contacts are a link table, each from the opportunity's company; deal type is a lookup.

    **Data model:** 18 tables, including lookups for statuses, a billing state with its transitions, and an approval
    work queue. Sample data: companies, contacts, and opportunities in each state.

    **Write the rules:** 53 rules in 6 files, one per requirement.

    **Smoke-test the rules:** the server started; the approval was tried through the API by each user.

    **List the guesses:** 11 to review (eg when the approval starts, who gets the email), 17 standard patterns.

    **Write the summary and walkthrough:** the readme's summary, and a walkthrough of the approval.

    **Tests and traceability:** 50 tests, all passing; the traceability report shows all 6 requirements implemented and tested.

&nbsp;

## More

- [Executable Requirements](Exec-Reqmts.md): the notations you can write requirements in, iterating on them, and integrations
- [From an Existing Database](Project-Existing-DB.md)
- [The Manager](Manager.md): the workspace where you create systems
