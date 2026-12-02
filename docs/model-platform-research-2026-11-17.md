# Model platform research — 2026-11-17

Status: research notes and recommendations for discussion. No stack, service,
model, paid account, or routing threshold has been selected by the user.

## User intent

Compare multiple model families for an everyday fast, economical agent and a
more capable reasoning agent invoked when justified. Preserve the ability to
experiment with models from different companies. Windows remains the preferred
development host and the robot remains a separate API client/device project.

## Distinctions

- A model is an inference engine. An agent adds a role, context, tools and a loop.
- A model gateway supplies access to models/providers. Agent orchestration
  controls tasks, handoffs, shared memory and stopping conditions.
- Provider selection for one model is different from escalating a task to a
  more expensive model. Provider retries must not bypass the core's budget.
- Different agents may use different models, or share one model. They need not
  all be invoked on every turn.

## Options supported by primary documentation

| Option | Documented capabilities | Tradeoff / assessment |
| --- | --- | --- |
| Hosted OpenRouter | Common model API, provider preferences for price/latency/throughput, fallbacks | Convenient initial model comparison; intermediary dependency and service fees |
| Direct model APIs behind our interface | Pydantic AI documents adapters for OpenAI, Google, Anthropic, Groq, OpenRouter and others | More provider accounts/configuration; access to native features without requiring a hosted aggregator |
| LiteLLM SDK or self-hosted gateway | Common provider interface, retries/fallbacks, proxy cost tracking and keys | Useful when shared gateway administration is needed; running a proxy adds an operational component |

These options can be changed or combined later; do not initially stack multiple
gateway abstractions without a demonstrated need. A common request format does
not make all models equivalent in tools, structured outputs or context behavior.

## Recommendation to discuss

Start with a small Python application on Windows. FastAPI is a candidate for
the core API; Pydantic AI is a candidate for model/tool integration. OpenRouter
is the recommended initial experiment gateway, kept behind a replaceable model
interface. SQLite is a candidate initial persistent event/memory store.

Keep task lifecycle, budget, validation, tool authorization and escalation rules
in our application. Start with a fast role and a deep role, not a mandatory
multi-agent debate. Add LangGraph if long-running workflows and checkpoint/resume
requirements justify its stateful orchestration facilities. This is a proposal,
not a selected architecture or an implementation plan.

## Routing sketch for discussion

- Deterministic path: known rules and safety handling without LLM dependency.
- Everyday role: compact retrieved context, routine conversation and tool choice.
- Deep role: selected difficult tasks or evidenced failures, with explicit limits.
- Handoffs carry a concise task, evidence and result; do not depend on transfer of
  private model reasoning. Memory and task state belong to the application.
- Streaming prose is not a completed, validated tool command. Physical action
  remains subject to adapter validation and feedback.

## How to select models

Evaluate a speed-oriented Gemini candidate, a small OpenAI candidate and a
tool-capable model served by a speed-oriented host such as Groq, subject to actual
account/model availability. Groq is a provider, not one model. Compare stronger
reasoning candidates separately. Do not declare a brand the winner in advance.

Use identical representative requests, memory context and tool schemas. Measure
time to first text, time to a valid tool request, total completion time, normal
and slow-case latency, success, unnecessary escalation and total cost per
successful task including retries/reasoning. Include ambiguous requests,
provider failure, memory retrieval and malformed tool outputs. Test relevant
languages. Repeated runs and fixed provider/model settings matter.

If using a gateway, also compare a direct endpoint for finalists where available.
Check native Windows dependency installation during implementation. No benchmark,
installation or paid API call was performed for this research.

## Primary sources checked

- OpenRouter quickstart: https://openrouter.ai/docs/quickstart
- OpenRouter provider routing: https://openrouter.ai/docs/guides/routing/provider-selection
- OpenRouter fees/pricing: https://openrouter.ai/pricing
- LiteLLM overview: https://docs.litellm.ai/docs/
- Pydantic AI providers: https://pydantic.dev/docs/ai/models/overview/
- Google model catalog: https://ai.google.dev/gemini-api/docs/models
- Groq tool use: https://console.groq.com/docs/tool-use/overview
- LangGraph overview: https://docs.langchain.com/oss/python/langgraph/overview
- FastAPI: https://fastapi.tiangolo.com/
- Python SQLite: https://docs.python.org/3/library/sqlite3.html

Docs establish advertised capabilities, not performance on this PC or account.
Pricing, catalogs and feature support must be checked again before configuration.
