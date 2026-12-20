# Bayram Eker

**AI Systems Architecture, Agent Reliability & Developer Infrastructure**

I build tools that help developers check whether an AI agent has enough evidence to act.

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build NODERIQ for mission intelligence and QFlow Studio for quantum workflows. My [independent research](https://bayrameker.com/research) explores quantum approaches to decision-making.

## WitnessPlan

A job is missing from an index. Did it never run, or has the index fallen behind? Retrying could finish the work or do it twice.

I built [WitnessPlan](https://github.com/bayrameker/witnessplan), a small language for specifying what an agent can observe and which actions each situation permits. It finds a decision tree with the lowest worst-case observation cost, or identifies cases where the available evidence cannot support a decision.

The [dispatch example](https://github.com/bayrameker/witnessplan/blob/main/examples/dispatch_regression.antt) uses the AnTT proof assistant to show how the same retry policy satisfies its original contract and fails when we account for a delayed index update.

## Agent reliability tools

- **Tool interfaces** · [mcp-page-race](https://github.com/bayrameker/mcp-page-race) detects mixed schema revisions during discovery. [mcp-arg-probe](https://github.com/bayrameker/mcp-arg-probe) catches arguments lost or converted in transit.
- **Agent history and handoffs** · [a2a-subscribe-gap](https://github.com/bayrameker/a2a-subscribe-gap) checks whether subscribers received every artifact. [toolcall-cuts](https://github.com/bayrameker/toolcall-cuts) finds where to trim conversation history without separating calls from results.
- **Observability** · [otel-tool-links](https://github.com/bayrameker/otel-tool-links) tests whether a trace still connects a tool execution to the model call that requested it.

## Open source

In [Open Rattle](https://github.com/openrattleorg/rattle), the community fork of Anthropic’s Rattle, I added [proof goals and local assumptions](https://github.com/openrattleorg/rattle/pull/166) to AnTT’s JSON reports and [made failing inputs easier to find](https://github.com/openrattleorg/rattle/pull/181) in diagnostics.

I’ve proposed changes to [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550) for retrying failed investigations and [Promptfoo](https://github.com/promptfoo/promptfoo/pull/13404) for checking tool arguments in sequence. My work on MCP integrations covers [resource discovery in Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) and [active CI steps in Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209).

[bayrameker.com](https://bayrameker.com/) · [Books](https://bayrameker.com/book) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
