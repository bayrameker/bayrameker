# Bayram Eker

I build developer tools that help people review what AI agents change.

I'm a software engineer, independent researcher, and founder of [Neura Parse](https://github.com/neuraparse), where I work on **Noderiq** and **QFlow**. I also study quantum approaches to decision-making.

## Proof review in AnTT

**All 90 modules passed, but the proof covered fewer cases.** In [a review experiment](https://github.com/openrattles/rattle/issues/382), I changed a theorem about every input to one about the unit element alone. A test using just that element passed too. A caller that needed the result for an arbitrary input caught the change.

In [Open Rattles](https://github.com/openrattles/rattle), the community fork of Rattle, I added [`antt report --goals`](https://github.com/openrattles/rattle/pull/166) so editors and agents can find unfinished proofs across a project and see the expected type and local context for each one.

## Agent integrations under review

- [OpenAI Cookbook](https://github.com/openai/openai-cookbook/pull/3550) — Allow webhook retries after a failed investigation while guarding against duplicate GitHub comments.
- [Claude Code Action](https://github.com/anthropics/claude-code-action/pull/2209) — Show which CI step is running when an agent checks a workflow over MCP.
- [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) — Let agents read resources from MCP servers that expose no tools.

[bayrameker.com](https://bayrameker.com/) · [LinkedIn](https://www.linkedin.com/in/bayrameker/) · [ORCID](https://orcid.org/0009-0003-0167-5763)
