# Landiq — Consumer Property Discovery and Decision Platform

> **Bring senior developer thinking to the consumer, and put the tools to act on it directly in their hands, end to end.**

**Market:** Greater Sydney, NSW · **Status:** Phase 0 — Prototype · **Last updated:** May 2026

---

## Table of Contents

- [The Problem](#the-problem)
- [What Landiq Does](#what-landiq-does)
- [Product Principles](#product-principles)
- [Who It's For](#who-its-for)
- [How It Works — User Journey](#how-it-works--user-journey)
- [Scoring Methodology](#scoring-methodology)
- [Data Sources](#data-sources)
- [Feature Overview](#feature-overview)
- [Phasing Roadmap](#phasing-roadmap)
- [Success Metrics](#success-metrics)
- [Compliance & Regulatory](#compliance--regulatory)
- [Running the API](#running-the-api)

---

## The Problem

Most people make the largest financial decision of their life — buying or committing to a home — with worse tools than a junior analyst gets on day one.

They bounce between:

- `realestate.com.au` for listings
- A mortgage calculator for budget
- A bank pre-approval letter
- Google Maps for location feel
- A flood map they found by accident
- A spreadsheet

**No single surface ties their budget, their life, and the actual geography together.**

### Four Specific Gaps

| # | Gap | Impact |
|---|-----|--------|
| 1 | **Affordability is disconnected from discovery** | Users browse listings they cannot afford, or filter on a guessed budget — because true serviceability lives in a separate process with a broker or bank |
| 2 | **Location quality is invisible** | Listing portals show *what is for sale*, not *where is good for this user*. Amenity, transport, schools, risk overlays and future-value signals are scattered across dozens of sources |
| 3 | **No live feedback loop** | Filters are blunt and binary. When a search returns nothing — or everything — the user gets no guidance on which constraint to relax or what it costs them to do so |
| 4 | **Developer-grade analysis is gated** | Comparable sales, yield, supply pipeline, rezoning potential, demographic momentum — this is locked behind paid data, consultants and expertise |

---

## What Landiq Does

Landiq collapses the fragmented home-search process into one guided surface.

The user describes what they want and what they can afford (manually or by connecting their bank), and the platform returns a **live, scored map of Greater Sydney — red to green — ranked against their criteria**.

They can interrogate any area, draw a radius, pull matching properties, and adjust the whole model in plain language through a **chat co-pilot**.

For purchasers, it layers in the analysis a property developer would actually run: demand and demographic trends, supply pipeline, council and government initiatives, growth signals and risk overlays.

The closest structural analogue is **Giraffe** — which puts developer-grade spatial intelligence and live feasibility on a real map for professionals. Landiq applies the same architecture to a single household making a single decision.

---

## Product Principles

| Principle | Description |
|-----------|-------------|
| **The map is the product** | Every insight resolves to a place on a real base map. Text and dashboards support the map, never replace it |
| **Show the working** | Every score, every affordability number, every "this area is green" must be explainable on demand. Trust is the product |
| **One brief, many lenses** | A single brief reskins the entire map — an investor and an owner-occupier with identical budgets see different heatmaps |
| **Conversational, not interrogative** | The co-pilot adjusts the model *with* the user, it does not quiz them. Filters and chat are two views of the same state |
| **Indicative, never advice** | The platform equips the user to decide. It does not decide for them, and it is explicit about that line |

---

## Who It's For

```mermaid
mindmap
  root((Landiq User))
    First-Home Buyer
      Affordability envelope
      Stamp duty and grant calc
      Suburb shortlisting
    Upgrader / Relocator
      School catchments
      Commute trade-offs
      Long-term hold value
    Renter
      Rent-to-income fit
      Lifestyle and commute
      Live rental listings
    Investor
      Gross and net yield
      Supply pipeline
      Capital growth signals
    Aspiring Developer
      Zoning and overlays
      Land-to-asset signals
      Comparable uplift
```

| Persona | Primary Purpose | Weights Most |
|---------|----------------|--------------|
| **First-home buyer** | Purchase to live in | Affordability, lifestyle fit, deposit and grant eligibility |
| **Upgrader / relocator** | Purchase to live in | School catchments, commute, dwelling features, long-term hold |
| **Renter** | Lease | Affordability vs income, commute, amenity, lease availability |
| **Investor** | Purchase to let | Yield, vacancy, tenant demand, capital growth, depreciation |
| **Aspiring developer** | Purchase to add value | Zoning, land size, overlays, comparable uplift |

Each persona drives a different **default scoring weight profile** (see [Scoring Methodology](#scoring-methodology)). The user can override any weight at any time via chat or sliders.

---

## How It Works — User Journey

```mermaid
flowchart TD
    A([User lands on Landiq]) --> B{Choose intake mode}
    B -->|Chat-led| C["AI assistant collects brief<br/>from free-form description"]
    B -->|Filter-led| D["Structured form:<br/>type - beds - budget - location"]
    C --> E[Brief object confirmed]
    D --> E

    E --> F{Financial profiling}
    F -->|Manual entry| G["Income - deposit - debts<br/>dependants - expenses"]
    F -->|Open banking CDR| H["Connect bank via accredited<br/>intermediary e.g. Basiq"]
    G --> I["Affordability envelope<br/>Max purchase price or rent band"]
    H --> I

    I --> J["Preference capture<br/>Anchors - dwelling - lifestyle - risk"]
    J --> K["Map reveal<br/>Sydney heatmap - red to green<br/>scored against the brief"]

    K --> L{User interrogates}
    L -->|Click area| M["Area panel<br/>Score breakdown and top drivers"]
    L -->|Draw radius| N["Ranked listings<br/>matching brief and budget"]

    M --> O{Happy with results?}
    N --> O
    O -->|No| P["Chat co-pilot<br/>Adjust filters - relax constraints<br/>Explain tradeoffs"]
    P --> K

    O -->|Yes - purchaser| Q["Area dossier<br/>Demographics - supply pipeline<br/>Comparables - risk overlays"]
    O -->|Yes - renter| R[Shortlist and save]
    Q --> R
    R --> S([Export brief / broker referral])
```

---

## Scoring Methodology

This is the analytical core and Landiq's main defensible IP — it is where developer thinking enters consumer hands.

### Geographic Units

| Layer | Unit |
|-------|------|
| **Display** | Suburb / SA2 for the readable heatmap |
| **Compute** | SA1 or H3 hex grid (resolution 8) to avoid suburb-boundary artefacts |
| **Listings** | Scored individually at point level when retrieved |

### The Five Component Scores

```mermaid
flowchart LR
    subgraph Components["Component Scores (each 0-100)"]
        A["Affordability (A)<br/>Hard gate + graded score<br/>Headroom rewarded, stretch penalised"]
        P["Preference (P)<br/>Dwelling and feature match<br/>Must-have weighted above nice-to-have"]
        L["Lifestyle (L)<br/>Commute - amenity - schools<br/>Transport - walkability - parks"]
        R["Risk (R)<br/>Flood - bushfire - heritage<br/>Planned high-density"]
        V["Value (V)<br/>Purchasers only<br/>Growth - yield - supply vs demand<br/>Infrastructure catalysts"]
    end

    subgraph Gates["Hard Gates"]
        GA["Affordability gate<br/>Entry price exceeds max budget → RED"]
        GR["Risk gate<br/>Zero-tolerance overlay → RED"]
    end

    A --> GA
    R --> GR
    GA -->|Pass| WS["Weighted Sum<br/>wA*A + wP*P + wL*L + wR*R + wV*V"]
    GR -->|Pass| WS
    GA -->|Fail| RED[Excluded - RED floor]
    GR -->|Fail| RED
    P --> WS
    L --> WS
    V --> WS
    WS --> NORM["Normalise 0-100"]
    NORM --> HM["Heatmap colour<br/>Red to Yellow to Green"]
```

### Default Weight Profiles by Persona

| Component | First-home buyer | Upgrader | Renter | Investor | Developer |
|-----------|:---:|:---:|:---:|:---:|:---:|
| **Affordability** | 0.35 | 0.25 | 0.40 | 0.20 | 0.20 |
| **Preference** | 0.20 | 0.25 | 0.20 | 0.10 | 0.15 |
| **Lifestyle** | 0.30 | 0.35 | 0.35 | 0.10 | 0.05 |
| **Risk** | 0.10 | 0.10 | 0.05 | 0.15 | 0.20 |
| **Value** | 0.05 | 0.05 | 0.00 | 0.45 | 0.40 |

These are starting defaults for tuning, not fixed truth — they are exposed to the user and overridable via sliders or chat.

### Transparency Requirement

Every displayed score must expand into its component contributions and the top three drivers:

> *"Green here because: under budget by 12%, 9-minute commute, strong school catchment."*

**No black-box scores.**

---

## Data Sources

All data is scoped to **Greater Sydney / NSW**. The architectural principle is: **stream, don't warehouse** — ingest NSW government GIS feeds live so layers stay current and the data burden stays low. Warehouse only what must be computed over (scores, derived metrics).

```mermaid
flowchart TD
    subgraph Live["Live Feeds (stream direct)"]
        L1["NSW Planning Portal<br/>LEP/DCP zoning - ePlanning spatial"]
        L2["NSW Flood Data Portal<br/>Council flood layers"]
        L3["NSW RFS<br/>Bush Fire Prone Land"]
        L4["Transport for NSW Open Data Hub<br/>GTFS - Metro - trains - buses - ferries"]
        L5["NSW State Heritage Register<br/>Council heritage overlays"]
        L6["NSW Dept of Education<br/>School catchment areas"]
    end

    subgraph Scheduled["Scheduled Pulls"]
        S1["ABS Census<br/>SA1/SA2 demographics<br/>Population - income - household"]
        S2["ABS Building Approvals<br/>Supply pipeline - Sydney SA4s"]
        S3["NSW Valuer General<br/>Bulk property sales data"]
        S4["NSW DPHI<br/>Precinct and rezoning programs<br/>Population projections"]
    end

    subgraph Listings["Listing Feeds"]
        LS1["Domain API<br/>Sale and rental listings"]
        LS2["REA / PropTrack<br/>Agent feeds"]
    end

    subgraph Banking["Open Banking"]
        B1["CDR via accredited intermediary<br/>e.g. Basiq or Frollo"]
    end

    subgraph Map["Base Map"]
        M1["Mapbox GL JS / MapLibre<br/>+ OpenStreetMap"]
        M2["NSW SIX Maps imagery<br/>Optional satellite layer"]
    end

    Live --> SC[Scoring Service]
    Scheduled --> SC
    Listings --> LS[Listings Service]
    Banking --> AF[Affordability Service]
    Map --> CL[Client Map]
    SC --> CL
    LS --> CL
    AF --> CL
```

| Domain | NSW Source | Notes |
|--------|-----------|-------|
| Listings | Domain API, PropTrack/REA, agent feeds | Core dependency — validate access and pricing first |
| Sales history | NSW Valuer General bulk data; CoreLogic for AVM | VG data is public and cheaper for MVP |
| Open banking | CDR via Basiq or Frollo | Avoids becoming an accredited data recipient directly |
| Census / demographics | ABS Census SA1/SA2; .id community profiles; NSW DPHI projections | Demand and demographic momentum scoring |
| Boundaries | ABS ASGS Greater Sydney GCCSA, SA1/SA2, LGA; H3 grid | Spatial backbone |
| Planning / zoning | NSW Planning Portal, LEP/DCP, SIX Maps | Live FeatureServer / WMS |
| Flood | NSW flood data portal, council layers | Council coverage varies across LGAs |
| Bushfire | NSW RFS Bush Fire Prone Land | Authoritative for Sydney's bushland-fringe suburbs |
| Heritage | NSW State Heritage Register; council LEP overlays | Constraint layer for developer persona |
| Schools | NSW Dept of Education catchment areas | Top driver for upgraders in Sydney |
| Transport | Transport for NSW Open Data Hub (GTFS) | Commute and transit-access scoring |
| Supply pipeline | ABS building approvals; NSW Planning Portal DA tracking | Oversupply/undersupply signal |
| Government initiatives | NSW DPHI precincts; Sydney Metro; council LSPSs | Growth catalysts for value layer |
| Base map | Mapbox GL JS / MapLibre + OpenStreetMap | MapLibre avoids Mapbox per-load cost at scale |

---

## Feature Overview

### Module Summary

```mermaid
flowchart LR
    M1["M1 - Intake<br/>Chat or filter brief<br/>Rent / Buy / Purpose"] --> M2
    M2["M2 - Financial Profiling<br/>Borrowing capacity<br/>Acquisition costs<br/>First-home concessions"] --> M3
    M3["M3 - Scoring Engine<br/>Suitability 0-100<br/>Weighted components<br/>Live recompute"] --> M4
    M4["M4 - Map and GIS<br/>Mapbox / MapLibre<br/>Heatmap and data layers<br/>Pan - zoom - satellite"] --> M5
    M5["M5 - Property Discovery<br/>Click or draw radius<br/>Ranked listings<br/>Fit score + why matched"] --> M6
    M6["M6 - Co-pilot<br/>NL refinement<br/>Tradeoff explanations<br/>Proactive dead-end diagnosis"] --> M7
    M7["M7 - Intelligence Layer<br/>Area dossier<br/>Demographics - supply<br/>Comparables - risks"] --> M8
    M8["M8 - Shortlist and Act<br/>Save - compare - alert<br/>Export - broker referral"]
```

### Key Functional Requirements

**Intake (M1)**
- Two equivalent modes: AI chat assistant and structured filter form — both write to the same brief object
- Captures: transaction type, location anchors with commute time and travel mode, dwelling attributes, must-have vs nice-to-have features, lifestyle priorities, risk tolerance
- Brief is editable at any time without restarting the session

**Financial Profiling (M2)**
- Manual entry: gross income, employment type, existing debts, dependants, savings/deposit, equity
- CDR (open banking): ingest income, recurring expenses and liabilities via accredited intermediary
- Computes: indicative borrowing capacity (APRA serviceability buffer applied), NSW transfer duty by buyer type, LMI where LVR exceeds 80%, First Home Buyer Assistance Scheme and FHOG eligibility
- Every figure presented with plain-language breakdown and "indicative only, not credit assistance" disclosure

**Suitability Scoring (M3)**
- Score 0–100 for every geographic unit across Greater Sydney
- Recomputes in under 2 seconds after any brief or weight change (pre-computed static layers + fast re-weight)
- Every score decomposable into component contributions — no black-box outputs

**Map & GIS (M4)**
- Real base map (Mapbox GL JS or MapLibre) with pan, zoom, satellite and street styles
- Suitability heatmap as the primary layer — red to green, adjustable opacity
- Toggleable layers: transport, schools and catchments, parks, flood, bushfire, zoning, recent sales, rental yield, growth, supply pipeline
- Geocoded search bar, hover tooltips, mobile-responsive touch interaction

**Property Discovery (M5)**
- Click an area or draw a radius/polygon
- Returns live listings ranked by fit score with one-line "why this matched" explanation
- Deep-links out to the source listing portal for enquiry

**Co-pilot (M6)**
- Reads full search state: brief, financials, current map view, result counts
- Interprets natural language → concrete actions (adjust filter, change weight, widen geography)
- Always states the tradeoff: *"Dropping min land to 400sqm adds 38 matches but lowers average lifestyle score"*
- Proactively diagnoses dead-end searches
- Never makes a buy/invest recommendation — frames options and tradeoffs only

**Intelligence Layer — purchasers only (M7)**
- Area dossier on demand: demographic trends, supply pipeline, council initiatives, comparable sales, investor metrics
- Risk overlays summarised in plain language
- Every insight carries source and recency — speculative signals labelled as such

---

## Phasing Roadmap

Phasing is by **capability depth within Sydney**, not geographic rollout. The whole product lives and dies in one market.

```mermaid
gantt
    title Landiq — Phasing Roadmap (Greater Sydney)
    dateFormat  YYYY-MM
    section Phase 0 - Hackathon
        Slice of Sydney - Inner West and Lower North Shore :done, p0a, 2026-05, 1M
        Manual financial entry only                        :done, p0b, 2026-05, 1M
        Heatmap with 3-4 real layers                       :done, p0c, 2026-05, 1M
        Click-and-radius to ranked listings                :done, p0d, 2026-05, 1M
        Working co-pilot - adjust filters and explain      :done, p0e, 2026-05, 1M

    section Phase 1 - MVP
        Full Greater Sydney coverage                       :p1a, 2026-06, 3M
        CDR via accredited intermediary                    :p1b, 2026-06, 3M
        Full affordability engine with NSW transfer duty   :p1c, 2026-06, 3M
        Persona weight profiles                            :p1d, 2026-07, 2M
        Full NSW GIS layer set                             :p1e, 2026-07, 2M
        Shortlist and compare                              :p1f, 2026-07, 2M
        Compliance review complete                         :crit, p1g, 2026-08, 1M

    section Phase 2 - Intelligence
        Purchaser intelligence layer                       :p2a, 2026-09, 3M
        Census trends - supply pipeline - comparables      :p2b, 2026-09, 3M
        Alerts and scenario comparison                     :p2c, 2026-10, 2M
        Deepen LGA coverage patchy council data            :p2d, 2026-10, 2M

    section Phase 3 - Monetisation
        Broker and buyers-agent referral                   :p3a, 2026-12, 3M
        Export and share brief                             :p3b, 2026-12, 2M
        Monetisation model live                            :p3c, 2027-01, 2M
```

### Phase 0 — Hackathon / Prototype (Current)

The demo that wins: **messy brief in, scored map of Sydney out, talk to it to refine.**

- A slice of Sydney (inner west and lower north shore — strong listing density and data coverage)
- Manual financial entry only
- Suitability heatmap over Mapbox/MapLibre with 3–4 real layers: affordability, transit access, flood, recent sales
- Click-and-radius to a ranked listing list from one feed (or seeded dataset)
- Working co-pilot that adjusts filters and explains the tradeoff

### Phase 1 — MVP

- Full Greater Sydney coverage
- CDR via intermediary
- Full affordability engine with NSW transfer duty and first-home concessions
- Persona weight profiles
- Full layer set from NSW feeds
- Shortlist and compare
- Compliance review complete

### Phase 2 — Purchaser Intelligence

- Census trends, supply pipeline, comparable sales, NSW government and council initiatives
- Alerts on new matching listings
- Scenario comparison (diff two heatmaps)
- Deeper LGA coverage including those with patchy council data

### Phase 3 — Monetisation (Sydney only)

- Broker and buyer's-agent referral
- Export/share brief as PDF or shareable link
- Monetisation model live
- *Geographic expansion beyond Sydney is explicitly out of scope — a separate future decision*

---

## Success Metrics

| Metric | What it measures |
|--------|-----------------|
| **Activation rate** | % of users who complete a brief and reach the map |
| **Affordability connect rate** | % who connect CDR vs manual (proxy for trust) |
| **Refinement engagement** | Co-pilot interactions per session; % of sessions that adjust weights |
| **Discovery yield** | % of sessions that reach a viable, non-empty result set |
| **Shortlist conversion** | % of sessions that save at least one area or property |
| **Return rate** | 7- and 30-day return (home search is a multi-week journey) |
| **Trust signal** | % of users who open the "show the working" panel — *transparency is the moat* |

---

## Compliance & Regulatory

> This is not legal advice. A licensed adviser must sign off before launch.

| Area | Risk | Mitigation |
|------|------|-----------|
| **Credit assistance (NCCP Act)** | Telling a user what they "can borrow" risks being treated as credit assistance requiring an Australian Credit Licence | Frame all figures as indicative and educational. Avoid recommending specific credit products. Partner with a licensed broker for anything approaching advice. Get reviewed before MVP |
| **Consumer Data Right** | Reading bank data requires CDR accreditation or use of an accredited intermediary | Use Basiq or Frollo as the CDR intermediary — avoids becoming an accredited data recipient directly |
| **Financial product advice (Corporations Act)** | Investment-property "advice" or SMSF angles can pull the product into AFSL territory | Keep to information and tooling, not personal recommendations |
| **Privacy Act / APPs** | Financial and personal data triggers full Australian Privacy Principles obligations | Clear consent, purpose limitation, minimal retention, secure handling, real deletion path. CDR data has stricter retention rules on top |
| **Data licensing** | Listing and CoreLogic-type data carry redistribution and display restrictions | Confirm what can be shown, scored on and cached before designing around it |
| **NSW transfer duty / grants** | Thresholds and rates change frequently | Encode as versioned config tracking current Revenue NSW rules — never hard-code |

**Product stance: indicative, never advice.** The platform equips the user and is explicit about that line at every figure and every score.

---

## Running the API

```bash
# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env

# Start the server
python main.py
# → http://localhost:8000
# → http://localhost:8000/docs   (Swagger UI)
```

See [API endpoint reference](./main.py) for full search parameters.

---

*Landiq — Phase 0 prototype · Greater Sydney · May 2026*
