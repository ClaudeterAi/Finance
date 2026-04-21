# CORPUS

> A council of ten minds. One portfolio.

A multi-agent geopolitical investment analysis tool. Click any country on a world map, and ten distinct analyst personas — Buffett, Dalio, Bogle, Taleb, Goldman Macro, BlackRock SAA, Geopolitical, FX, Sector Rotation, Behavioral — each examine it through their own lens. A synthesizer reconciles their disagreements into an actionable portfolio verdict.

**Built on the Mega-Brain Framework v1.0 methodology.**

---

## What it does

1. **Interactive world map** — country-level, click to select
2. **Time-scoped news fetch** — Today / 3 days / 7 days / 30 days (via Claude API + web search)
3. **Council of 10 analysts** — each a separate Claude API call with a distinct system prompt and analytical lens
4. **Synthesis layer** — reconciles all 10 perspectives into:
   - Portfolio verdict (one-line)
   - Asset-class allocation posture (equity / debt / gold / cash)
   - Opportunities with entry *conditions*
   - Risks with exit *triggers*
   - Sector tilts
   - "How to implement" steps
   - Monitoring signals

## What it deliberately does NOT do

- No specific buy/sell prices
- No exact dates or timelines
- No promises about returns

This is a **decision-support tool**, not a financial advisor. It gives you conditions and triggers; you and your SEBI-registered advisor make the decisions.

---

## Running it

### Quick start (local dev)

```bash
# Clone
git clone https://github.com/lakshay121323/Corpus.git
cd Corpus

# Install
npm install

# Run dev server
npm run dev
```

Then open http://localhost:5173 in your browser.

### Build for production

```bash
npm run build
npm run preview  # to test the build
```

The `dist/` folder will contain the static site, deployable to GitHub Pages, Vercel, Netlify, or anywhere static.

---

## Connecting to Claude (important)

Corpus uses the Anthropic API for every analyst and the synthesis. The app looks for an API key in this order:

1. **Inside Claude.ai artifact sandbox** — auth injected automatically, nothing to configure
2. **Outside Claude.ai (self-hosted)** — click **"Set API Key"** in the top-right and paste your Anthropic API key. It's stored only in your browser's `localStorage` — never uploaded anywhere.

Get a key at https://console.anthropic.com.

**Cost estimate per country analysis:**
- 1 news fetch (with web search) ≈ $0.015
- 10 agent calls ≈ $0.08
- 1 synthesis ≈ $0.03
- **Total ≈ $0.12 per country analysis**

(Using Claude Sonnet 4 at current pricing. Verify on Anthropic's pricing page before assuming.)

### Security note on BYOK

Storing an API key in browser `localStorage` means:
- It persists across page reloads ✓
- It never leaves your machine ✓
- BUT any script running on the same origin can read it

For production use beyond personal: use a backend proxy (Cloudflare Worker, Vercel serverless function) that holds the key server-side. The frontend calls the proxy; the proxy calls Anthropic. A reference implementation for this is planned — PRs welcome.

---

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│ User clicks country on map                                    │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ STAGE 1 — News Fetch                                          │
│ Claude API call with web_search tool                          │
│ Returns 8-12 structured news items for selected timeframe     │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ STAGE 2 — Council (parallel, 10 calls)                        │
│ Each agent gets same news context + unique system prompt      │
│ Each returns: view, risks, opportunities, posture, sectors    │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
┌───────────────────────────────────────────────────────────────┐
│ STAGE 3 — Synthesis                                           │
│ 11th Claude API call ingests all 10 outputs                   │
│ Returns structured portfolio verdict JSON                     │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
                    Render UI
                    · Verdict at top
                    · Collapsible news context
                    · Collapsible individual analyses
```

### Tech stack

- **React 18** — UI
- **Vite** — dev server and build
- **d3 (d3-geo)** — map projection and path generation
- **Anthropic API** — Claude Sonnet 4 as the underlying model for all 11 calls
- **No framework CSS** — inline styles for zero CSS bundle and no class collisions

### Map data

Embedded GeoJSON (180 countries), derived from `johan/world.geo.json` under public domain. Polygon geometry simplified with Shapely (Douglas-Peucker, tolerance 0.25°) and coordinate precision reduced to 1 decimal, for a total of ~89KB. Embedded directly in the bundle to avoid any network dependency.

---

## The ten analysts

| Symbol | Name | Lens |
|:---:|---|---|
| § | Warren Buffett | Quality Value |
| ◊ | Ray Dalio | Macro Regime |
| ∞ | Jack Bogle | Index / Cost |
| ⨂ | Nassim Taleb | Tail Risk |
| Ꞙ | Goldman Macro | Tactical |
| ▲ | BlackRock SAA | Strategic Allocation |
| ✦ | Geopolitical Risk | Political / Sovereign |
| ≋ | FX / Capital Flows | Currency |
| ◐ | Sector Rotation | Cycle Positioning |
| ◉ | Sentiment / Crowd | Behavioral |

---

## Design

- **Typography**: Instrument Serif (display), DM Sans (UI), Space Mono (data) — loaded from Google Fonts
- **Palette**: Black canvas (#05050a), amber-gold accent for council (#d4a574), violet accent for synthesis (#8b5cf6)
- **Terminal grid** subtle background pattern behind the map
- Sharp corners throughout — no rounded toy UI

---

## Roadmap

- [ ] Personal portfolio layer — overlay your actual SIPs / holdings onto country verdicts
- [ ] Save analysis history per country (local storage)
- [ ] Compare mode — run council on 2+ countries simultaneously
- [ ] Backend proxy reference implementation (Cloudflare Worker) so API keys stay server-side
- [ ] Expand beyond countries — sectors, themes, individual asset classes
- [ ] Export verdict to PDF / Markdown

---

## Contributing

PRs welcome. Keep the core honest — no specific buy/sell prices, no exact timing, conditions and triggers only.

---

## License

MIT — see LICENSE file.

---

## Disclaimer

**This is analytical tooling, not financial advice.** The council's output is a structured opinion synthesizer, not a registered investment recommendation. Verify all information independently. Consult a SEBI-registered advisor before acting on any of this.
