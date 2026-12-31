---
title: Design Goals
Description: What GenAI-Logic is designed to do for the people who describe a system and the people who develop it.
---

## One project, from requirements to production

Whoever describes the system (in plain words, in an AI assistant) and whoever develops it (in an IDE) work on the same
project. Nothing is exported at the hand-off, and nothing is rewritten. A system a business analyst started is the one a
developer debugs, extends and deploys.

## Requirements in your own words

Describe what you need in plain language: numbered sentences, a paste from a regulation, a page of notes. No Gherkin, no
screen painter, no process modeler is required, though you can use any notation you already write. Structure is
available when you ask for it, never imposed:

- Ask "what can you help me with" for what is possible.
- Have it interview you, to work out what is missing.
- Choose how much it asks before it builds: see [How much the AI asks](Build-From-Requirements.md#how-much-the-ai-asks).

## Your own IDE, standard Python

The project is an ordinary Python project in your git repository. Open it in VS Code, PyCharm or any IDE you already use,
with its editor, debugger and AI assistant. It runs on open-source Python libraries (SQLAlchemy, Flask, the LogicBank
rule engine), in a standard container, in the cloud or on-premises.

## Anyone can describe a system

Not tied to a title: a business analyst, a product manager or a developer can describe a system and have it built.
Developers take it from there, in the same project.

## Also

- [Model Driven](Tech-DSL.md): the rules are the model, and the engine runs them.
- [AI-Enabled](Project-AI-Enabled.md): every project comes ready for AI assistants, MCP and AI rules.
