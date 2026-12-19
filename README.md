# Bayram Eker

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build **NODERIQ** for mission intelligence and **QFlow Studio** for quantum workflows.

I work on **AI systems architecture** and developer tools for independently verifying changes made by AI agents.

My independent research explores quantum approaches to decision-making.

## Developer tooling for Rattle and AnTT

A function can satisfy a revised contract while breaking code that relied on the original guarantee. In my work with [Rattle](https://github.com/anthropics/rattle), I’ve been exploring how to surface that risk during code review by [checking the same caller across revisions](https://github.com/openrattles/rattle/issues/382).

In [Open Rattles](https://github.com/openrattles/rattle), the community fork, I extended AnTT’s [JSON reports](https://github.com/openrattles/rattle/pull/166) to expose the expected type and local assumptions for each unresolved goal. I also [refined the diagnostics](https://github.com/openrattles/rattle/pull/181) to highlight the input values behind a failed check.

## AI agents and developer infrastructure

My work with the Model Context Protocol (MCP) spans resource discovery and continuous integration. I adapted the [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) client to read resources from servers that expose no tools. In [Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209), I extended the workflow report so an agent can distinguish queued jobs from running ones and identify the active CI step.

For the [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550), I designed and tested a retry policy for an agent that investigates GitHub issues. The key decision was when to stop retrying. Once the agent submits a comment, GitHub may have saved it even if the request times out.

[bayrameker.com](https://bayrameker.com/) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
