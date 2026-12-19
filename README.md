# Bayram Eker

**AI Systems Architecture, Agent Reliability & Developer Infrastructure**

I’m the founder and technical lead at [Neura Parse](https://github.com/neuraparse), where we build **NODERIQ** for mission intelligence and **QFlow Studio** for quantum workflows.

I design systems that help developers verify an agent’s actions and decide when it’s safe to retry. My independent research explores quantum approaches to decision-making.

## AI systems architecture

When an agent can edit both a function and its contract, a successful check can hide a weaker guarantee. In [Rattle](https://github.com/anthropics/rattle), I tested a way to make that change visible by [checking the same caller across revisions](https://github.com/openrattles/rattle/issues/382).

In [Open Rattles](https://github.com/openrattles/rattle), the community fork, I extended AnTT’s [JSON reports](https://github.com/openrattles/rattle/pull/166) to expose the expected type and local assumptions for each unresolved goal. I also [refined the diagnostics](https://github.com/openrattles/rattle/pull/181) to highlight the input values behind a failed check.

## Agent reliability

An agent can call the right tool twice and still perform the steps in the wrong order. For [Promptfoo](https://github.com/promptfoo/promptfoo/pull/13404), I developed a way to check the arguments of each call in sequence. The test can specify that the first call saves a draft and the second finalizes it.

For the [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550), I designed and tested a retry policy for an agent that investigates GitHub issues. A failed investigation can restart. Once the agent begins posting a comment, automatic retries stop because GitHub may have saved the comment even if the request times out.

## Developer infrastructure

My work on the Model Context Protocol (MCP) focuses on what agents can discover about the systems they use. I adapted [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) to read resources from servers that expose no tools. For [Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209), I added job status and active step details so an agent can distinguish a queued workflow job from one already running tests.

[bayrameker.com](https://bayrameker.com/) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
