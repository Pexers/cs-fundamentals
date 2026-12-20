<h1 align='center'>AI Agents</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

An AI agent combines a model, a harness and an environment. It can work through multi-step tasks such as reading, editing and running code.

## Agent Components

- **Model** - The engine that does the thinking (e.g., Claude, GPT, Gemini, GLM, Llama). It runs on a provider's servers or locally on your hardware. Models are stateless: they receive a context, return a response and remember nothing between calls (see [Large Language Models](./Large%20Language%20Models.md)).
- **Harness** - The runtime that wraps the model and connects it to the environment (e.g., Claude Code, Codex CLI, Pi, GitHub Copilot). It runs the execution loop, keeps state, chooses tools and executes tool calls.
- **Environment** - What the agent can see and act on: a local filesystem, a sandboxed container, a terminal, external APIs, the web, databases, or workspaces such as Microsoft 365.
- **Agent** - The combination of model + harness + environment working together. For example:
	- Claude + Claude Code (harness) + your local filesystem (environment).
	- GLM + Pi (harness) + your local filesystem (environment).
	- GPT + ChatGPT's runtime (harness) + a sandboxed container and web search (environment).
	- Claude or GPT + GitHub Copilot agent mode (harness) + your IDE and terminal (environment).
- **Product** - The user-facing application that bundles a UI, a harness, one or more models and a hosted environment (e.g., ChatGPT, Microsoft Copilot). Developer tools like Claude Code or Pi are mostly a harness: you bring your own API keys and environment.

The model is only one part of an agent, like the engine of a car. Training a new model is out of reach for most people and companies. The practical ways to improve an agent are better harness instructions and tools, and a better environment with clear code, fast tests and good documentation.

## Execution Flow

### Turns and Model Provider Requests

- **Model Provider Request** - One round trip to the model (request + response).
- **Tool Call** - The model's instruction to use a tool. The harness, not the model, executes it.
- **Tool Result** - The output of executing that tool, which is sent back to the model in the next request.
- **Turn** - The whole cycle from a user message to the agent's final response, including all tool calls and results.

A turn can last hours and contain hundreds of model provider requests.

### Sessions and Context

The **context** is everything the model receives in a request: the system prompt, instructions, tool definitions, the conversation so far, and every tool call and result. A **session** is the sequence of turns that builds up that context.

Context needs careful management:
- Each request is billed based on its context size.
- Each model has a maximum context size, the [context window](./Large%20Language%20Models.md#context-window). Quality can drop before it fills.
- In long sessions, harnesses use **context compaction** to replace older turns with a summary.

### Statelessness

- The **model** is stateless: it carries nothing forward between requests.
- The **harness** keeps state for the duration of a session. A new session starts from scratch.
- The **environment** is where state survives across sessions, for example in files, instruction files or a memory store.

### Instruction Files

An `AGENTS.md` file is a Markdown instruction file that some coding-agent harnesses use to provide repository- or directory-scoped guidance. Because these instructions are included in the agent's context, keep them focused and useful. When writing or reviewing one, ask:

1. **Is this instruction duplicated?** Duplicates undermine a single source of truth.
2. **Is this instruction outdated?** Remove guidance that is no longer true.
3. **Does this line change behavior?** If it does not, remove it.

Any instruction that fails these checks uses context without improving the agent.

## Subagents

To avoid filling the main context, many harnesses let the main agent give work to **subagents**. A subagent starts with a fresh context, spends the tokens it needs (e.g., exploring a codebase), and sends a short summary back to the main agent.

The main agent (the _orchestrator_) can also run several subagents in parallel on independent tasks. Each subagent can have its own system prompt, model and effort level.

The orchestrator and workers do not need the same effort level. The orchestrator manages the task graph, merges work and checks progress. Workers solve their assigned tickets. Medium effort is a reasonable default for both. Use higher effort for hard reasoning and lower effort for mechanical work (see [Effort](./Large%20Language%20Models.md#effort)). In a long `/implement-spec` run, keep the orchestrator focused and give isolated implementation work to subagents.

## Agent-Assisted Development

A **spec** is a written agreement about what to build. It describes the required behavior, user-facing outcomes, edge cases and acceptance criteria. It leaves implementation details to the developer or agent.

Coding agents perform better when implementation work has a written specification and frequent feedback.

### Recommended Workflow

Start with a written spec and turn it into small tickets. A **seam** is a public boundary for testing, such as a public function or API. Test behavior at seams instead of testing private methods or internal variables.

If a harness provides [`/implement-spec`](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement-spec.md), invoke it explicitly with a spec or ticket issue number. It works best for a spec with tickets that block each other and should be built in one run. Use `/implement` for one ticket at a time or a small change with no dependency graph.

The orchestrator skill runs the implementation loop from the spec and tickets:

1. Read the spec and tickets as a task graph. Tickets whose blockers are complete can start in parallel.
2. Optionally use an exploration subagent to document the codebase for the implementers.
3. Create an integration branch and an isolated worktree for each implementer.
4. Build each ticket with test-first development. Each implementer starts from the integration branch and merges its latest changes before reporting completion.
5. Merge completed work into the integration branch. Start a newly unblocked ticket as soon as its blockers land.
6. When every ticket has landed, review the full integration branch once. One review checks standards and conventions. The other checks the spec for missing requirements, wrong behavior and work that was not requested.
7. Send the review findings to a fix subagent. Check those fixes, run the full test suite and verify the application.
8. Resolve the tickets. Open a draft pull request if the tracker uses pull requests or the user requests one. Then clean up the worktrees.

The harness needs background subagents and isolated Git worktrees. Worktrees prevent overlapping sessions, but they do not prevent merge conflicts. The spec or tickets should define shared names and file ownership for tickets that may interact.

An orchestrator agent costs more tokens than a deterministic script, but it can adapt its decisions to the codebase and task graph. A deterministic script is faster, cheaper and more reliable for fully unattended work. It also needs infrastructure, sandboxing and maintenance. Manual `/implement` runs keep every ticket in the user's context. The user must dispatch and track each ticket.

Keep the spec and tickets outside the conversation context. Subagents start with fresh context and end after they return their work, so you do not clear individual subagent contexts. Clear or compact the main orchestrator session when its context fills up. Clearing starts a fresh session and is usually fastest. The spec and tickets preserve the details.
