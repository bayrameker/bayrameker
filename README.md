# Bayram Eker

**AI Systems Architecture, Agent Reliability & Developer Infrastructure**

I build developer tools for AI agents that need to resume interrupted work. I study what one worker must record so the next can tell which actions have already taken effect.

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build NODERIQ for mission intelligence and QFlow Studio for quantum workflows. I use simulated robot missions to study what an operator can learn from a task journal after an interruption. My [independent research](https://bayrameker.com/research) explores quantum approaches to decision-making.

## WitnessPlan

An agent orders a book and loses the reply. Its checkpoint says to look for the receipt on shard `0`. Overnight, a deployment moves some orders to shard `1`. The next worker checks `0` and finds nothing. **Is it safe to order the book again?**

I built [WitnessPlan](https://github.com/bayrameker/witnessplan) to make questions like this testable. It can show two histories that look identical to a worker but require different decisions.

My current focus is **recovery across software versions**. The [upgrade check](https://github.com/bayrameker/witnessplan/blob/main/docs/upgrade.md) shows which receipts a new worker could miss when it reads older checkpoints. When a complete search is possible, it finds the minimum number of lookups needed in the worst case.

Two related experiments cover [workers racing to retry the same order](https://github.com/bayrameker/witnessplan/blob/main/docs/recovery.md) and [a retry rule that fails when an index falls behind](https://github.com/bayrameker/witnessplan/blob/main/examples/dispatch_regression.antt). The second uses Open Rattle’s AnTT proof assistant.

## Agent reliability tools

- **Tool interfaces** · [mcp-page-race](https://github.com/bayrameker/mcp-page-race) detects mixed schema revisions during discovery. [mcp-arg-probe](https://github.com/bayrameker/mcp-arg-probe) catches arguments lost or converted in transit.
- **Agent history and handoffs** · [a2a-subscribe-gap](https://github.com/bayrameker/a2a-subscribe-gap) checks whether subscribers received every artifact. [toolcall-cuts](https://github.com/bayrameker/toolcall-cuts) finds where to trim conversation history without separating calls from results.
- **Observability** · [otel-tool-links](https://github.com/bayrameker/otel-tool-links) tests whether a trace still connects a tool execution to the model call that requested it.

## Open source

In [Open Rattle](https://github.com/openrattleorg/rattle), the community fork of Anthropic’s Rattle, I added [proof goals and local assumptions](https://github.com/openrattleorg/rattle/pull/166) to AnTT’s JSON reports and [made failing inputs easier to find](https://github.com/openrattleorg/rattle/pull/181) in diagnostics.

I’ve proposed changes to [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550) for retrying failed investigations and [Promptfoo](https://github.com/promptfoo/promptfoo/pull/13404) for checking tool arguments in sequence. My MCP proposals cover [resource discovery in Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) and [active CI steps in Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209).

[bayrameker.com](https://bayrameker.com/) · [Books](https://bayrameker.com/book) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
