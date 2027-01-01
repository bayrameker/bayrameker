<h1>
  <picture>
    <source media="(max-width: 500px)" srcset="assets/bayram-eker-mobile.webp">
    <img src="assets/bayram-eker.webp" width="100%" alt="Bayram Eker">
  </picture>
</h1>

I like turning *“it only happens sometimes”* into a test you can run.

I started [Neura Parse](https://github.com/neuraparse), where we build [NODERIQ](https://bayrameker.com/systems#noderiq) for robot missions and [QFlow Studio](https://bayrameker.com/systems#qflow) for quantum computing.

## What I’m building

**[Aftervote](https://github.com/bayrameker/aftervote)** lets me change what a gesture means after the original signal is gone. [Try two movements](https://bayrameker.github.io/aftervote/#en). Pick *Next*, then *Back*. The answer swaps sides while the two stored bytes stay the same.

**[WaitProbe](https://github.com/bayrameker/waitprobe)** checks what a workflow remembers after each reply. In a [LangGraph.js 1.8.2 test](https://github.com/bayrameker/waitprobe/blob/main/results/README.md), I tried 13 ways to pick paper, ink and a font for a print job. All 13 orders came out right. In 12, the saved state still marked an answered question as pending.

**[WitnessPlan](https://github.com/bayrameker/witnessplan)** lets you [replay a race between two AI agents](https://github.com/bayrameker/witnessplan/blob/main/docs/recovery.md). You order a book, the request times out, and both agents try again. What should they check so you get exactly one copy?

My smaller tools catch [inconsistent tool lists](https://github.com/bayrameker/mcp-page-race), [missing arguments](https://github.com/bayrameker/mcp-arg-probe), [gaps in agent handoffs](https://github.com/bayrameker/a2a-subscribe-gap), [orphaned tool results](https://github.com/bayrameker/toolcall-cuts) and [ambiguous traces](https://github.com/bayrameker/otel-tool-links).

## Patches that landed

- **[Symfony](https://github.com/symfony/symfony/pull/70530)** · Kept tagged YAML values like `false` and `5` from turning into strings in inline lists.
- **[vercel-labs/skills](https://github.com/vercel-labs/skills/pull/3375)** · Made recursive sync skip excluded packages and [fixed a duplicate YAML key on rename](https://github.com/vercel-labs/skills/pull/3207).
- **[Open Rattle](https://github.com/openrattleorg/rattle/pull/166) & [Guizo](https://github.com/guizo-lang/guizo/pull/380)** · Helped expose unfinished proof goals and their local assumptions in project reports.
- **[llama-swap](https://github.com/mostlygeek/llama-swap/pull/1519)** · Made the chat show why a model failed to start, even when the server returned `200 OK`.
- **[PREEMDESK](https://github.com/Carkhass/PREEMDESK/pull/5)** · Fixed uptime reports that could hide short outages.

[My merged pull requests in other projects](https://github.com/search?q=author%3Abayrameker+is%3Apr+is%3Amerged+-user%3Abayrameker&type=pullrequests)

## Changes I’ve proposed

- [LangGraph.js](https://github.com/langchain-ai/langgraphjs/pull/3683) · Keep the selected question in sync with the first one shown.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/179657) · Discard a tool list if it changes between pages.
- [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent/pull/1183) · Find resources on MCP servers that offer no tools.
- [RAGFlow](https://github.com/infiniflow/ragflow/pull/24512) · Report cancellations when the client requests a single response.
- [Promptfoo](https://github.com/promptfoo/promptfoo/pull/13404) · Check the arguments of each tool call in a sequence.

## Off GitHub

I’ve written about [when robots need a hand](https://bayrameker.com/blog/the-gap-noderiq-closes/) and [what 45 experiments on IBM Heron taught us](https://bayrameker.com/blog/what-45-experiments-taught-us/). Here’s [our QANTIS paper](https://arxiv.org/abs/2607.06760).

[bayrameker.com](https://bayrameker.com/) · [Writing](https://bayrameker.com/blog) · [Books](https://bayrameker.com/book) · [Research](https://bayrameker.com/research) · [LinkedIn](https://www.linkedin.com/in/bayrameker) · [ORCID](https://orcid.org/0009-0003-0167-5763)
