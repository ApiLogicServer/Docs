## Vibe

You can use your IDE as shown below - not only for code, but for Vibe.  With recent IDE updates, the coding assistants look for hints, now available in GenAI-Logic 15.00.41.  You can ask it what to do, create logic, create UIs, etc.  For more information, see this slide show: [click here](https://www.genai-logic.com/why-genai-logic/vibe-faster){:target="_blank" rel="noopener"}.

You will find coding assistants can be helpful, playful, and even empathetic:

![empthy](images/vscode/vibe/empathy.png)

<br>

## Customize: Rules, Python

[Customize API Logic Projects](Tutorial.md#3-customize-and-debug-in-your-ide){:target="_blank" rel="noopener"} using:

* **[Rules](Logic-Why.md){:target="_blank" rel="noopener"} and Python,** with standard Python packages, such as **Flask and SQLAlchemy**.

* In **your IDE**, using **standard IDE features,** such as code editors with code completion, source control, debuggers, Natural Language, etc.

![Flexibility of a Framework](images/sample-ai/copilot/customize.png)

1. You can find **customization points** by searching your project for `Your Code Goes Here`.

2. You can find **customization examples** in the Manager's `samples/nw_sample` project. Each key example is marked with an `#als:` comment: search the project for `#als` to list them.

&nbsp;

### Customization Points

*Customization* is adding your code to a project.  Each service has its own place; where there is a discovery folder, add a file there rather than editing generated code.  [Rebuilding](Project-Rebuild.md){:target="_blank" rel="noopener"} from the database leaves these files alone.

> The lists below are a summary, and a snapshot as of this writing.  For more, and for what is current, ask your AI Assistant: it reads your actual project and the installed version.

| Service | Where | What you add |
|---|---|---|
| [Logic](Logic.md){:target="_blank" rel="noopener"} | `logic/logic_discovery/` | Rules, plus Python events for what a rule cannot express (publish a message, call a service or an AI) |
| [API](API-Customize.md){:target="_blank" rel="noopener"} | `api/api_discovery/`, `api/customize_api.py` | Custom endpoints next to the generated API; they share its session, so the rules run |
| [Security](Security-Overview.md){:target="_blank" rel="noopener"} | `security/declare_security.py`, `security/authentication_provider/` | Role-based grants and row filters; SQL, Keycloak or your own authentication provider |
| Integration | `integration/kafka/`, `integration/mcp/`, `integration/row_dict_maps/` | [Kafka](Integration-Kafka.md){:target="_blank" rel="noopener"} consumers and producers, [MCP](Integration-MCP.md){:target="_blank" rel="noopener"}, mappers between messages and rows |
| [Models](Data-Model-Customization.md){:target="_blank" rel="noopener"} | `database/customize_models.py` | Relationships, derived attributes, key generators |
| [Admin App](Admin-Customization.md){:target="_blank" rel="noopener"} | `ui/admin/admin.yaml` | Layout, labels, search, show when / hide when |
| Config | `config/config.py`, `config/server_setup.py` | Settings and startup hooks |

&nbsp;

### Extension Points

*Extensibility* is extending the automation itself, for every project, not just this one:

* **New rule types** - add your own LogicBank rule, declared like the built-in rules ([New Rule Types](Logic-Type-New.md){:target="_blank" rel="noopener"}; Allocation is built this way)

* **Your organization's project template** - `--from_git`, or once for all projects in the Manager's `system/config/default_from_git.txt`

* **Your training files** - the Manager's `system/project_context_engineering/`, copied into every new project

* **Extra build steps** - `--extended_builder` ([Project Builders](Project-Builders.md){:target="_blank" rel="noopener"})

For more on each, see [Customize and Extend](Project-Structure.md#customize-and-extend){:target="_blank" rel="noopener"}.

!!! pied-piper "Ask your AI Assistant"

    The quickest way to find a customization point is to ask.  Ask *"how do I customize or extend this?"*: your AI Assistant explains **customization** (adding code to this project) and **extensibility** (extending the automation itself, such as new rule types or your organization's project template), and walks you through the one you pick.  See [Customize and Extend](Project-Structure.md#customize-and-extend){:target="_blank" rel="noopener"}.

&nbsp;

### Discoverability - Logic, Services

In addition to altering the files noted above, you can use discovery.  This enables logic and services to be broken up into multiple files, which are auto-discovered.  

These can help teams integrate their work, with reduced conflict.

![Discovability](images/architecture/discovery.png)

&nbsp;

## Run

The `ApiLogicServer create` command also creates:

* Launch configurations to run your project, and run [tests](Behave.md){:target="_blank" rel="noopener"}.
* [Docker](DevOps-Docker.md){:target="_blank" rel="noopener"} files to open your project, and dockerize your project into a container for DockerHub

![customize](images/ui-admin/run-admin-app.png)

For more information on opening projects and establishing their Python Execution environment, see [Execute an API Logic Project](IDE-Execute.md){:target="_blank" rel="noopener"}.

&nbsp;

## Debug

Utilize IDE Debuggers, including for declarative rules, as described in the [Tutorial](Tutorial.md#3-customize-and-debug-in-your-ide):

![customize](images/docker/VSCode/nw-readme/declare-logic.png)

&nbsp;

## Rebuild

If you change your database / data model, you can rebuild the project, preserving customizations.  For more information, [click here.](Project-Rebuild.md){:target="_blank" rel="noopener"}

&nbsp;

## Appendix - IDE Notes

### Virtual Environments

Be sure you are clear on how to setup your [project venv](Project-Env.md){:target="_blank" rel="noopener"}.

### Recommended Extensions

The extensions below are worth considering for API Logic Project development.

&nbsp;

#### GitHub Copilot / Claude / ChatGPT

AI Coding Assistants are essential for Vibe Coding - creating logic, APIs, and UIs using natural language.  Install one (or more) from the VSCode Marketplace:

* **GitHub Copilot** (`github.copilot-chat`) — tightly integrated into VSCode; used for all Vibe examples in this documentation
* **Claude** (`anthropic.claude-code`) — strong at multi-file reasoning and explanation
* **ChatGPT** (`openai.chatgpt`) — broadly capable assistant

&nbsp;

#### DBML ERD Visualizer

[`bocovo.dbml-erd-visualizer`](https://marketplace.visualstudio.com/items?itemName=bocovo.dbml-erd-visualizer){:target="_blank" rel="noopener"} renders Entity-Relationship diagrams from `.dbml` files directly in VSCode.  API Logic Server can export your data model as DBML, making this a quick way to visualize your schema without leaving the IDE.

&nbsp;

#### Git Graph

[`mhutchie.git-graph`](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph){:target="_blank" rel="noopener"} adds a graphical git history view.  A significant improvement over the built-in source-control panel for understanding branch history and diffs.

&nbsp;

#### Database Client

[`cweijan.vscode-mysql-client2`](https://marketplace.visualstudio.com/items?itemName=cweijan.vscode-mysql-client2){:target="_blank" rel="noopener"} (Database Client) supports MySQL, PostgreSQL, SQLite, and more.  Useful for inspecting your database data directly alongside your project code.

&nbsp;

### VSCode CLI

You can launch VSCode from the command line.  It's often pre-installed on Windows; for Mac, you must activate VSCode `code` CLI:

1. Open the Command Palette (Cmd+Shift+P) and 
2. type `shell command`

> **Mac users:** this step is easy to overlook and will prevent `code .` from working in the terminal.  Do it once after installing VSCode.