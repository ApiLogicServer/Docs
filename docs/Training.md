!!! pied-piper ":bulb: TL;DR: Hands-on, with your AI as the lab partner"

      Work through the five steps below: first time, hands-on tutorial, samples, build samples yourself, and ask your AI. 

      Training here is lab-based: you build and run real systems, and your AI assistant helps while you work. It answers your questions and gets you unstuck when something breaks.

      Everything starts in the [Manager](Manager.md){:target="_blank" rel="noopener"}, which opens after you [install](Install-Express.md){:target="_blank" rel="noopener"}. Its readme (`README.md`, shown when the Manager opens) is the learning hub: the steps below name its sections. Work from it in the Manager, where its links open the sample files.  

      Be sure to experiment with **Ask Your AI.**  In addition to generation, it has remarkable abilities to explain how the system works, diagnose problems, and consult on implementation.

&nbsp;

## Learning Path

Five steps, in order. Each builds on the one before.

### 0. The Basic Idea

GenAI-Logic creates servers you access via API or Messages.  It include an Admin app for testing - you will vibe most of your custom UIs using the API.

The key value is rules - the declarative expression of your business logic.  Rules are multi-table derivations and constraints, plus actions like send message/email.

> Do a quick scan of rules - [click here](Logic.md){:target="_blank" rel="noopener"}.

To create projects using your IDE, e.g., VSCode.  This provides full access to an intelligent editor, debugger etc.

The core language is Python.  If you don't know it, you will find it easy to read and learn from the generated code and from your AI Assistant.

The most common development approach is to use your AI Assistant to provide requirements, both to create projects and add functionality to existing projects.  It's a good idea to scan [this page describing Executable Requirements](Exec-Reqmts.md){:target="_blank" rel="noopener"}.

> You will be more effective providing requirements by having a good understanding of the key concepts of [rules](Logic.md){:target="_blank" rel="noopener"}, with particular attention to [advanced logic patterns](Logic.md#logic-patterns-name-them-in-your-requirements){:target="_blank" rel="noopener"}

&nbsp;

### 1. First Time Here (about 30 min)

In the Manager readme, follow **First Time Here?**

- **See it:** run the **Live Demo** of a running system. You see the prompt, the rules it became, and an Order moving from sales, to approval, to the warehouse.
- **Explore it, with your AI partner:** the same system, already running. Ask anything, or have the AI guide you through the walkthrough.
- **Make it yours:** see exactly how it was built (one page). Build your own copy (15 minutes or more, mostly waiting), or start from your own database. Short on time? Build just the credit check: five requirements, five rules.

You learn **why rules rather than code**: what the AI generates, and why you can read and trust it.

&nbsp;

### 2. Go Deeper: the Hands-on Tutorial (30-45 min)

In the Manager readme, open **Go deeper > Hands-on Tutorial**. Create `basic_demo`, then say to your AI assistant: *"Guide me through basic_demo"*.

The AI walks you through it step by step: the API and Admin App, rules and how they fire, security, Python customization, and debugging a rule chain.

The tutorial is fail-safe: scripts add the code, so there are no typing errors to chase. More on how the tutor works: [AI Tutor](Tech-AI-Tutor.md){:target="_blank" rel="noopener"}.

&nbsp;

### 3. Explore the Samples (read, don't build)

The Manager's `samples/` folder holds finished projects (listed in the Manager readme under **Procedures > Pre-created Samples**). Open one and read its **readme** first.

- **nw_sample**: customization examples (events, Kafka, custom APIs, security). Each one is marked with an `#als:` comment: search the project for `#als` (Cmd/Ctrl+Shift+F) to list them.
- **nw_sample_nocust**: the same database with no customizations, which is what you get from your own database.
- **basic_demo_eai**, **allocate_dept_account_demo** and the customs samples: complete systems built from requirements.

&nbsp;

### 4. Build Selected Samples Yourself

The **Build It Yourself — Demo Catalog** in the Manager readme has the same systems as commands. Paste one into your AI assistant and it builds the project live, from requirements.

Start with **EAI** (`demo_eai`): six Gherkin features in, a running system out, with Kafka, row-level security, tests and a requirements traceability report.

Then compare your build to the finished sample in step 3, for example `demo_eai` to `samples/basic_demo_eai`. Read the AI's **ad-libs** (`docs/requirements/ad-libs.md`): they list the guesses it made beyond your requirements.

&nbsp;

### 5. Ask Your AI

Every project is AI-enabled: the assistant reads the project's training files (`docs/training/`) before it answers. Ask it, for example:

- *what are rules?* and *how do rules work?*
- *how do I customize?* (adding code to a project) or *how do I extend?* (new rule types, project templates)
- *show me examples of events*
- *how do I debug a rule chain?*
- *what did the AI decide on its own that I should double-check?*

Check its answers: ask the same question a different way, or ask where this architecture breaks down. More questions to try are in the Manager readme, under **Go deeper > Your AI as on-call consultant**.

To drill into logic, see [Logic](Logic.md){:target="_blank" rel="noopener"}.

&nbsp;

---

&nbsp;

## Reference: Concepts to Know

### Orientation Checklist

As you work through the steps, make sure you understand:

#### Python

- [ ] **Virtual environment (venv)** — required for running the server and CLI commands.  Default shared from Manager; see also [venv docs](Project-Env.md){:target="_blank" rel="noopener"}.
- [ ] **Python path** — libs not in the venv
- [ ] **App Settings** — see the app `config` directory (security, db location etc)
- [ ] **VS Code** — see `.vscode` -- `.settings`, `.launch'
- [ ] **Python for Java Developers** — see [this short guide](Tech-Python.md){:target="_blank" rel="noopener"}.

#### Architecture - [click What Is ApiLogicServer](Architecture-What-Is.md){:target="_blank" rel="noopener"}

#### IDE Instances - Manager vs Project

- [ ] **Manager** Context/Prompt Engineering for creating projects, organizes projects
- [ ] **Project** Standard project (folder of your code and rules), and PE for AI Assistant

#### AI Assistant

- [ ] **The 3-Legged Stool** — ask your assistant 
- [ ] **Prompt Engineering (pe)** — used by `genai-logic genai*` CLI commands, and WebGenAI
- [ ] **Context Engineering (ce)** — ask CoPilot: *how can you help me?*
- [ ] **App** — Behavior is determinstic, *unless* you use `AI Rules`

  - so, govern these with other rules

<br>

### Initial Background

Review the [GenAI Architecture](Architecture-What-Is-GenAI.md){:target="_blank" rel="noopener"}, and take a quick scan of [Python for Java programmers](Tech-Python.md){:target="_blank" rel="noopener"}. 

&nbsp;

## Concepts and Facilities

### Command Line Basics

The command line (cli) is the key to use all of the features of GenAI-Logic.  Note that each command may have a set of additional arguments: use --help to see them (e.g. `genai-logic create --help`).

```
genai-logic --help

Welcome to Genai-Logic {version}

Usage: genai-logic [OPTIONS] [COMMAND] [ARGS]...

      Creates [and runs] logic-enabled Python database API Logic Projects.

          Creation is from your database (--db-url identifies a SQLAlchemy database)

          Synonym to genai-logic: gail | gal
  
          Doc: https://apilogicserver.github.io/Docs/Doc-Home/
          And: https://apilogicserver.github.io/Docs/Database-Connectivity/
  
      Suggestions:

          genai-logic start                                # create and manage projects
          genai-logic create --db-url= --project-name=     # defaults to Northwind sample
      

Options:
  --help  Show this message and exit.

Commands:
  about                  Recent Changes, system information.
  add-auth               Adds authorization/authentication to curr project.
  add-cust               Adds customizations to northwind, genai,...
  add-db                 Adds db (model, binds, api, app) to curr project.
  create                 Creates new customizable project (overwrites).
  create-and-run         Creates new project and runs it (overwrites).
  create-ui              Creates models.yaml from models.py (internal).
  curl                   Execute cURL command, providing auth headers...
  curl-test              Test curl commands (nw only; must be r)
  examples               Example commands, including SQLAlchemy URIs.
  genai-add-mcp-client   Adds mcp-client to project: db, logic, admin app
  genai-create           Retired - use your IDE coding assistant.
  login                  Login and save token for curl command.
  rebuild-from-database  Updates database, api, and ui from changed db.
  rebuild-from-model     Updates database, api, and ui from changed models.
  run                    Runs existing project.
  start                  Create and Manage API Logic Projects.
  tutorial               Creates (updates) Tutorial.
  welcome                Just print version and exit.
```

1. Explore [cli](Project-Structure.md){:target="_blank" rel="noopener"} create, add-auth, rebuild-from-database

&nbsp;

### Connect to SQL

If the project has an existing SQL DBMS (MySQL, PostgreSQL, SQL Server, Oracle) - ApiLogicServer can connect to SQL and build a detailed API. Review the documentation of Data-Model design, examples, keys, quoted identifiers, etc.
In this lab - we will connect to the northwind database.

```
genai-logic create --project-name=myproject --db-url=nw+
cd myproject
code .
```

Open database/models.py

1. [Data-Model-Design](Data-Model-Design.md){:target="_blank" rel="noopener"} 
2. Primary Keys on each table
3. Relationships (foreign keys) many-to-one (parent), one-to-many (children) (or many-to-many)
4. Accented characters (genai-logic create --db-url=... --quote) quoted identifiers
5. SQLAlchemy ORM model.py 
6. Run Server (F5) with or without security
7. Start React Application (http://localhost:5656)
8. Review OpenAI (Swagger) (http://localhost:5656/api) JSON API

&nbsp;

### Integration 

Some applications may require integration with other services (e.g. email, payment, workflow, etc) 
In this lab - explore how to use the existing services to integration with Kafka or Workflow.

1. Integration and Configuration [Kafka](Integration-Kafka.md){:target="_blank" rel="noopener"}
2. Send a message to Kafka (event driven) by topic 
3. Listen for incoming Kafka message by topic
4. Integration with Workflow (n8n) - Using WebHooks
5. Configuration of Kafka or n8n (config.py)

### Configure Security

The ability to secure your application is an important part of the creation of any API Microservice application.  In this lab - review and try:

1. Who Can Access - [Authentication](Security-Authentication.md){:target="_blank" rel="noopener"}
2. What can they Do - [Authorization (role-based access control)](Security-Authorization.md){:target="_blank" rel="noopener"}
3. Use [KeyCloak](Security-Keycloak.md){:target="_blank" rel="noopener"} local docker image
4. Use [SQL](Security-sql.md){:target="_blank" rel="noopener"} login

### Deployment (devops)

ApiLogicServer has a suite of tools for [devops](DevOps-Docker.md){:target="_blank" rel="noopener"} to build and deploy Docker containers. 

1. [Build a Docker Image](DevOps-Containers-Build.md){:target="_blank" rel="noopener"}

&nbsp;

### Adv Project

1. Adding attributes if they are not added automatically
2. SQLIte to PostgreSQL migration (sqlite3 db.sqlite .dump > postgres.sql)
3. Rebuild test data (?)

&nbsp;

### Be Aware Of

1. [Behave Testing](Behave.md){:target="_blank" rel="noopener"} (optional)
2. [Alembic](Database-Changes.md/#use-alembic-to-update-database-schema-from-model){:target="_blank" rel="noopener"} Schema Migration

&nbsp;

## Appendices

### Start the Manager

The Manager is a pre-configured VSCode with samples used to help new developers learn about ApiLogicServer.  See the [Manager](Manager.md){:target="_blank" rel="noopener"} documentation.

Recall you installed the manager when you installed API Logic Server.
In a terminal window or powershell:

```
mkdir ApiLogicServer
cd ApiLogicServer
python -m venv venv
source venv/bin/activate      # windows: venv\Scripts\activate
pip install ApiLogicServer
ApiLogicServer start
```

> Explore the NorthWind (nw) example to learn about ApiLogicServer.  Each folder represents a key concepts (e.g. config, api, database, logic, security, devops, test, ui)

Later, when you exit VSCode, you can restart the Manager:

```bash
cd ApiLogicServer
code .
```

&nbsp;

&nbsp;

#### Explore the folders

1. Config/config.py - runtime settings
2. [Database/models.py](Data-Model-Customization.md){:target="_blank" rel="noopener"} - SQLAlchemy ORM 
3. [Api/custom_api.py](API.md){:target="_blank" rel="noopener"} - Custom API endpoints
4. logic/declare_logic.py
5. [security](Security-Overview.md){:target="_blank" rel="noopener"} declare_security.py and security/system/authentication.py 
6. [devops containers](DevOps-Containers.md){:target="_blank" rel="noopener"} - various docker scripts 
7. [ui/admin admin.yaml](Admin-Tour.md){:target="_blank" rel="noopener"} - React back office
8. [test - behave testing](Behave.md){:target="_blank" rel="noopener"}