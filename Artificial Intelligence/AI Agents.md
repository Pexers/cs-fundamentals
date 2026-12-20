<h1 align='center'>AI Agents</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

An AI agent combines a model, a harness and an environment so it can work through multi-step tasks on its own, such as reading, editing and running code.

## Agent Components

```text
User ◄──► Harness (loop, state, tools) ◄──► Model (stateless)
             │
             ▼
        Environment (files, terminal, APIs)
```

- **Model** - The engine that does the thinking (e.g., Claude, GPT, Gemini, GLM, Llama). It runs on a provider's servers behind an API, or locally on your hardware. Models are stateless: they receive a context, return a response and remember nothing between calls (see [Large Language Models](./Large%20Language%20Models.md)).
- **Harness** - The runtime that wraps the model and connects it to the environment (e.g., Claude Code, Codex CLI, Pi, GitHub Copilot). It runs the execution loop, keeps state across calls, controls which tools the model can use, enforces permissions and guardrails, and executes tool calls.
- **Environment** - What the agent can see and act on: a local filesystem, a sandboxed container, a terminal, external APIs, the web, databases, or workspaces such as Microsoft 365.
- **Agent** - The combination of model + harness + environment working together. For example:
	- Claude + Claude Code (harness) + your local filesystem (environment).
	- GLM + Pi (harness) + your local filesystem (environment).
	- GPT + ChatGPT's runtime (harness) + a sandboxed container and web search (environment).
	- Claude or GPT + GitHub Copilot agent mode (harness) + your IDE and terminal (environment).
- **Product** - The user-facing application that bundles a UI, a harness, one or more models and a hosted environment (e.g., ChatGPT, Microsoft Copilot). Developer tools like Claude Code or Pi are mostly a harness: you bring your own API keys and environment.

The model is only one part of an agent, like the engine of a car. Training a new model is out of reach for most people and companies. The practical ways to improve an agent are to improve the harness (instructions, tools, permissions) and the environment (e.g., clear code, fast tests, good documentation).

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
- Every request is billed by the size of its context.
- Every model has a maximum context size, the [context window](./Large%20Language%20Models.md#context-window), and quality drops well before reaching it (see [Smart Zone Vs Dumb Zone](./Large%20Language%20Models.md#smart-zone-vs-dumb-zone)).
- In long sessions, harnesses free up space by **clearing** (starting a fresh session) or using **context compaction** (replacing older turns with a summary).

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

To avoid filling the main context, many harnesses let the main agent delegate work to **subagents**. A subagent starts with a fresh context, spends as many tokens as it needs (e.g., exploring a codebase), and returns only a short summary to the main agent.

The main agent (the _orchestrator_) can also run several subagents in parallel on independent tasks. Each subagent can have its own system prompt, model and effort level.

The orchestrator and its worker subagents do not need the same effort level (see [Effort](./Large%20Language%20Models.md#effort)). The orchestrator coordinates tasks and combines results, while workers handle isolated work. Medium effort is a good default for both: use higher effort for hard reasoning and lower effort for mechanical tasks. Delegating heavy work to subagents also keeps the orchestrator's context small.

## Agent-Assisted Development

Coding agents perform best with clear goals and fast feedback. A common workflow has five steps:

```text
┌───────┐     ┌──────┐     ┌─────────┐     ┌───────────┐     ┌────────┐
│ Grill │ ──► │ Spec │ ──► │ Tickets │ ──► │ Implement │ ──► │ Review │
└───────┘     └──────┘     └─────────┘     └───────────┘     └────────┘
align on      agree on     split into      build with        Standards
the idea      behavior     task graph      TDD at seams       & Spec
```

1. **Grill the idea** - Pressure-test the idea with the agent to align on the problem, constraints and edge cases before building.
2. **Create a spec** - Write an agreement on what to build. A **spec** describes the required behavior, user-facing outcomes, edge cases and acceptance criteria, while leaving implementation details to the developer or agent.
3. **Create tickets** - Split the spec into small tasks with explicit blocking dependencies. Small tickets keep each task inside the [smart zone](./Large%20Language%20Models.md#smart-zone-vs-dumb-zone) and let independent work run in parallel.
4. **Implement** - Work through the tickets using automated checks and tests for fast feedback.
5. **Review** - Check the finished diff for issues that couldn't be caught during implementation, then verify the running application end to end.

### Testing and Feedback

Fast feedback loops raise output quality. Run type checks and focused tests during implementation, and run the full test suite once at the end.

- **Test-Driven Development (TDD)** - Write a failing test first (_red_), write the smallest code to make it pass (_green_), and repeat one slice at a time.
- **Seams** - A **seam** is a public boundary for testing, such as a public function or API. Test behavior at seams instead of private methods or internal variables, so tests don't break when internals change.
- **Avoid tautological tests** - Don't write assertions that recompute the expected value with the same logic as the code under test (e.g., asserting `add(a, b) == a + b`). Expected values should come from an independent source such as a worked example or the spec.

### Execution Approaches

There are three main ways to work through a spec's tickets:

| Approach                 | How it works                                                                                                                                      | Trade-offs                                                                                                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Manual loop**          | Run one ticket per session (e.g., `/implement`), dispatching and reviewing each step yourself.                                                    | Full control, but needs your attention at every step. Best for small tasks or work with no dependency graph.   |
| **Orchestrator agent**   | One main agent reads the spec and tickets as a task graph and runs subagents in parallel (e.g., [`/implement-spec`](https://github.com/mattpocock/skills/blob/main/docs/engineering/implement-spec.md)). | Needs no extra infrastructure and adapts to surprises, but costs more tokens and defers review to the end.     |
| **Deterministic script** | An external script or CI loop feeds tickets to an agent in isolated sandboxes (e.g., [Sandcastle](https://github.com/mattpocock/sandcastle)).     | Faster, cheaper and more reliable for unattended (_AFK_) runs, but requires building and maintaining scripts and sandboxes. |

An orchestrator workflow requires a harness with background subagents and isolated Git worktrees:

```text
Spec & Tickets
      │
      ▼
Orchestrator ──┬── worktree 1 ──► Implementer (TDD) ──┐
               ├── worktree 2 ──► Implementer (TDD) ──┼──► Integration branch
               └── next ready ──► Implementer (TDD) ──┘            │
                                                                   ▼
                                                              Final review
```

1. Read the spec and tickets as a **task graph**, not a flat list. Tickets whose blockers have landed form the current **frontier** and start in parallel.
2. Optionally run an exploration subagent to map the codebase for implementers.
3. Create an **integration branch** and a separate worktree for each implementer subagent.
4. Each implementer builds its ticket with TDD, merges the latest integration branch into its own branch, and lands its work cleanly back to the integration branch. Newly unblocked tickets start as soon as their blockers land.
5. Once every ticket has landed, run code review once over the full integration branch (running it mid-run flags unbuilt tickets as missing requirements), apply fixes, run the full test suite and verify the application.
6. Resolve the tickets, open a pull request if the tracker uses PRs or the user asks for one, and clean up the worktrees.

Worktrees isolate parallel sessions, but they have two limits: they don't prevent merge conflicts on shared files (add blocking edges or agree on shared names upfront), and they only contain Git-tracked files (tests needing untracked fixtures or local databases may need the main checkout).

### Two-Axis Code Review

Review the finished diff along two separate axes (often using parallel subagents), so passing one doesn't hide failures in the other:

```text
              ┌──► Standards review ──┐
Full diff ────┤                       ├──► Fixes ──► Full test suite
              └──► Spec review      ──┘
```

- **Standards review** - Checks the diff against repository conventions, style rules and common code smells (such as duplicated code or unclear names).
- **Spec review** - Checks the diff against the written spec to catch missing requirements, wrong behavior and unrequested changes (_scope creep_).

### Managing Context

Keep the spec and tickets outside the chat (in files or an issue tracker), so the conversation history stays disposable. Subagents start with a fresh context and end once they return their result, so you don't clear individual subagents.

For the main session (or orchestrator), decide between tickets whether to **continue**, **compact** or **clear**:
- **Continue** while context usage stays low and well inside the smart zone.
- **Compact** if you want to keep a summary of prior exploration in the same session.
- **Clear** once context gets large. Clearing is usually faster and cheaper because it restores the full smart zone, while the spec and tickets preserve the details.
