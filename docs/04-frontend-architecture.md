# 04 — Frontend Architecture

TypeScript + Next.js App Router. Design imported from Stitch. Map driven by MapLibre GL JS. State by Zustand. Server data by TanStack Query over typed fetch.

## Stack

| Concern | Choice |
|---|---|
| Framework | **Next.js 14+ App Router** |
| Language | **TypeScript (strict)** |
| Styling | **Tailwind CSS** (Stitch outputs Tailwind classes) |
| Component design | **Stitch** (Google Stitch) → React + Tailwind export, imported into `components/` |
| Map | **MapLibre GL JS** + **PMTiles protocol** |
| Server state | **TanStack Query v5** |
| Client state | **Zustand** for brief, **`useState`** for ephemeral UI |
| Forms | **React Hook Form** + **Zod** |
| API client | Typed via **`openapi-typescript`** (codegen from FastAPI OpenAPI) |
| Auth | None at MVP (single demo user); slot for **Clerk** post-MVP |
| Charts | **Recharts** (dossier metrics) |
| Bundler | Next.js built-in (Turbopack in dev) |
| Package manager | **pnpm** |
| Lint / format | **ESLint** + **Prettier** + **`@typescript-eslint`** |
| Test | **Vitest** unit, **Playwright** e2e |

## Directory Layout

```
frontend/
├── package.json
├── tsconfig.json
├── next.config.mjs
├── tailwind.config.ts
├── app/
│   ├── layout.tsx            # shell, providers
│   ├── page.tsx              # landing → redirects into /brief or /map
│   ├── brief/
│   │   ├── page.tsx          # intake (M1)
│   │   └── financials/page.tsx  # affordability (M2)
│   ├── map/
│   │   └── page.tsx          # map + results + dossier + co-pilot
│   ├── shortlist/page.tsx    # M8
│   ├── compare/[id]/page.tsx # M8
│   └── api/                  # Next.js route handlers if any
├── components/
│   ├── brief/                # intake form (M1)
│   ├── financials/           # M2
│   ├── map/                  # MapLibre wrapper, heatmap, layers
│   ├── results/              # listing cards, area summary (M5)
│   ├── dossier/              # area deep-dive (M7)
│   ├── copilot/              # chat surface (M6)
│   ├── shortlist/            # M8
│   ├── ui/                   # primitives (Button, Sheet, Drawer) from Stitch
│   └── stitch/               # raw Stitch exports before they're integrated
├── lib/
│   ├── api.ts                # typed fetch client wrapping `api-types.ts`
│   ├── api-types.ts          # generated, committed
│   ├── openapi.json          # snapshot of backend spec
│   ├── store/
│   │   ├── brief.ts          # Zustand
│   │   └── ui.ts             # transient UI state
│   ├── score.ts              # score colour scale, formatting
│   ├── geo.ts                # GeoJSON helpers, bbox math
│   └── format.ts             # currency, distance, dates (en-AU)
├── public/
│   └── tiles/                # static PMTiles if served from FE (dev only)
└── tests/
    ├── e2e/
    └── unit/
```

## Stitch Workflow

Stitch produces React + Tailwind code. Workflow per design frame:

1. Designer exports frame from Stitch as TSX + Tailwind classes.
2. File lands in `components/stitch/<frame-name>.tsx` (auto-committed; treat as generated source).
3. Engineer wraps it into a "feature component" under `components/<module>/`:
   - Map props from feature data → Stitch component's expected props.
   - Replace any placeholder data with real hooks from `lib/api.ts`.
   - Wire interactivity (onChange, onClick) to Zustand + mutations.
4. Stitch frame name lives in a docstring comment so re-imports preserve provenance:

```tsx
/** @stitch BriefIntakeForm — frame v4 (2026-05-29) */
import StitchBriefIntakeForm from "@/components/stitch/BriefIntakeForm";
import { useBrief } from "@/lib/store/brief";

export function BriefIntakeForm() {
  const { brief, setBrief } = useBrief();
  return <StitchBriefIntakeForm value={brief} onChange={setBrief} />;
}
```

Conventions:
- Never edit `components/stitch/*` by hand — re-imports clobber edits.
- All business logic lives in the wrapping feature component.
- Tailwind config (colours, font, spacing) tracks Stitch design tokens.

## Routing (App Router)

| Route | Purpose | Auth |
|---|---|---|
| `/` | Landing; if brief exists in cookie, redirect to `/map` | public |
| `/brief` | M1 intake (chat + filter dual surface) | demo user |
| `/brief/financials` | M2 manual financials | demo user |
| `/map` | Main map experience (M3/M4/M5/M6) — single page combining layers | demo user |
| `/shortlist` | M8 saved areas + listings | demo user |
| `/compare/[id]` | M8 side-by-side | demo user |

`/map` is the primary surface. Right-panel results + co-pilot are slots inside this route, not separate pages, so map state survives panel toggling.

## API Client

Generated types live in `lib/api-types.ts`. Thin wrapper in `lib/api.ts` provides typed fetch:

```ts
// lib/api.ts
import type { paths } from "./api-types";

type GetResponse<P extends keyof paths, M extends keyof paths[P]> =
  paths[P][M] extends { responses: { 200: { content: { "application/json": infer R } } } } ? R : never;

export const api = {
  briefs: {
    get: (id: number) =>
      fetch(`/api/briefs/${id}`).then(r => r.json() as Promise<GetResponse<"/briefs/{id}", "get">>),
    patch: (id: number, rev: number, body: BriefPatch) =>
      fetch(`/api/briefs/${id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json", "If-Match": String(rev) },
        body: JSON.stringify(body),
      }).then(handleResponse),
  },
  // …
};
```

Hooks layer on TanStack Query:

```ts
// lib/hooks/useBriefScore.ts
export function useBriefScore(briefId: number) {
  return useQuery({
    queryKey: ["score", briefId],
    queryFn: () => api.score.get(briefId),
    staleTime: 60_000,
  });
}
```

## TanStack Query Keys

Canonical key tree:

```
["brief", briefId]
["brief", briefId, "score"]
["brief", briefId, "score", "explain", cellId]
["brief", briefId, "areas", areaCode, "dossier"]
["areas", "query", brief.revision, geometryHash]
["listings", listingId]
["copilot", briefId, "messages"]
["shortlist"]
["comparisons", id]
["alerts", id, "matches"]
["layers"]
```

Invalidation rules:
- `PATCH /briefs/{id}` succeeds → invalidate `["brief", id]` + `["brief", id, "score"]`.
- Score recomputes (brief.revision bumps) → invalidate downstream query keys including geometry-hashed queries.
- Co-pilot mutation confirmed → invalidate same as brief patch.

## Zustand Brief Store

```ts
// lib/store/brief.ts
type BriefState = {
  brief: Brief | null;
  setBrief: (b: Brief) => void;
  patch: (patch: Partial<Brief>) => Promise<void>;   // optimistic update + server PATCH
  bumpRevision: () => void;
};

export const useBrief = create<BriefState>((set, get) => ({
  brief: null,
  setBrief: (b) => set({ brief: b }),
  patch: async (patch) => {
    const current = get().brief!;
    const optimistic = { ...current, ...patch, revision: current.revision + 1 };
    set({ brief: optimistic });
    try {
      const saved = await api.briefs.patch(current.id, current.revision, patch);
      set({ brief: saved });
      queryClient.invalidateQueries({ queryKey: ["brief", current.id, "score"] });
    } catch (err) {
      set({ brief: current });  // rollback
      throw err;
    }
  },
  bumpRevision: () => set(s => ({ brief: { ...s.brief!, revision: s.brief!.revision + 1 } })),
}));
```

UI store (`lib/store/ui.ts`) keeps:
- map viewport (lng, lat, zoom)
- selected cell / area
- which right-panel tab is open
- whether the co-pilot drawer is open
- mobile bottom-sheet snap state

## MapLibre Wrapper

```tsx
// components/map/MapShell.tsx
import maplibregl from "maplibre-gl";
import { Protocol } from "pmtiles";

useEffect(() => {
  maplibregl.addProtocol("pmtiles", new Protocol().tile);
  const map = new maplibregl.Map({
    container: ref.current!,
    style: "/styles/landiq.json",      // local style.json
    center: [151.2093, -33.8688],
    zoom: 11,
  });
  mapRef.current = map;
  return () => map.remove();
}, []);
```

Layer wrappers:

```tsx
// components/map/HeatmapLayer.tsx
function HeatmapLayer({ briefId, revision }: Props) {
  useEffect(() => {
    const id = `score-${briefId}-${revision}`;
    map.addSource(id, {
      type: "vector",
      tiles: [`/api/tiles/score/${briefId}/${revision}/{z}/{x}/{y}.pbf`],
      minzoom: 9, maxzoom: 14,
    });
    map.addLayer({
      id: `${id}-fill`, type: "fill", source: id, "source-layer": "score",
      paint: SCORE_PAINT,
    });
    return () => { map.removeLayer(`${id}-fill`); map.removeSource(id); };
  }, [briefId, revision]);
  return null;
}
```

Toggleable layers (zoning, hazard, transit) mounted by `<LayerToggle>` in `components/map/LayerPanel.tsx`.

Interactivity:
- Hover → tooltip with cell score + top driver.
- Click → set `selectedCell` in `useUI`, opens dossier panel.
- Draw radius → use **MapLibre GL Draw** (free) → posts geometry to `/areas/query`.

## Mobile / Responsive Pattern

- Desktop: 3-pane layout (left nav, map fills viewport, right panel slides over map).
- Tablet: map + collapsible right panel.
- Mobile: full-screen map with bottom sheet (3 snap points: 10%, 50%, 90%). Use **`react-modal-sheet`** or similar.
- Co-pilot is a floating drawer on desktop, full-screen takeover on mobile.

Touch handlers wired via MapLibre's built-in gestures.

## Co-pilot UI (M6 detail in `features/M6-copilot-refinement.md`)

- Chat surface streams SSE from `/api/copilot/messages`.
- Tool-call previews render inline as cards with "Apply" / "Undo" buttons.
- Confirmation triggers `useBrief.patch` (optimistic) → map re-renders.
- Always shows the *tradeoff*: "+38 matches, lifestyle score –2.1".

## Performance

- Code-split heavy components (`<Map>`, `<Dossier>`, `<Copilot>`) via dynamic import.
- Listing cards virtualised via `@tanstack/react-virtual`.
- Map style preloaded; tile sources warm on hover of the suburb list.
- `next/font` for self-hosted fonts to avoid external CSS fetch.
- Lighthouse targets: LCP <2.5s, INP <200ms on a mid-range Android.

## Accessibility

- Map has a list-based fallback at `/areas?brief=…` showing the same top-N ranked areas in a sortable table (NFR-08).
- All interactive controls keyboard reachable.
- Colour palette tested for deuteranopia / protanopia; red→green heatmap includes a stripe pattern alternative in colour-blind mode.
- WCAG 2.1 AA for non-map content.

## Build / Dev

```bash
cd frontend
pnpm install
pnpm run dev          # next dev with Turbopack
pnpm run typecheck    # tsc --noEmit
pnpm run lint
pnpm run test         # vitest
pnpm run test:e2e     # playwright
pnpm run gen:api      # regen api-types.ts from backend openapi.json
```

`pnpm run gen:api` is wired into a git pre-commit hook plus a Next.js custom server watcher in dev so types stay current.

## Verification

```bash
# Strict TS passes
pnpm run typecheck

# Generated API types in sync with backend
diff lib/openapi.json <(curl -s http://localhost:8000/api/openapi.json) || (echo "drift" && exit 1)

# E2E happy path
pnpm run test:e2e -- tests/e2e/happy-path.spec.ts
# script: open / → fill brief → see map → click suburb → see listings → chat to co-pilot → drop budget → see re-render

# Lighthouse on /map
pnpm dlx lighthouse http://localhost:3000/map --only-categories=performance,accessibility
```

## Open Items

- Style.json: build atop OSM bright; add LandIQ accents (subdued base so heatmap pops).
- Map UI for risk/hazard tolerance — slider vs binary toggle vs "draw your veto" UX. Resolve in M1.
- SSR vs client-only map: map renders client-only (`"use client"`); shell SSRed for fast first paint.
- Whether to ship the Next.js app as a static export (`output: 'export'`) at MVP since auth is deferred — saves hosting. Decide once hosting platform picked.
