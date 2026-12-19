# Bayram Eker

I’m a software engineer, independent researcher, and founder of [Neura Parse](https://github.com/neuraparse). My work focuses on **developer tools, formal verification, and the reliability of AI agents**.

At Neura Parse, I work on **Noderiq** and **QFlow**. My independent research explores quantum approaches to decision-making.

## Formal verification and proof review

A proof checker establishes that a proof is valid for a given statement. A reviewer also needs to know whether that statement still guarantees what other code relies on.

In [Open Rattles](https://github.com/openrattles/rattle), the community fork of Rattle, I extended AnTT’s [project reports](https://github.com/openrattles/rattle/pull/166) to expose each open proof goal, its expected type, and the local assumptions available to solve it. I [improved failure diagnostics](https://github.com/openrattles/rattle/pull/181) so developers can see which input values explain a failed proof attempt.

In [an experiment with AnTT](https://github.com/openrattles/rattle/issues/382), I narrowed a theorem to a single case. All 90 modules still passed. Rechecking an unchanged caller revealed precisely which guarantee the revised theorem had lost.

## AI agents and developer infrastructure

My work with the Model Context Protocol (MCP) spans resource discovery and continuous integration. I adapted the [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) client to read resources from servers that expose no tools. In [Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209), I extended the workflow report so an agent can distinguish queued jobs from running ones and identify the active CI step.

For the [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550), I designed and tested a retry policy for an agent that investigates GitHub issues. The key decision was when to stop retrying. Once the agent submits a comment, GitHub may have saved it even if the request times out.

[bayrameker.com](https://bayrameker.com/) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
