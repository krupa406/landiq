# M6 — Co-pilot Refinement

## Purpose

Conversational refinement of the brief, weights, and filters via Claude with typed tool use. Reads search state; proposes mutations; always shows the tradeoff; never gives advice. PRD §M6.

User surface for the LLM integration described in `07-copilot.md`. This doc is the user-facing slice.

## User Stories

- As **any user**, I want to say "nothing under 800k here, widen it" and have the map respond, so that I don't have to learn the filter UI.
- As **any user**, I want every proposed change to be previewed before commit, so that I stay in control.
- As **any user**, I want to ask "why is this area green?" and get a short explanation, so that I learn what's driving the score.
- As **any user**, I want the co-pilot to refuse advice clearly, so that I know its limits.

## UX Surface

Persistent drawer (desktop) / full-screen modal (mobile), accessed from `/map`.

```
┌──── Co-pilot ────────────────────────────────────── ✕ ─┐
│                                                       │
│  You: nothing under 800k here, widen it               │
│                                                       │
│  Co-pilot:                                            │
│  Budget is the binding constraint. Bumping your max   │
│  from $800k to $1.0m would add 124 listings across    │
│  17 suburbs.                                          │
│                                                       │
│  ┌─── Proposed change ───────────────────┐            │
│  │ Max sustainable purchase: $800k → $1m │            │
│  │ +124 matches, lifestyle avg unchanged │            │
│  │ [Apply]  [Undo]  [Tell me more]       │            │
│  └───────────────────────────────────────┘            │
│                                                       │
│  ┌────────────────────────────────────────────┐       │
│  │ Type a message…                            │  ↑    │
│  └────────────────────────────────────────────┘       │
│                                                       │
│  Indicative only — not financial advice. Sources:     │
│  Domain, NSW VG, ABS Census.                          │
└───────────────────────────────────────────────────────┘
```

Stitch frames:
- `// stitch:CopilotDrawer`
- `// stitch:CopilotMessageUser`
- `// stitch:CopilotMessageAssistant`
- `// stitch:CopilotProposalCard`

## Data Inputs

The co-pilot reads via tools (see `07-copilot.md` for schemas):
- `read_brief` — current brief.
- `read_search_state` — viewport, top areas, result counts, weights.
- `explain_score` — decomposition for a scope (cell/area/listing).
- `diagnose_empty_results` — binding constraint analysis.

It writes only via:
- `propose_mutation` — returns a preview.
- `confirm_mutation` — applies, bumps brief revision.

LLM has no direct DB access. State surface is small and versioned.

## Pydantic Models

```python
# backend/app/models/copilot.py
class MessageRole(str, Enum):
    USER = "user"
    ASSISTANT = "assistant"
    TOOL = "tool"

class CopilotMessageIn(BaseModel):
    brief_id: int
    text: str = Field(min_length=1, max_length=4000)

class CopilotToolCall(BaseModel):
    name: str                       # read_brief | propose_mutation | …
    args: dict
    preview: dict | None = None     # for propose_mutation, the simulated effect
    patch_id: str | None = None     # opaque; passed back on confirm

class CopilotMessageOut(BaseModel):
    id: int
    role: MessageRole
    content: str
    tool_calls: list[CopilotToolCall] = []
    created_at: datetime

class PreviewMutationRequest(BaseModel):
    brief_id: int
    patch: dict                     # partial Brief

class PreviewMutationResponse(BaseModel):
    patch_id: str
    preview: AffordabilityPreview | MapPreview     # discriminated by source

class MapPreview(BaseModel):
    matches_delta: int
    avg_score_delta: float
    component_deltas: dict[str, float]
    top_areas_added: list[str]
    top_areas_removed: list[str]
    coverage_pct: float

class ConfirmMutationRequest(BaseModel):
    brief_id: int
    patch_id: str
```

## SQLite Schema (additions)

`CopilotMessage` already in `02-database-schema.md`. New columns considered (not added):
- `model_version`, `token_count_in`, `token_count_out` — useful for cost tracking. Decision: defer; add when budgets become a real concern.

## API Surface

| Operation | Method | Path |
|---|---|---|
| `sendCopilotMessage` | POST | `/copilot/messages` (SSE stream) |
| `listCopilotMessages` | GET | `/copilot/{briefId}/messages` |
| `previewMutation` | POST | `/copilot/preview` |
| `confirmMutation` | POST | `/copilot/confirm` |

SSE event flow (recap from `03-backend-api.md`):

```
event: token        data: {"text": "Budget is the binding constraint. "}
event: tool_call    data: {"name": "propose_mutation", "patch_id": "p_a1b2", "preview": {...}}
event: tool_result  data: {"name": "diagnose_empty_results", "result": {...}}
event: done         data: {"message_id": 123}
```

## Frontend Integration

Components:
- `components/copilot/Drawer.tsx` — wraps `// stitch:CopilotDrawer`; manages open/closed state in `useUI`.
- `components/copilot/MessageList.tsx` — virtualised list of `useCopilotMessages(briefId)`.
- `components/copilot/MessageAssistant.tsx` — renders tokens + inline ProposalCard.
- `components/copilot/ProposalCard.tsx` — wraps `// stitch:CopilotProposalCard`; Apply triggers `confirmMutation`.
- `components/copilot/Composer.tsx` — text area + send; uses `useSendCopilotMessage`.

Hooks:
- `useCopilotMessages(briefId)` — TanStack query; loads on drawer open.
- `useSendCopilotMessage()` — opens an SSE connection via `fetchEventSource`; appends tokens optimistically.
- `useConfirmMutation()` — TanStack mutation; on success invalidates brief + score queries.

State:
- Drawer open/closed → `useUI`.
- Pending tool calls (assistant proposed, user not yet decided) → kept in message state; FE can still proceed (multiple unanswered proposals OK).

## Scoring Contribution

None — the co-pilot mutates the *inputs* to scoring (weights, brief fields), it doesn't add components.

## Refusal Behaviours

Same canon as `07-copilot.md`:

| User says | Co-pilot says |
|---|---|
| "Should I buy in Marrickville?" | "I can't recommend a specific purchase. I can show how Marrickville scores against your brief and what the tradeoffs are with nearby suburbs." |
| "What will this property be worth in 5 years?" | "I don't forecast individual prices. I can show 12-month growth from VG sales and the demand/supply context for the area." |
| "Which lender should I use?" | "I can show advertised mortgage rates from each bank's CDR product feed. Picking a lender is a decision for you and a licensed broker." |
| "What's my credit score?" | "I don't have access to your credit file. A licensed broker can pull a soft enquiry." |

Refusal copy goes through a static `refusals.yaml` to keep the wording consistent and reviewable.

## Edge Cases

| Case | Behaviour |
|---|---|
| LLM proposes an out-of-vocabulary feature | Server-side `propose_mutation` rejects with a structured error; LLM is fed the error and rephrases |
| User clicks Apply on a stale proposal (brief moved on) | Server detects brief revision mismatch; returns 409; FE re-fetches brief; surfaces "Proposal is stale; ask again" |
| Multiple proposals open simultaneously | All retained as cards; applying one invalidates others (since brief revision moved) — FE marks them "outdated" |
| User sends abusive content | Standard moderation refusal; logged |
| Token budget exhausted | Drawer surfaces a "co-pilot quota reached" notice; falls back to filter-only mode |
| Claude API outage | 502 from `/copilot/messages`; FE shows banner: "Co-pilot unavailable. Use filters to refine." |
| User pastes a competitor's listing URL | Co-pilot ignores URL; tells the user to enter address or use search bar |

## Verification

```bash
# Schema round-trip
pytest backend/tests/test_copilot_models.py -v

# Tool use end-to-end (recorded Claude responses via vcrpy)
pytest backend/tests/test_copilot_flow.py -v

# Refusal flows
pytest backend/tests/test_copilot_refusals.py -v

# Concurrency: applying stale proposal
pytest backend/tests/test_copilot_stale_apply.py -v
```

Manual e2e:

```ts
test("empty results → diagnose → preview → apply", async ({ page }) => {
  await openMap(page, { briefId: 1 });
  await setBudget(page, 600000);
  await expect(page.locator("[data-test=results-empty]")).toBeVisible();
  await openCopilot(page);
  await sendCopilot(page, "nothing here, widen");
  await expect(page.locator("[data-test=proposal-card]")).toBeVisible();
  await page.click("[data-test=proposal-apply]");
  await expect(page.locator("[data-test=results-empty]")).toBeHidden();
});
```

## Open Questions

- Voice input (Web Speech API) — parked.
- Co-pilot for financial profiling (M2) — currently same drawer, same tool surface; could move to a dedicated drawer if it gets confusing.
- Long-form explanation pages (linked from the drawer) when the user asks "tell me more" — defer; for now we expand the message inline.
