# Performance Hub

> **Status: Live (public demo).** The public demo is at [https://chai-performance-hub.pages.dev](https://chai-performance-hub.pages.dev) and uses synthetic sample data only.

## Overview

Performance Hub is an AI-powered analytics and web app dashboard. It offers role-based views, compares goals against actuals, and provides AI coaching summaries. The public demo runs on synthetic sample data, with no real employees or clients.

- **Category:** AI & Automation
- **Portfolio status:** Live
- **Live demo:** [https://chai-performance-hub.pages.dev](https://chai-performance-hub.pages.dev)

## Features

- Role views for different levels of a team, from team member to team lead, manager, and executive
- Goals against actuals across performance metrics
- Filters for exploring the sample data
- AI coaching and summary generation (Cloudflare Workers AI in the public demo, with sample text as a fallback)
- Charts for trends over time

## Architecture

```mermaid
flowchart LR
  U[Browser] --> P[Cloudflare Pages static demo]
  P --> D[Synthetic sample CSV and JSON data]
  P --> F[Pages Function /api/ai]
  F --> W[Cloudflare Workers AI]
  F -. fallback .-> S[Sample AI output]
```

## Tech stack

- Google Apps Script (original dashboard)
- AWS Bedrock (AI in the original build)
- Chart.js (charts)
- Cloudflare Pages and Workers AI (public demo hosting and AI)

## Setup and run

The public demo is a static site with one Pages Function.

1. Serve the demo folder with any static file server, or run `npx wrangler pages dev .` inside it to include the `/api/ai` function.
2. For live AI on Cloudflare Pages, deploy with Wrangler so the `functions/` folder is included, and bind Workers AI as `AI`.

The demo source is not included in this repository yet.

## Usage

1. Open the live demo.
2. Pick a role view.
3. Use the filters to narrow the sample data.
4. Compare goals against actuals in the tables and charts.
5. Generate an AI summary or coaching note for the current view.

## Project structure

```
performance-hub/
└── README.md    project overview and documentation
```

## Roadmap

- Add the public demo source (synthetic data only) to this repository
- Add screenshots of each role view
- Document the AI coaching prompts

## Data note

The public demo uses synthetic sample data only. No real employee, customer, or client data is included.

## License

No license file is included yet. Until one is added, all rights are reserved by the author. Ask before reusing the code or content.

## Author

Charlene Cordero — [charlenecordero.com](https://charlenecordero.com) · [Portfolio](https://charlenecordero.com/portfolio) · GitHub [@chainnes](https://github.com/chainnes)
