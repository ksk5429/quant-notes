# K-Fish Quant Notes

> Development notes, reviews, and progress log for the **K-Fish**
> swarm-intelligence prediction-market engine.
>
> Published at **https://ksk5429.github.io/quant-notes/**

This site is intentionally separate from the research-notes site (academic /
offshore-wind work) because the K-Fish project is a distinct agenda:
high-frequency algorithmic forecasting of prediction-market outcomes, with a
companion public risk-analyzer package.

## Status

| | |
|---|---|
| Stage | Notes on the state of 19 and 20 April 2026. Corrected on 25 December 2026; no later progress is reported. |
| Works today | The site builds without warnings (`mkdocs build --strict`, MkDocs 1.6.1, Material 9.8.3) and has no broken internal links. |
| Not yet | Many source links lead to the private `kfish` repository and show 404 without access. |
| Last checked | 25 Dec 2026, by an AI agent (built the site, tested all links); no person has checked this. |

Every push to `main` republishes the site. Pull requests are only built, not
published.

## What's in it

- Both primary planning documents in full:
  - [K-Fish compounding infrastructure — a 90-day build guide](docs/blueprints/90-day-build-guide.md)
  - [Production-grade GitHub blueprint for a three-repo Python stack](docs/blueprints/three-repo-blueprint.md)
- The 10 architecture-decision records (ADRs) as of the current build
- A build log of what shipped when
- Live validation artefacts: Brier-parity proofs, Polymarket + UMA smoke
  results, HIP-4 watchdog state
- A review area for discussing the project with collaborators

## Local preview

```bash
git clone https://github.com/ksk5429/quant-notes
cd quant-notes
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000
```

## Related repos

| Repo | Visibility | Purpose |
|---|---|---|
| [ksk5429/kfish](https://github.com/ksk5429/kfish) | private | Production uv-workspace monorepo (9-agent swarm, calibration spine, Telegram bot) |
| [ksk5429/polymarket-oracle-risk](https://github.com/ksk5429/polymarket-oracle-risk) | public, MIT | Package for UMA oracle manipulation-risk scoring. Installs from GitHub, not on PyPI |
| [ksk5429/quant-notes](https://github.com/ksk5429/quant-notes) | public | **This site** |
| [research-notes](https://ksk5429.github.io/research-notes) | private, public site | Separate site for offshore-wind PhD research |
| [ksk5429/quant](https://github.com/ksk5429/quant) | public | Overview page and the first K-Fish engine (historical) |

## License

Content © 2026 Kyeong Sun Kim. All rights reserved.
