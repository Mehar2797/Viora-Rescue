<p align="center">
  <img src="assets/viora-logo.png" alt="Viora logo" width="140" />
</p>

# Viora

**Viora** is a disaster intelligence and rescue prioritization prototype that turns fragmented disaster reports into prioritized information for faster, better-informed rescue response.

## Live demo

- **Rescue dashboard**: https://mehar2797.github.io/Viora-Rescue/
- **Citizen portal**: https://mehar2797.github.io/Viora-Rescue/citizen/

## Included views

- **Rescue dashboard** (`index.html` or `rescue/`) — Incident queue with search, filtering, sorting, status tabs, priority scoring (`High` / `Medium` / `Low`), priority left-border stripes, wait-time age pills, live local clock, **Day / Night Ops** dark theme toggle (persisted across sessions and applied to the India map), pulsing urgent beacon pins, grouped duplicate reports, team assignment, alerts/activity views, and a three-mode map switcher (**Local** simulated city map with routes and road closures, **India** state-boundary vector map with demo city pins & GPS support, and **World** map toggle with GPS pin projection).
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
- India state boundaries embedded offline from [udit-001/india-maps-data](https://github.com/udit-001/india-maps-data); world map texture uses Solar System Scope imagery (CC BY 4.0), both credited inside the app UI.
