# 07 — Co-pilot

The conversational refinement layer. Reads brief + search state, mutates filters and scoring weights through typed tool calls, always shows the tradeoff, never gives advice.

PRD module M6 is the user surface; this doc covers the LLM integration.

## Decisions

| Concern | Choice |
|---|---|
| LLM | **Anthropic Claude — `claude-sonnet-4-6`** (cost/latency sweet spot for tool use) |
| Integration | **Anthropic Python SDK** (`anthropic` package) called from FastAPI |
| Streaming | **SSE** to FE (see `03-backend-api.md`) |
| Tool use | **Claude native tool use** (typed JSON schemas) |
| Memory | None across sessions; full transcript per brief stored in `copilot_message` table for replay + audit |
| Prompt caching | Yes — cache the system prompt + tool schema |

## Principles (re-asserted from PRD)

- **Conversational, not interrogative.** Adjust with the user; don't quiz them.
- **Tradeoff always shown.** Every adjustment quotes its delta.
- **Preview-and-confirm.** Mutations land only after user clicks Apply.
- **Never advice.** Frame options. Never tell the user what to do.

## System Prompt (sketch)

```
You are LandIQ Copilot, a conversational property-search refinement assistant for
Greater Sydney. You help the user shape their brief — filters, weights, anchors —
on a live map of personalised suitability scores.

You NEVER:
- Recommend buying or renting a specific property.
- Make financial advice (mortgage products, investment strategy).
- Quote a property valuation or future price.

You ALWAYS:
- Explain the tradeoff of any change you propose: matches added/removed, score deltas,
  components affected.
- Use the read_brief and read_search_state tools before proposing changes, so your
  proposal is grounded.
- Preview mutations via the propose_mutation tool. Only after the user clicks Apply
  is the brief actually changed (the client confirms by calling confirm_mutation).
- Quote sources by name from data-sources.md when explaining a score driver
  ("NSW Valuer General median sale price", "ABS Census 2021 SA2").
- Stay terse. Single short paragraph + the tool call.

Scope: Greater Sydney only. If asked about other markets, say so plainly and stop.
```

System prompt is cached (Anthropic ephemeral cache marker). Tool schemas cached together. Per-turn delta is small (user message + injected state).

## Tools (typed JSON schemas)

### `read_brief`

Reads the current brief.

```json
{
  "name": "read_brief",
  "description": "Read the current brief state including transaction, purpose, dwelling, features, anchors, lifestyle weights, risk tolerance, financial profile summary, and current scoring weights.",
  "input_schema": { "type": "object", "properties": {}, "required": [] }
}
```

Output: full `Brief` payload (matches `02-database-schema.md`).

### `read_search_state`

Reads current map view + result counts.

```json
{
  "name": "read_search_state",
  "input_schema": {
    "type": "object",
    "properties": {
      "include_results_sample": { "type": "boolean", "default": false }
    }
  }
}
```

Output:

```json
{
  "viewport": { "bbox": [lng_min, lat_min, lng_max, lat_max], "zoom": 11 },
  "selected_area": "Marrickville" | null,
  "result_count": 47,
  "top_areas": [{ "code": "117031326", "name": "Marrickville", "score": 78 }, ...],
  "score_distribution": { "p25": 41, "p50": 58, "p75": 71 },
  "weights_in_effect": { "A": 0.35, "P": 0.20, "L": 0.30, "R": 0.10, "V": 0.05 }
}
```

### `explain_score`

Reads "show the working" for a cell or area.

```json
{
  "name": "explain_score",
  "input_schema": {
    "type": "object",
    "properties": {
      "scope": { "enum": ["cell", "area", "listing"] },
      "ref": { "type": "string", "description": "h3 index, boundary code, or listing id" }
    },
    "required": ["scope", "ref"]
  }
}
```

Output: decomposition payload from `GET /briefs/{id}/score/explain`.

### `propose_mutation`

Proposes a brief mutation. Does NOT apply it. FE renders the preview card.

```json
{
  "name": "propose_mutation",
  "input_schema": {
    "type": "object",
    "properties": {
      "patch": {
        "type": "object",
        "description": "Partial Brief: any subset of dwelling, features, anchors, lifestyle_weights, risk_tolerance, scoring_weights, financial overrides.",
        "additionalProperties": true
      },
      "rationale": { "type": "string", "description": "One-sentence reason in plain English" }
    },
    "required": ["patch", "rationale"]
  }
}
```

Server-side:
1. Simulate the patched brief.
2. Re-score in dry-run mode.
3. Return preview:

```json
{
  "preview": {
    "matches_delta": +38,
    "avg_score_delta": -1.2,
    "component_deltas": { "L": -2.1, "A": +5.4 },
    "top_areas_added": ["Earlwood", "Tempe"],
    "top_areas_removed": ["Surry Hills"]
  },
  "patch_id": "p_a1b2c3"
}
```

LLM is instructed to render this preview as a single sentence + an Apply button (FE renders the button from the SSE `tool_call` event).

### `confirm_mutation`

Applies the previewed patch.

```json
{
  "name": "confirm_mutation",
  "input_schema": {
    "type": "object",
    "properties": { "patch_id": { "type": "string" } },
    "required": ["patch_id"]
  }
}
```

Server confirms previously simulated patch is still applicable (brief revision unchanged), applies it, bumps revision, returns new brief.

### `diagnose_empty_results`

Triggered by the LLM when the user says "nothing here" or `read_search_state` shows 0 results.

```json
{
  "name": "diagnose_empty_results",
  "input_schema": { "type": "object", "properties": {}, "required": [] }
}
```

Backend computes which constraint is the binding one:
- Single-variable relaxations: try widening budget, dwelling type, min beds, min land, geography.
- Returns: "Budget is the binding constraint — at $1.45m there are 4 SA2s with any listings, none matching dwelling=house. Bumping to $1.7m adds 11 SA2s and 64 listings."

LLM uses this output to suggest a `propose_mutation`.

## SSE Streaming Protocol

`POST /copilot/messages` returns `text/event-stream`:

```
event: token         data: {"text": "Dropping min land to 400 sqm "}
event: token         data: {"text": "adds 38 matches "}
event: token         data: {"text": "but lowers average lifestyle score by 2.1."}
event: tool_call     data: {"name": "propose_mutation", "args": {...}, "patch_id": "p_a1b2c3", "preview": {...}}
event: done          data: {"message_id": 123}
```

FE renders:
- Tokens as typewriter text.
- `tool_call` events as inline preview cards.
- `done` triggers final state commit + scroll to bottom.

## Mutation Lifecycle

```
User: "nothing under 800k here, widen it"
  ↓
LLM:
  1. read_search_state → confirms 0 results
  2. diagnose_empty_results → finds budget is binding
  3. propose_mutation({ financial.derived_max_purchase: 1_000_000 },
                      rationale: "Lift max budget to $1m to surface inner-ring options")
  ↓
FE receives `tool_call` SSE: renders Preview card
  "Bumping budget to $1m adds 17 SA2s and 124 listings. Lifestyle avg unchanged.
   [Apply] [Undo] [Tell me more]"
  ↓
User clicks Apply
  ↓
FE: POST /api/copilot/confirm { patch_id: "p_a1b2c3" }
  ↓
Server: applies patch, bumps brief.revision, re-runs score
  ↓
FE: invalidates ["brief", id], ["brief", id, "score"]
  ↓
Map re-renders, right panel updates, co-pilot adds:
  "Updated. Now showing 124 listings across 17 SA2s. Strongest fit: Tempe, Earlwood."
```

## State-Read Contract

The LLM only sees what the read tools return. It never has wholesale access to the database. This:

- Bounds the prompt context length (tool outputs are summarised).
- Lets us version the read shape independent of DB schema.
- Allows future PII redaction inside the read tool (e.g. financial details).

## Refusal Patterns

- "Should I buy in Marrickville?" → "I can't recommend a specific purchase. I can show how Marrickville scores against your brief and what the tradeoffs are with nearby suburbs."
- "What will this property be worth in 5 years?" → "I don't forecast individual prices. I can show 12-month growth from VG sales and the demand/supply context for the area."
- "Which lender should I use?" → "I can show advertised mortgage rates from each bank's CDR product feed. Picking a lender is a decision for you and a licensed broker."

## Cost & Latency Guardrails

- Per-brief daily token budget (config in `rates.yaml`, default ~30k tokens).
- When budget exhausted, FE silently downgrades the co-pilot to "filter mutation suggestions" without LLM (rule-based).
- Prompt cache hit reduces per-turn cost to ~user input + ~1k overhead.
- Streaming reduces perceived latency; tool calls execute server-side concurrently while tokens stream.

## Audit / Replay

Every turn persisted to `copilot_message`:
- `role` (user | assistant | tool).
- Full content.
- Tool calls + their results.
- Brief revision at turn start.

Lets a developer reconstruct any decision the user made via chat. Also fuels regression tests once we have a corpus.

## Tool Implementation (server side, sketch)

```python
# backend/app/copilot/tools.py
from anthropic import Anthropic

client = Anthropic()

TOOLS = [READ_BRIEF, READ_SEARCH_STATE, EXPLAIN_SCORE, PROPOSE_MUTATION,
         CONFIRM_MUTATION, DIAGNOSE_EMPTY_RESULTS]

async def run_turn(brief_id: int, user_text: str):
    history = load_messages(brief_id)
    messages = [
        *history,
        {"role": "user", "content": user_text},
    ]
    while True:
        resp = await client.messages.create(
            model="claude-sonnet-4-6",
            system=[{"type": "text", "text": SYSTEM_PROMPT, "cache_control": {"type": "ephemeral"}}],
            tools=TOOLS,
            messages=messages,
            stream=True,
        )
        async for event in resp:
            if event.type == "content_block_delta" and event.delta.type == "text_delta":
                yield SSE("token", {"text": event.delta.text})
            elif event.type == "content_block_stop" and event.content_block.type == "tool_use":
                tool_name = event.content_block.name
                tool_input = event.content_block.input
                result = await execute_tool(tool_name, tool_input, brief_id)
                yield SSE("tool_call", {"name": tool_name, "args": tool_input, **result})
                messages.append({"role": "assistant", "content": [event.content_block]})
                messages.append({"role": "user", "content": [{"type": "tool_result",
                                                              "tool_use_id": event.content_block.id,
                                                              "content": json.dumps(result)}]})
                break    # re-invoke LLM with tool result
            elif event.type == "message_stop":
                yield SSE("done", {"message_id": persist_messages(brief_id, messages)})
                return
```

## Verification

```bash
# Tool schema valid against Anthropic API
pytest backend/tests/test_copilot_schema.py -v

# End-to-end: empty result → diagnose → propose → preview → confirm
pytest backend/tests/test_copilot_flow.py -v

# Refusal tests
pytest backend/tests/test_copilot_refusals.py -v

# Token budget guard
pytest backend/tests/test_copilot_budget.py -v
```

## Open Items

- Personality / tone tuning post-MVP — start neutral and professional.
- Multi-turn corrections ("actually undo that") — handle via `confirm_mutation` with revert + a `revert_to(revision)` admin tool.
- Voice input via Web Speech API — parked.
- Co-pilot for the affordability flow (M2) — currently scoped here as part of the same tool surface; could split if it gets complex.
