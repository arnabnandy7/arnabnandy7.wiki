# Tutorial: arnabnandy7

`arnabnandy7` is the source repository for a self-updating GitHub profile and a small portfolio site. GitHub Actions periodically downloads external data, stores reusable JSON snapshots, rebuilds `README.md` from `README.md.template`, refreshes the contribution quest log, and regenerates the Breakout contribution artwork.

The generated README combines stable profile content with current weather, AQI, astronomy, an hourly forecast, cryptocurrency and fuel prices, a rotating humorous response, open-source contribution summaries, project links, badges, and GitHub activity widgets. The portfolio under `docs/` loads its résumé-style content from `profile_data.json` in the browser.

## Architecture

```mermaid
flowchart TD
    S[Scheduled or manual GitHub Actions] --> W[Weather, fuel, humour, and GitHub APIs]
    W --> C[tmp JSON snapshots]
    T[README.md.template] --> R[update-readme workflow]
    C --> R
    G[generate_contributions.sh] --> R
    H[render_readme.sh] --> R
    R --> M[Generated README.md]
    G --> Q[docs/contributions.md]
    B[github-breakout action] --> I[Light and dark SVG assets]
    P[docs/profile_data.json] --> D[docs/index.html portfolio]
```

All workflows that write profile content use the `profile-content-writes` concurrency group. This serializes repository-writing jobs and reduces push conflicts.

## Repository map

| Path | Purpose |
| --- | --- |
| `README.md.template` | Stable profile layout and dynamic placeholders |
| `README.md` | Generated GitHub profile shown to visitors |
| `.github/workflows/` | Scheduled data downloads, rendering, humour updates, and Breakout generation |
| `scripts/render_readme.sh` | Literal placeholder replacement and unresolved-placeholder validation |
| `scripts/generate_contributions.sh` | Queries merged external pull requests and creates summary/detail Markdown |
| `scripts/generate_fuel_cards.sh` | Reads cached Kolkata fuel data and renders the fuel line |
| `tmp/` | Checked-in JSON snapshots consumed by the renderer |
| `docs/index.html` | Browser-rendered portfolio page |
| `docs/profile_data.json` | Portfolio content model |
| `docs/contributions.md` | Generated merged-contribution quest log |
| `images/` | Header, guestbook, and generated Breakout assets |

## Chapters

1. [Dynamic README Generation](01_dynamic_readme_generation_.md)
2. [Profile Content Management](02_profile_content_management_.md)
3. [Automated Workflows](03_automated_workflows_.md)
4. [External Data Connectors](04_external_data_connectors_.md)
5. [Local Data Caching](05_local_data_caching_.md)
6. [Data Transformation & Localization](06_data_transformation___localization_.md)
7. [Open Source Contribution Pipeline](07_open_source_contribution_pipeline.md)

---

<sub><sup>Updated from the current `arnabnandy7` repository structure.</sup></sub>
