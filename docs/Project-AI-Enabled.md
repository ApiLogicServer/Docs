!!! pied-piper ":robot: Every Project Comes Pre-Configured for AI Assistance"

    Every project created by GenAI-Logic includes comprehensive training materials, readme's with code examples, and integration points that work seamlessly with GitHub Copilot, Claude, ChatGPT, and other AI assistants.

    Projects are pre-created with `.github/copilot-instructions.md`, AI training documents (`docs/training`), and working code examples that serve as a ***"message in a bottle"*** for AI assistants — no more explaining your project structure from scratch.

    **Where AI helps most:**

    | Use Case | Recommended |
    |---|---|
    | Project creation from a domain prompt | Claude Code terminal |
    | Add behavior to a running project (Executable Requirements) | Claude Code terminal |
    | Add logic rules from natural language | Copilot or Claude Code |
    | Debug — analyze logs, trace rule firing | Claude Code |
    | Learning — how rules work, performance, patterns | Copilot or Claude Code |
    | Project ops — libraries, CLI commands, test setup | Copilot or Claude Code |

    See [Where AI Helps](#where-ai-helps) for details on each use case and which client to use.

&nbsp;

## AI Role: the 3-Legged Stool

<br>GenAI-Logic provides functionality by a combination of core services (project creation, api execution, rules engine), and by leveraging/extending AI Assistants in your IDE.

![3-legged stool](images/ui-vibe/assistant/3-legged-stool.png)

<details markdown>

<summary>Diagram - Tech Details </summary>

<br>
As shown above, GenAI-Logic functionality is delivered by 3 key elements:

<br>

**1. Architecture Automation**

GenAI-Logic provides automation both at Project Creation, and Runtime:

* Project Creation - schema discovery to create projects, with architecture automation to integrate and start the engines

* Runtime Engines - engines to execute APIs, Logic, Security, database access, etc

<br>

**2. AI**

The primary use of AI is to use your AI Assistant for:

* Authoring (e.g., create logic, APIs), and
* Explanations - find how the system works (e.g., how does logic work, what about performance, etc)

Importantly, these authoring services preserve *Human in the Loop:* review what AI creates, accept/alter as required.  The resultant system is deterministic.

You can also elect to use AI at runtime, by specifying rules with `Use AI to...`.  For example, the *MCP AI Demo* illustrates using AI to choose an optimal supplier - for more information, see [MCP AI Example](Integration-MCP-AI-Example.md){:target="_blank" rel="noopener"}.

> AI can be used to compute values, and we know AI can make mistakes.<br>Govern such AI Logic using business rules -- AI can propose, deterministic rules decide what commits.

We use the following models:

* CLI services use ChatGPT.  You will need to configure your key, typically as an environment variable.

* Copilot access is your choice.  We get good results and typically use Claude Sonnet 4.6.

<br>

**3. Context Engineering**

Each project contains thousands of lines of Context Engineering that inform AI Assistant about the CLI and runtime engines.

</details>


| Leg | What it provides | Without it |
|-----|-----------------|------------|
| **Logic Automation** (Rules, API Engines) | Correct, auto-enforced business logic across all write paths; enterprise API; governed AI execution | **- Procedural Logic:** Dependency bugs, hard to maintain <br> **- Fat API:** Unshared, Path-dependent logic <br>**- Demo-class APIs** (no optimistic locking, etc) |
| **Generative AI** | Rapid creation, iteration, test generation from natural language | Weeks of manual development |
| **Context Engineering** | Guides AI to the right architecture (declarative rules, proper data model) | AI defaults to "Fat API" procedural code — works but ungoverned |

**Key insight:** Without Context Engineering, AI generates working demos that lack enterprise 
architecture. Without rules automation, AI generates procedural code with correctness bugs. 
Together: a several-week effort became **30 minutes**, producing a correct, enterprise-class, 
fully tested system.

> *"A/B result: 16 declarative rules vs. equivalent procedural code with 2 critical bugs."*

&nbsp;

## Moving the Starting Line

Traditional projects spend their first sprints on infrastructure — project scaffolding, database connectivity, ORM models, REST API plumbing (pagination, optimistic locking), admin UI, authentication, CI/CD. The actual business problem doesn't appear until the team is already depleted.

`genai-logic create` delivers all of that in seconds: a running multi-table API with pagination and optimistic locking, admin app, logic engine, auth skeleton, and CI/CD templates — committed and functional on day one. **Your first sprint begins at the business problem.**

Combined with Context Engineering, this means the declarative rules that encode your domain logic are the *first* meaningful code written — not the reward for surviving infrastructure month.

&nbsp;

## Where AI Helps

![Logic Architecture](images/architecture/logic-architecture-exec.png)

The diagram shows the key workflow: you express logic as **NL Intent** (in whatever form is natural to you), Context Engineering guides AI to translate it into **Data Rules**, and the Rules Engine enforces those rules at commit — from every source, with no bypass.

**NL Intent can take many forms** — you don't need to think in code:

| Form | Example |
|---|---|
| **Regulations** | *"Per PC 2025-0917, surtax applies to shipments with ship date >= 2025-12-26"* |
| **Gherkin** | *"Given a customer whose balance exceeds their credit limit, Then reject the order"* |
| **Pseudocode** | *"total = sum of line amounts; if country is exempt, surtax = 0"* |
| **Rules** | *"Customer.balance is the sum of unpaid Order.amount_total"* |

AI (guided by Context Engineering) translates any of these into executable LogicBank rules. This means domain experts, business analysts, and developers can all contribute logic in the form they find most natural.

&nbsp;

### Two Kinds of Logic

Once expressed, logic falls into two categories:

| Kind | When to use | Example |
|---|---|---|
| **Deterministic** | Outcome must be repeatable and verifiable | `Customer.balance must not exceed credit_limit` |
| **Probabilistic (AI)** | Judgment or optimization required — cannot be computed, must be *chosen* | `Use AI to set unit_price by finding the optimal supplier based on cost, lead time, and world conditions` |

Both are expressed in the same natural language prompt. Deterministic rules enforce correctness; AI handles decisions that depend on external factors or multi-criteria optimization. AI outputs participate in normal rule chaining — governed and audited.

> See [Logic Using AI](Logic-Using-AI.md) for the full treatment, including the Request Pattern, audit trail, and worked example.

&nbsp;

### AI Clients

GenAI-Logic works with any AI assistant, but two are particularly well-suited:

| Client | Best for |
|---|---|
| **GitHub Copilot** (in IDE) | Conversational, human-in-the-loop tasks — explaining, learning, one-off logic additions |
| **Claude Code** (terminal or IDE extension) | Autonomous, multi-step creation workflows — runs to completion without hand-holding |

For **project creation and executable requirements**, Claude Code terminal is recommended: one command runs the full sequence (schema derivation, seed data, LogicBank rules) without pausing for confirmation.

&nbsp;

### Use Cases

| Use Case | Where | Command | Recommended |
|---|---|---|---|
| **Project Creation** | Manager workspace | `implement project <name> from <prompt>` | Claude Code terminal |
| **Executable Requirements** | Project workspace | `implement reqs <name>` | Claude Code terminal |
| **Logic — add rules** | Project workspace | Natural language in chat | Copilot or Claude Code |
| **Debug** | Project workspace | Read `logs/als.log` | Claude Code |
| **Learning** | Either | Natural language in chat | Copilot or Claude Code |
| **Project Ops** | Either | Natural language in chat | Copilot or Claude Code |

&nbsp;

### Why Claude Code Terminal for Creation

**Project Creation** runs from the **Manager workspace**. The Manager's `.github/copilot-instructions.md` guides Claude Code through the full sequence in one uninterrupted command:

1. Scaffold project from `starter.sqlite`
2. Read training docs silently (`subsystem_creation.md`, `logic_bank_api.md`, etc.)
3. Pre-DDL analysis — extract constants → SysConfig, FK inventory, Request Pattern scan
4. Write DDL, rebuild models, seed data, implement LogicBank rules
5. Write provenance (`docs/requirements/readme.md`) and ad-libs report

**Executable Requirements** runs from the **project workspace**, after opening the created project. Place requirement sets in `docs/requirements/<name>/` and say `implement reqs <name>`.

Both workflows are proven by the `demo_customs_cbsa` (project creation) and `demo_customs` (EAI executable requirements) samples.

&nbsp;

### Examples

#### 1. Project Creation — Claude Code Terminal (Manager)

One command in the Manager terminal creates a complete system from a domain prompt — schema, seed data, LogicBank rules, ad-libs report:

![Project creation from Manager using Claude Code terminal](images/manager/customs-cbsa-new-system-from-mgr.png)

&nbsp;

#### 2. Project Creation — Copilot Extension (Manager)

Alternatively, use Copilot or Claude Code extension in the Manager — paste the prompt file reference into chat:

![Project creation from Manager using Copilot extension](images/allocation/allo-dept-gl/allocation-create.png)

&nbsp;

#### 3. Adding Logic — Copilot in Project Workspace

Inside any project, describe rules in natural language — Copilot translates them into LogicBank DSL and pastes into `declare_logic.py`:

![Adding logic rules via Copilot in project workspace](images/sample-ai/copilot/copilot-logic-chat.png)

&nbsp;

## AI-Enabled Projects

AI is enabled as described below.

&nbsp;

### Context Engineering

When you create a new project with `genai-logic create`, project contains extensive Context Engineering to guide your AI Assistant to leverage Logic Automation.

```bash title="Bootstrap this by telling your AI Assistant to bootstrap itself"
Please load `.github/copilot-instructions.md`
```

![AI-Enabled Projects](images/ui-vibe/assistant/copilot-hello.png)

Your project includes comprehensive training materials that serve as a "message in a bottle" for AI assistants:

1. **`.github/copilot-instructions.md`** - this is the "message in a bottle" that enabled your AI Assitant to understand GenAI-Logic projects, and deliver the services above
2. **`docs/training/`** - AI training documents with detail examples and patterns
3. **`readme.md`** - Project overview with quick start instructions
4. **Code examples** - real working examples in the `readme's` throughout the project

![context-engineering](images/ui-vibe/assistant/Context-Engineering.png)

<br>

#### Logic Creation

AI understands your database, your APIs, your existing logic... and how GenAI-Logic works.  It is able to provide remarkable logic creation services.  For example, you might ask:

```
Customers cannot place new orders if they have unresolved past-due letters.
```

This is a simple example.  For more, see [Executable Requirements](Exec-Reqmts.md){:target="_blank" rel="noopener"}.

<br>

#### Debugging

Given AI understanding of your project per Context Engineering, it is an excellent way to diagnose issues.  For example, it can read the `logs` folder:

![context-engineering](images/ui-vibe/assistant/log-analysis.png)

See also: [Logic Debugging](Logic-Debug.md){:target="_blank" rel="noopener"}.

<br>

#### Questions / Concerns

Given AI understanding of your project per Context Engineering, it can also provide information and questions and concerns - just ask:

![context-engineering](images/ui-vibe/assistant/hmm-black-box.png)

Not sure what's possible? Ask *"what can you help me with?"* — Context Engineering answers with a concrete, numbered menu (add logic, customize the API, build custom UIs, add security, write tests) instead of a black-box guess.

Ask *"how do I customize or extend this?"* to learn the difference between **customization** (adding code to a project) and **extensibility** (extending the automation itself: new rule types, your organization's project template, your own training files), and to be walked through the one you pick.  See [Customize and Extend](Project-Structure.md#customize-and-extend){:target="_blank" rel="noopener"}, and for a summary of where each kind of customization goes in a project, [Customization Points](IDE-Customize.md#customization-points){:target="_blank" rel="noopener"}.

<br>

#### Extend Context Engineering

Project Context Engineering is used to direct AI to create rules not code, as well as a (large) number of generation directives (EAI, test creation, etc.).  It is stored in your project at `docs/training/`.

It is created by the base scaffold, and can be extended by overlays in the manager or github using `genai-logic create --from-git=<url>` on project creation.  For more information, see [project creation](Project-Existing-DB.md/#extensible-scaffold-context-engineering){:target="_blank" rel="noopener"}.

Manager overlays are placed in the manager root at (`system/project_context_engineering/`), and are copied over every newly created project's `docs/training/`.  Use these for training file additions or overrides, applied on top of default scaffold and any `--from_git` overlay. 

![ext-pce](images/manager/Project-CE.png)

**Example: your own logic patterns.** The AI recognizes [logic patterns](Logic.md#logic-patterns-name-them-in-your-requirements){:target="_blank" rel="noopener"} in requirements, even when a requirement doesn't name them, from the table in each project's `docs/training/logic_patterns.md`. To teach it a pattern from your domain:

1. Create `system/project_context_engineering/logic_patterns_<your name>.md` in the Manager, for example `logic_patterns_acme.md`.
2. Add a table with the same columns as [`logic_patterns.md`](https://github.com/ApiLogicServer/ApiLogicServer-src/blob/main/api_logic_server_cli/prototypes/base/docs/training/logic_patterns.md){:target="_blank" rel="noopener"}: the pattern, how a requirement says it, what else sounds like it, the construct to use, and where it is explained.

Your rows are added to the standard ones, and a row with the same pattern name replaces the standard row. Because you add a file rather than replacing `logic_patterns.md`, your projects still get new standard patterns as they are added.

In addition, you can cause VSCode Copilot to pre-load your own instructions by placing `*.instructions.md` files in `.github`.  See the example in the Manager: `samples/readme_samples.md`:

![tour](images/ui-vibe/assistant/extend-ce.png)

&nbsp;

### Context-Aware Architecture

The project structure itself provides rich context for AI understanding (e.g., see `readme` files):

• **Declarative logic patterns** in `logic/declare_logic.py`  
• **API endpoint examples** with SQLAlchemy models  
• **Test scenarios** that demonstrate business requirements  
• **Integration templates** for common patterns  

&nbsp;

### AI-Friendly Workflows

Your project supports natural AI-assisted development:

• **Natural language to business rules** - Describe requirements, get executable logic  
• **Automated testing** - Behave scenarios that serve as living documentation  
• **Code completion** - Rich type hints and patterns for IDE assistance  
• **Documentation generation** - Self-documenting APIs and logic  

&nbsp;

## How AI Is Used: Authoring, Not Runtime

**AI authors; the engine runs.** AI writes the rules at design time. At runtime, the rules engine executes them
deterministically at commit: no inference, no sampling; the same input state always gives the same result, on every
write path (APIs, messages, the Admin App, agents).

So the **human in the loop works at authoring time, not inspection time.** A reviewer reads the rules, which sit at the
level of the requirement (one rule per derivation, not hundreds of lines of code tracing paths), and the AI's list of
its own judgment calls (`ad-libs.md`). Once approved, the rules hold everywhere.

**AI at runtime is opt-in, and governed the same way.** An [AI rule](Sample-ai-rules.md){:target="_blank" rel="noopener"}
calls an LLM inside a transaction, for example to choose the best supplier given world conditions. Its result enters
the same commit pipeline as a value a person typed: *AI may propose values, but rules determine what commits.* There is
no separate governance layer for AI.

&nbsp;

### Context Engineering vs. Prompt Engineering

| | Context engineering (CE) | Prompt engineering (PE) |
|---|---|---|
| **When** | Design time | Runtime, in a few narrow places |
| **Who uses it** | Your IDE coding assistant | The running system |
| **What it is** | The project's `.github/copilot-instructions.md` and `docs/training/`: how to build rules, tests, integrations | Prompts in code: AI rules, the MCP client (natural language to API calls), WebGenAI |
| **Why it is safe** | Versioned with the project; the assistant's output is rules a person reviews | The LLM's answer is checked by rules before anything commits |

CE is the main use of AI here: it steers a general-purpose coding assistant to produce rules, not procedural code, and
to apply the platform's patterns (the 2-message Kafka pattern, by-example mapping, tests from rules) without being asked.

&nbsp;

### Why Not RAG

Retrieval-augmented generation (RAG) feeds a model the document chunks most similar to the question. It is the right
tool for *looking things up* in a large, changing corpus, such as a help-desk bot answering questions from these docs:
each answer lives in a passage or two. The context engineering is different: it is *instructions to follow*, so RAG is
not used here, on purpose:

* **The context engineering is curated, so it is read whole.** Its checklists ("STOP: before writing any rule...")
  work only when read in full; retrieval by similarity can miss the one step that applies, and the result looks fine.
  Sections load by trigger (for example, "create tests" loads the testing guide), so the cost stays bounded.
* **The project's own context is its code.** The assistant reads `models.py`, the logic files and the requirements
  directly. There is no index to build, and none to go stale.
* **It is versioned with the project.** The guidance a project was built with ships in its `docs/training/`, so what
  the AI followed can be read, changed and reviewed like any other source file.

&nbsp;

## Training

For the recommended learning path (first time, hands-on tutorial, samples, building samples yourself, asking your AI), see [Training](Tech-Training.md).

The resources below are part of that path.

&nbsp;

### Hands-on Tutorial

It's been clear for quite some time that lab-based training was far superior to *death by powerpoint*.  But running labs is not simple - it usually requires in-person expertise to deal with inevitable problems.

AI enables us to put a "message in a bottle" - an AI tutor that can walk you through the tutorial, and, unlike a readme, support you:

* answer questions ("*how do I customize this*")
* get you unstuck (*"ah, you forgot to start the server"*)

Key aspects of the tutorial:

* *Provocation-based* learning (not instruction)
* *Hands-on* discovery (doing, not reading)
* AI as companion *during* the lab (not before/after)

The tutorial begins in the [manager](Manager.md), which encourages you to create the basic demo.  That creates the `basic_demo` project, which provides a special readme to start the tutorial:

![tour](images/ui-vibe/assistant/sample-basic-tour.png)

&nbsp;


> Ed: this was an interesting technical problem - AI prefers to be reactive (not driving a tutorial), and make decisions about 'that seems to be working'.  We needed it to be proactive and not skip steps - to act outside its comfort zone.  To read more, [click here](Tech-AI-Tutor.md).

&nbsp;

### Quick Reference `readmes`

Each project includes working examples (see various `readme` files within the project) you can build upon:

• Pre-configured rules demonstrating common business patterns  
• Sample API calls with proper request/response formats  
• Test data and scenarios for immediate experimentation  
• Integration hooks for external services  

&nbsp;

### Next Steps

To find more:

• [Logic Guide](Logic/) - Learn about declarative business rules  
• [API Documentation](API/) - Understand your auto-generated API  
• [Testing Guide](Behave/) - Write and run business scenarios  
• [Sample Projects](Sample-Database/) - Explore working examples  

Your AI-enabled project is ready to evolve with your needs. Just describe what you want, and let AI help you build it! 

