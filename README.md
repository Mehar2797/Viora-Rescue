# Viora

**Viora** is a disaster intelligence and rescue prioritization prototype that turns fragmented disaster reports into prioritized information for faster, better-informed rescue response.

## Included views

- **Rescue dashboard** (`index.html` or `rescue/`) — Incident queue with search, filtering, sorting, status tabs, priority scoring (`High` / `Medium` / `Low`), grouped duplicate reports, team assignment, alerts/activity views, simulated local incident map (with routes, road closures, and layers), and a world map toggle with GPS pin projection.
- **Citizen portal** (`citizen/` or `index.html#citizen`) — Multilingual interface (English, हिन्दी, ಕನ್ನಡ), hold-to-trigger SOS beacon, incident reporting form (category, headcount, area, GPS, urgent flag, photo & voice inputs), and offline/sync status tracking stored locally in the browser.

## Project structure

```text
.
├── index.html          # Standalone interactive prototype (Rescue dashboard + Citizen portal)
├── citizen/
│   └── index.html      # Redirect to Citizen portal (../index.html#citizen)
├── rescue/
│   └── index.html      # Redirect to Rescue dashboard (../index.html#rescue)
└── docs/
    ├── Viora.pdf       # 2-page concept and system architecture brief
    └── Viora.pptx      # Presentation deck
```

## Notes

- All data in the prototype is simulated demo data; no backend server or build step is required.
- Open `index.html` directly in a browser or serve the repository root (for example via GitHub Pages on `main` / root).
- The world map texture uses Solar System Scope imagery (CC BY 4.0), credited inside the app UI.
