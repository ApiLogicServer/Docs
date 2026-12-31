---
hide:
 - title
---
<style>
  .md-typeset h1,
  .md-content__button {
    display: none;
  }
</style>

!!! pied-piper ":bulb: TL;DR - Create Project From Existing Database"

    The `genai-logic create` CLI command creates a customizable / executable API Logic Project **from an existing database,** providing:

    * **A [JSON:API](API.md){:target="_blank" rel="noopener"} -** Endpoint for each table, with filtering, sorting, pagination, optimistic locking, including __related data access__, based on relationships in the models file (typically derived from foreign keys)

    * **[An Admin App](Admin-Tour.md){:target="_blank" rel="noopener"} -** multi-page, multi-table, with automatic joins

    It takes seconds and needs no AI. Then add your logic: say "implement reqs" with your requirements ([Building from Requirements](Build-From-Requirements.md)), or write rules in your IDE.

    Customize the project in your IDE to add custom endpoints, rules and Python for logic and security.  Projects are fully configured for development (e.g. run configurations) and deployment (e.g., image creation, env variables).

&nbsp;

## `genai-logic create` (existing db)

The key `genai-logic create` options are:

* `--project_name` defines the directory created for your project

* `--db_url` identifies the database.  Specify a [SQLAlchemy url](Database-Connectivity.md){:target="_blank" rel="noopener"}, or one of the [preloaded sample database abbreviations](Data-Model-Examples.md){:target="_blank" rel="noopener"}

Discover other options with `genai-logic create --help`.

Discover other commands with `genai-logic --help`.

&nbsp;

### Extensible Scaffold, Context Engineering

Projects are created from a scaffold, then overlaid with your data model and admin app.

You can extend the scaffold using `--from-git=url`.  The files at <url> (a git url, or a directory) will overlay the system scaffold.  This enables you to add organization-specific files, docs, etc.

To apply your template to every project with nothing to remember, put the url in the Manager's `system/config/default_from_git.txt` (see the `readme.md` in that folder).  `--from_git=none` skips it for one project.  If the template cannot be used, `create` stops rather than creating a project without it, and each project's `docs/requirements/project_creation_report.md` records which template was used.  The template is applied at creation: changing it later does not change existing projects.

You can also extend Context Engineering.  For more information, [click here](Project-AI-Enabled.md#extend-context-engineering){:target="_blank" rel="noopener"}.

To run your own code during creation, use `--extended_builder`: see [Project Builders](Project-Builders.md){:target="_blank" rel="noopener"}.

These are *extensibility* provisions: they extend the automation for every project, unlike *customization*, which adds code to one project.  See [Customize and Extend](Project-Structure.md#customize-and-extend){:target="_blank" rel="noopener"}, or ask your AI Assistant *"how do I customize or extend this?"*.

&nbsp;

### Create `--from-model`

In addition to creating projects from databases, you can also create them from SQLAlchemy models.  For example:

* Copilot can produce models
* Many Python programmers prefer to use SQLAlchemy as their database tool

```bash title="Create from Model"
als create --project-name=sample_ai --from-model=sample_ai.py --db-url=sqlite
```

&nbsp;

## No database yet?

Describe the system instead, and AI designs the database with the rest: see [Building from Requirements](Build-From-Requirements.md).

&nbsp;

## Using AI Assistant

&nbsp;

Your AI assistant runs the command for you, and then builds your requirements on the project.

### CLI Shortcut (Manager)

In the Manager, ask for example:

```bash title="Create from Copilot"
create a project from basic_demo in samples/dbs
```
