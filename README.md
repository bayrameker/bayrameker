# Bayram Eker

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build **NODERIQ** for mission intelligence and **QFlow Studio** for quantum workflows.

I work on **AI systems architecture**. I’m particularly interested in what people can independently verify about an agent’s work before they rely on it. That interest draws me to developer tools and formal verification.

My independent research explores quantum approaches to decision-making.

## Proof review in Rattle and AnTT

I’m interested in [Rattle](https://github.com/anthropics/rattle) because its contracts spell out who has to prove what. Strengthening a `requires` clause can make a function easier to verify while giving every caller more to prove.

In [Open Rattles](https://github.com/openrattles/rattle), the community fork, I extended AnTT’s [project reports](https://github.com/openrattles/rattle/pull/166) to show each open goal, its expected type, and its local assumptions. I also [improved diagnostics](https://github.com/openrattles/rattle/pull/181) to help developers see which inputs explain a failed proof attempt.

- **Contract review.** Could a review tool illustrate a change to `requires` or `ensures` with [one unchanged caller](https://github.com/openrattles/rattle/issues/382)? I’d like to see what the caller now has to prove or can no longer assume.
- **Proof repair.** With the contract held fixed, how often can an AI agent repair a proof from the goal and local assumptions alone? Does seeing the whole module help?

## AI agents and developer infrastructure

My work with the Model Context Protocol (MCP) spans resource discovery and continuous integration. I adapted the [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) client to read resources from servers that expose no tools. In [Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209), I extended the workflow report so an agent can distinguish queued jobs from running ones and identify the active CI step.

For the [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550), I designed and tested a retry policy for an agent that investigates GitHub issues. The key decision was when to stop retrying. Once the agent submits a comment, GitHub may have saved it even if the request times out.

[bayrameker.com](https://bayrameker.com/) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
