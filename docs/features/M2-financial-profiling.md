# M2 — Financial Profiling

## Purpose

Translate raw household financials into a defensible, indicative affordability envelope (max sustainable purchase for buyers, sustainable rent band for renters). Frame everything as **indicative and educational only, not credit assistance**. PRD §M2.

## User Stories

- As a **first-home buyer**, I want to enter income and savings and get a realistic budget, so that I stop looking at listings I can't afford.
- As an **upgrader**, I want to model "what if rates rise 1%", so that I understand my buffer.
- As a **renter**, I want a sustainable weekly rent band, so that the suitability map is filtered to listings I can actually take on.
- As **any user**, I want to see *why* my budget is what it is, so that I trust the number.

## UX Surface

`/brief/financials` route. Form-driven with live derived numbers on the right.

```
┌──────────────────────────────────────────────────────────────────────┐
│  Brief > Financials                                                  │
├──────────────────────────────────────────────────────────────────────┤
│  Gross annual income     [_________]   ┌── Your envelope ─────────┐  │
│  Employment              [PAYE   ▼]    │ Borrowing capacity:      │  │
│  Other income            [_________]   │   $1,180,000             │  │
│  Existing debts          [_________]   │ Stamp duty (FHBAS conc.) │  │
│  Card limits             [_________]   │   $0                     │  │
│  Dependants              [   0   ]     │ LMI (deposit 12%):       │  │
│  Monthly expenses        [_________]   │   ~$12,400               │  │
│  Deposit (incl. costs)   [_________]   │ Max sustainable purchase │  │
│                                        │   $1,418,400             │  │
│  Interest rate scenario  [6.2% ▼]      │ Comfort price (15% h/r): │  │
│  Loan term               [30 yrs▼]     │   $1,205,640             │  │
│                                        │                          │  │
│  [ Connect bank (CDR) — coming soon ]  │ [Show the working ▼]     │  │
│                                        └──────────────────────────┘  │
│  Disclosure: figures are indicative only and not credit assistance.  │
│  We recommend you confirm borrowing capacity with a licensed broker. │
└──────────────────────────────────────────────────────────────────────┘
```

Stitch frames:
- `// stitch:FinancialsForm`
- `// stitch:EnvelopePanel`
- `// stitch:ScenarioControls`

"Show the working" expands a breakdown panel: gross → tax → net → expenses → serviceable surplus → capacity at scenario rate; deposit → minus acquisition costs → equity → LVR.

## Data Inputs

| Source | Bucket | Purpose |
|---|---|---|
| `revenue_nsw_transfer_duty` (scrape) | E | Stamp duty schedule by buyer type |
| `revenue_nsw_fhbas` (scrape) | E | First Home Buyer Assistance Scheme thresholds |
| `revenue_nsw_fhog` (scrape) | E | First Home Owner Grant amounts |
| `revenue_nsw_land_tax` (scrape) | E | Annual holding-cost component |
| `housing_australia_hgs` (scrape) | E | Federal HGS eligibility (LMI waived path) |
| `help_to_buy_caps` (scrape) | E | Shared-equity price caps by postcode |
| `rba_cash_rate` | A | Default scenario rate floor |
| `apra_madis` | A | Industry-context references |
| `cdr_prd_*` | A | Lender comparison; advertised rates for scenario picker |
| `helia_lmi_estimator`, `qbe_lmi_guide` | E | LMI premium tables |

All scraped tax/duty/grant payloads land in `RatesConfig` (`02-database-schema.md`) under versioned `rule_set` rows. Local `rates.yaml` ships a snapshot for offline dev.

CDR (open banking) explicitly **deferred** at MVP — see Open Questions.

## Pydantic Models

```python
# backend/app/models/financials.py
class EmploymentType(str, Enum):
    PAYE = "paye"
    SELF_EMPLOYED = "self_employed"
    CASUAL = "casual"
    CONTRACTOR = "contractor"

class FinancialInput(BaseModel):
    gross_income_annual: float = Field(gt=0)
    employment_type: EmploymentType
    other_income_annual: float = Field(ge=0, default=0)
    existing_debt_monthly: float = Field(ge=0, default=0)
    credit_card_limits_total: float = Field(ge=0, default=0)
    dependants: int = Field(ge=0, default=0)
    monthly_expenses: float = Field(gt=0)
    deposit: float = Field(ge=0)
    rate_scenario_pct: float = Field(gt=0, lt=20)
    loan_term_years: int = Field(default=30, ge=10, le=40)
    occupancy: Literal["owner_occupier", "investor"] = "owner_occupier"
    is_first_home_buyer: bool = False
    purchase_state: Literal["NSW"] = "NSW"

class AffordabilityResult(BaseModel):
    borrowing_capacity: float
    transfer_duty: float
    transfer_duty_concession: float
    fhog_amount: float
    lmi_premium: float
    other_acquisition_costs: float
    max_sustainable_purchase: float
    comfort_price: float
    lvr_at_max: float
    monthly_repayment_at_max: float
    weekly_rent_band: tuple[float, float] | None
    binding_constraint: Literal["capacity", "deposit", "lvr", "comfort"]
    decomposition: AffordabilityDecomposition
    disclosures: list[str]

class AffordabilityDecomposition(BaseModel):
    net_monthly_income: float
    net_monthly_after_expenses: float
    serviceability_buffer_pct: float
    debt_servicing_monthly: float
    surplus_for_loan: float
    sources: dict[str, str]      # which Bucket source + version contributed each rule
```

`disclosures` is a list of plain-English statements rendered in the UI ("Stamp duty exempt under FHBAS at this price", "LMI applies because LVR > 80%", etc.).

## SQLite Schema (additions)

`FinancialProfile` + `RatesConfig` already in `02-database-schema.md`. No new tables.

`RatesConfig` rule sets used by this module:

| `rule_set` | Payload shape |
|---|---|
| `transfer_duty_nsw` | brackets: list of `{lower, upper, fixed, marginal_pct}` |
| `fhbas` | thresholds: `{exempt_max, concession_max, occupier_residency_months}` |
| `fhog` | `{amount, eligible_new_build_only, max_price}` |
| `hgs_federal` | `{caps_by_postcode: {2204: 1300000, ...}}` |
| `help_to_buy` | `{caps_by_postcode: {...}}` |
| `apra_buffer` | `{serviceability_buffer_pct: 3.0}` |
| `hem` | placeholder (Bucket E/excluded paid) — at MVP use a heuristic from monthly_expenses + ABS region |

## API Surface

| Operation | Method | Path |
|---|---|---|
| `upsertFinancials` | POST | `/briefs/{id}/financials` |
| `runFinancialScenario` | POST | `/briefs/{id}/financials/scenario` |
| `explainFinancials` | GET | `/briefs/{id}/financials/explain` |

Scenario route does not persist; returns `AffordabilityResult` for the requested rate/deposit/term.

Explain route returns the full `AffordabilityDecomposition` including rule_set versions used.

## Backend Calculations

### Borrowing capacity

```
gross_total = gross_income_annual + other_income_annual
net_monthly = after_tax(gross_total) / 12       # tax via ATO PAYG tables (encoded constant)
allowance_for_deps = dependants * HEM_dependant_monthly
available_for_servicing = net_monthly - monthly_expenses - allowance_for_deps - (credit_card_limits_total * 3% / 12)

# APRA serviceability buffer
assessment_rate = rate_scenario_pct + apra_buffer.serviceability_buffer_pct
monthly_rate = assessment_rate / 12 / 100
n = loan_term_years * 12
max_loan = available_for_servicing / monthly_rate * (1 - (1 + monthly_rate) ** -n)
borrowing_capacity = max(0, max_loan - existing_debt_monthly * n)   # rough debt offset
```

### Acquisition costs

```
def transfer_duty(price, brackets, fhb_concession):
    duty = piecewise(price, brackets)
    if fhb_concession.applies(price):
        duty = fhb_concession.reduced(price, duty)
    return duty

def lmi(loan_amount, lvr):
    if lvr <= 0.80: return 0
    return lmi_table_lookup(loan_amount, lvr)   # parsed from QBE / Helia
```

Other costs: conveyancing (flat $1500 placeholder), inspection ($600), lender fees ($600).

### Max sustainable purchase

```
def max_purchase(deposit, borrowing_capacity):
    candidates = []
    for price in bisect_range(0, deposit + borrowing_capacity, step=10_000):
        duty = transfer_duty(price, ...)
        other = 2_700
        loan_needed = price - (deposit - duty - other)
        if loan_needed > borrowing_capacity: break
        lvr = loan_needed / price
        lmi_p = lmi(loan_needed, lvr)
        if loan_needed + lmi_p > borrowing_capacity: break
        candidates.append((price, lvr, lmi_p))
    return candidates[-1] if candidates else None
```

Identify *binding constraint*: capacity (capacity hits ceiling first), deposit (deposit hits the loan-to-value floor), LVR (over 95%), or comfort (already in headroom range).

### Weekly rent band (renters)

```
serviceable_for_rent = net_monthly - monthly_expenses - allowance_for_deps
default_share = 0.30 * gross_total / 52        # 30% of gross gross-weekly
stretch_share = 0.35 * gross_total / 52
return (round(default_share, -5), round(stretch_share, -5))    # rounded $5
```

## Frontend Integration

Components:
- `components/financials/Form.tsx` — wraps `// stitch:FinancialsForm`.
- `components/financials/EnvelopePanel.tsx` — live derived figures, reads `useFinancials()`.
- `components/financials/Scenario.tsx` — rate/term/deposit sliders, debounced calls to `/scenario`.
- `components/financials/Disclosure.tsx` — fixed footer text + link to broker referral page.

Hooks:
- `useFinancials(briefId)` — TanStack query for current profile.
- `useAffordabilityScenario(input)` — debounced 300ms; calls `/scenario`.

State: financial profile lives in DB (not Zustand), since recompute belongs on server with versioned rule sets.

## Scoring Contribution

Drives **A** (affordability fit) and gates exclusions. `max_sustainable_purchase` (buy) or `weekly_rent_band` (rent) is the single number the scoring engine consumes — derivation lives here, not in scoring.

## Edge Cases

| Case | Behaviour |
|---|---|
| Income too low to service any loan | `binding_constraint = capacity`; `max_sustainable_purchase = deposit - acquisition_costs`; show rent band as a fallback |
| Deposit alone covers a low-price purchase but no loan capacity exists | Show as "cash purchase only" — no loan |
| LVR > 95% | Refuse to project; surface a flag "needs >5% deposit" |
| Foreign / non-resident | Surcharge purchaser duty added (NSW 8%) once we ingest the rule; flag as out of scope at MVP |
| Joint applicants | Single combined gross income field at MVP; split inputs in P1 |
| Self-employed | Same calc; flag in disclosure that lenders typically require 2y returns |
| Investor occupancy | Use higher assessment rate (CDR-derived investor variable rate); excludes FHOG/FHBAS |
| HGS-eligible (5% deposit, no LMI) | Toggle; suppresses LMI; price cap from `help_to_buy_caps` applied |

## Compliance Boundaries

- Every page footer + every derived number tooltip: "Indicative only — not credit assistance under the NCCP Act. Confirm with a licensed broker."
- No mention of specific lender products as "best for you".
- No prediction of approval likelihood.
- CDR ingestion deferred until legal review of intermediary contract.

PRD §13 reaffirmed. Treat this module as the highest legal-risk surface; reviewer sign-off gates production launch.

## Verification

```bash
# Calculator regression suite (golden numbers)
pytest backend/tests/test_affordability_golden.py -v

# Scenario API debounce
pytest backend/tests/test_financial_scenario.py -v

# RatesConfig versioning
pytest backend/tests/test_rates_config.py -v
# asserts: changing rule_set version produces deterministic new result for same input

# Lint disclosure copy presence
python -m app.financials.copy_audit   # fails build if any UI surface missing disclosure
```

Manual e2e:

```ts
test("first home buyer FHBAS path", async ({ page }) => {
  await page.goto("/brief/financials");
  await page.fill('[name="gross_income_annual"]', "120000");
  await page.fill('[name="monthly_expenses"]', "3200");
  await page.fill('[name="deposit"]', "100000");
  await page.check('[name="is_first_home_buyer"]');
  await expect(page.locator("text=Stamp duty exempt under FHBAS")).toBeVisible();
});
```

## Open Questions

- **CDR at MVP yes/no.** Decision: no — manual only. Reasoning: CDR Representative onboarding via Basiq/Adatree adds 4–6 weeks; manual flow proves the rest of the UX first. Re-evaluate post launch.
- **HEM source.** Melbourne Institute HEM is licensed (paid). At MVP, use a heuristic of `max(monthly_expenses_user, ABS_LGA_median_expense)`. Document the heuristic in `RatesConfig.payload.notes` so the substitution is auditable.
- **Joint applicants.** Defer to v0.2.
