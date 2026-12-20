# Bayram Eker

**The future of autonomous systems depends on what they can safely inherit.**

A checkpoint, a mission log and a probability estimate each carry part of the past into the next decision. I study when that information is enough to act and what to check when it falls short.

**AI Systems Architecture, Agent Reliability & Developer Infrastructure**

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build NODERIQ for mission intelligence and QFlow Studio for quantum workflows.

## Research and engineering

**AI agents · [WitnessPlan](https://github.com/bayrameker/witnessplan)**

An agent orders a book and loses the reply. By the time another agent takes over, a software update has changed where receipts are stored. The old checkpoint still opens. Can the new agent tell whether the book is already on its way?

I built WitnessPlan to find situations that look identical to an agent yet require different decisions. Its [upgrade check](https://github.com/bayrameker/witnessplan/blob/main/docs/upgrade.md) shows which receipts a new worker could miss and finds the shortest complete lookup plan when one exists. Related experiments cover [workers racing to retry an order](https://github.com/bayrameker/witnessplan/blob/main/docs/recovery.md) and [a delayed index update](https://github.com/bayrameker/witnessplan/blob/main/examples/dispatch_regression.antt) modeled in AnTT.

**Robotics · NODERIQ**

In a NODERIQ warehouse simulation, the robot reconnected before the operator’s map and the robot’s own position estimate agreed. I study what an operator taking over a mission can establish from the last known position and the task journal while those records catch up.

**Quantum computing · [QANTIS](https://bayrameker.com/research)**

Each new observation updates what a planner believes about its surroundings. In [our study on IBM Heron](https://arxiv.org/abs/2607.06760), we compared repeated belief updates from quantum hardware with exact Bayesian updates. We checked whether differences in those estimates would change the action a classical planner chose.

## Agent reliability tools

- **Tool interfaces** · [mcp-page-race](https://github.com/bayrameker/mcp-page-race) detects mixed schema revisions during discovery. [mcp-arg-probe](https://github.com/bayrameker/mcp-arg-probe) catches arguments lost or converted in transit.
- **Agent history and handoffs** · [a2a-subscribe-gap](https://github.com/bayrameker/a2a-subscribe-gap) checks whether subscribers received every artifact. [toolcall-cuts](https://github.com/bayrameker/toolcall-cuts) finds where to trim conversation history without separating calls from results.
- **Observability** · [otel-tool-links](https://github.com/bayrameker/otel-tool-links) tests whether a trace still connects a tool execution to the model call that requested it.

## Open source

In [Open Rattle](https://github.com/openrattleorg/rattle), the community fork of Anthropic’s Rattle, I added [proof goals and local assumptions](https://github.com/openrattleorg/rattle/pull/166) to AnTT’s JSON reports and [made failing inputs easier to find](https://github.com/openrattleorg/rattle/pull/181) in diagnostics.

I’ve proposed changes to [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550) for retrying failed investigations and [Promptfoo](https://github.com/promptfoo/promptfoo/pull/13404) for checking tool arguments in sequence. My MCP proposals cover [resource discovery in Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) and [active CI steps in Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209).

[bayrameker.com](https://bayrameker.com/) · [Books](https://bayrameker.com/book) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
