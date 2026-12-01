# AdIntel: LinkedIn Ad Intelligence Dashboard (Gemini AI)

**A React + TypeScript competitor ad analysis dashboard that uses Google Gemini to score LinkedIn ad copy and creatives for tone, messaging themes, CTA and visual strategy, built for construction tech (ConTech) SaaS brands.**

LinkedIn ads hold a lot of competitive intelligence, but they are scattered, hard to track over time, and creative analysis is usually manual and subjective. AdIntel turns ad copy and ad images into structured, comparable data: tone, target audience, value proposition, image description, and scores for professionalism, creativity and clarity. It then rolls that up into a brand-level dashboard for growth, marketing and strategy teams.

## Contents

- [What it does](#what-it-does)
- [Important: what is and isn't in this repo](#important-what-is-and-isnt-in-this-repo)
- [Quick start](#quick-start)
- [How to use it](#how-to-use-it)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [Roadmap](#roadmap)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)
- [License](#license)

## What it does

- **Analyze any ad**: paste LinkedIn ad copy, optionally attach the ad image, and Gemini returns a structured analysis: company, headline, ad type, CTA, image summary, visible text, visual elements, intent, accessibility notes, theme, tone, target audience and value proposition.
- **Creative scores**: each ad gets professionalism, creativity and clarity scores.
- **Brand intelligence**: for a target brand, Gemini produces an overall tone, common themes, a visual language score and a comparison table against construction tech competitors (strengths, weaknesses and a market estimate).
- **Analytics view**: KPI tiles (branding rank, ad intensity, market voice, top theme), a competitor comparison table, a "strategy signature" radar chart and a tone breakdown, built with Recharts.
- **Gallery view**: one card per analyzed ad, with a delete button on each.
- **Competitor presets**: one-click buttons for Shape Construction and five construction tech competitors (Aphex, Autodesk, Buildpass, Buildertrend, Bluebeam). A longer competitor list lives in `App.tsx`.
- **Data cleaning**: ads typed as Message Ads or Company Discovery, and ads with no company name or text, are dropped.
- **Export**: download the brand intelligence plus all analyzed ads as `AdIntel_<brand>.json`.

## Important: what is and isn't in this repo

Please read this before relying on the output:

- **There is no LinkedIn scraper here.** An earlier version of this README described a Python / Jupyter notebook pipeline that crawls the LinkedIn Ad Library, saves images and HTML snapshots, and writes Excel dashboards. That notebook is not in this repository. This repo contains only the React web app.
- **"Crawl 20+ Ads" uses sample ad copy.** When you enter a brand and click the button, the app fills 20 built-in, construction-tech-style ad templates with that brand's name and sends each one to Gemini for analysis. These are not real ads pulled from LinkedIn. To analyze a real ad, paste its copy (and image) into the **Custom Ad Input** card.
- **Brand intelligence is model-generated.** Competitor strengths, weaknesses and "market share estimates" come from a Gemini prompt, not from measured data. Treat them as a starting point for research, not as facts.
- **The prompts are tuned for construction tech.** The analysis and comparison prompts name Construction Tech SaaS and compare against Procore, Autodesk and Planradar. Edit `services/geminiService.ts` to target another industry.

## Quick start

**Requirements:** Node.js and a Google Gemini API key ([Google AI Studio](https://aistudio.google.com/)).

```bash
git clone https://github.com/chndr-prksh/Ad-Intel-LinkedIn-.git
cd Ad-Intel-LinkedIn-
npm install
```

Create a `.env.local` file in the project root (it is git-ignored):

```bash
GEMINI_API_KEY=your_api_key_here
```

Start the dev server:

```bash
npm run dev
```

Then open http://localhost:3000.

Other scripts: `npm run build` (production build into `dist/`) and `npm run preview` (serve the build).

> **Note:** Vite injects `GEMINI_API_KEY` into the browser bundle at build time, so anyone who can load the built site can read the key. Use it locally, or put a server-side proxy in front before deploying publicly.
>
> The amber **API Key Required** banner and **Select Key** button only work inside Google AI Studio (they use `window.aistudio`). When running locally the banner stays visible, but analysis still works with the key from `.env.local`.

## How to use it

1. **Pick a brand**: type a brand name and click **Crawl 20+ Ads**, or click a competitor preset. The app fetches brand intelligence, analyzes 20 sample ads in batches of 5, and switches to the **Analytics** view.
2. **Analyze real ads**: in the **Gallery** view, paste ad copy into **Custom Ad Input**, optionally click **Attach Image**, then **Process Ad**. The result is added as a new card.
3. **Review**: switch between **Gallery** (per-ad cards) and **Analytics** (brand-level charts and the competitor table).
4. **Export**: click **Export** in the header to download everything as JSON.

## How it works

```
brand name / ad copy (+ optional image)
        │
        ▼
services/geminiService.ts
  ├─ fetchBrandIntelligence()  → gemini-3-flash-preview, JSON schema → BrandIntelligence
  └─ analyzeAdDetailed()       → gemini-3-flash-preview (text only)
                                 gemini-2.5-flash-image (when an image is attached)
                                 JSON schema → AdAnalysis
        │
        ▼
App.tsx  → cleaning rules → state → AdCard (gallery) / Dashboard (Recharts)
```

Both Gemini calls use `responseMimeType: "application/json"` with a response schema, so the output maps directly onto the `AdAnalysis` and `BrandIntelligence` types in `types.ts`. All state lives in the browser; nothing is saved between sessions unless you export it.

## Project structure

```
├── index.html               # Page shell, Tailwind CDN, import map
├── index.tsx                # React entry point
├── App.tsx                  # Brand search, presets, gallery, custom ad input, export
├── components/
│   ├── AdCard.tsx           # Per-ad card (theme, elements, intent, scores)
│   └── Dashboard.tsx        # KPI tiles, competitor table, radar and tone charts
├── services/
│   └── geminiService.ts     # Gemini prompts and JSON schemas
├── types.ts                 # AdAnalysis and BrandIntelligence types
├── metadata.json            # Google AI Studio app metadata
└── vite.config.ts           # Dev server on port 3000, GEMINI_API_KEY injection
```

## Tech stack

- React 19 + TypeScript, built with Vite
- Google Gemini via the `@google/genai` SDK
- Recharts for charts, lucide-react for icons
- Tailwind CSS (loaded from CDN in `index.html`)

## Roadmap

Ideas carried over from the original project plan:

- Real LinkedIn Ad Library ingestion (bring back the Python crawler, or import its CSV/JSON output)
- Scheduled crawls and trend analysis over time
- NLP-based copy clustering
- Hook / CTA classification
- Multi-platform support (Meta, Google Ads)

## Disclaimer

This project is for research and educational purposes only. Ensure compliance with LinkedIn's terms of service and applicable laws before collecting or analyzing ad data. AI-generated scores and competitor estimates can be wrong; verify before making decisions with them.

## Contributing

Ideas, issues and pull requests are welcome.

## License

The project is intended to be MIT licensed. A `LICENSE` file has not been added to the repository yet.

If you find this project useful, consider giving it a star on GitHub.
