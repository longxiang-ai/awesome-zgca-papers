# Awesome ZGCA Papers

[![Daily update](https://github.com/longxiang-ai/awesome-zgca-papers/actions/workflows/update-and-deploy.yml/badge.svg)](https://github.com/longxiang-ai/awesome-zgca-papers/actions/workflows/update-and-deploy.yml)
[![GitHub Pages](https://img.shields.io/badge/site-GitHub%20Pages-087f89)](https://longxiang-ai.github.io/awesome-zgca-papers/)

A bilingual, traceable index of research outputs from **Zhongguancun Academy (北京中关村学院)** and the **Zhongguancun Institute of Artificial Intelligence (中关村人工智能研究院)**.

> Public-source coverage is maximized, but absolute completeness cannot be guaranteed. Every item retains inspectable institution evidence.

## Discovery strategy

- Search structured affiliation metadata across Crossref, OpenAlex, Europe PMC, arXiv and DataCite.
- Backfill papers explicitly announced by the Academy's official research feed, then resolve their arXiv IDs and DOIs.
- Scan official project repositories for exact affiliation lines that are present in a paper PDF or README but absent from arXiv metadata.
- Merge formal publications, preprints and companion datasets without deleting existing records when a source is temporarily unavailable.

## Latest outputs

- [VLingNav: Embodied Navigation With Adaptive Reasoning and Visual-Assisted Linguistic Memory](https://doi.org/10.1109/tro.2026.3747248) — IEEE Transactions on Robotics (2027)
- [Train for Accuracy, Execute at Scale: Architecture-Preserving Inference for Equivariant Atomistic Foundation Models](https://arxiv.org/abs/2610.01036) — arXiv (2026)
- [TransNormal-2: Geometry-Grounded Rectified Flow with Edge-Aware Decoding for Precise Normal Estimation](https://arxiv.org/abs/2609.06665) — ICML 2026 (2026)
- [How Many Thoughts Can a Vector Hold? The Capacity of Reasoning by Superposition](https://arxiv.org/abs/2609.13747) — arXiv (2026)
- [A Ticket from Marginals to Joints: Coupled-Noise Distillation for One-Step Block Generation in Diffusion Language Models](https://arxiv.org/abs/2609.06324) — arXiv (2026)
- [SimpleMemVLA: A Simple but Effective Native-Video Memory for Vision-Language-Action Models](https://arxiv.org/abs/2609.05533) — arXiv (2026)
- [CoMLP: Cooperatively-Gated MLPs for Fine-Grained Cross-Modal Information Fusion in Medical Image Segmentation](https://arxiv.org/abs/2609.04781) — arXiv (2026)
- [NeuPAT: Neuron-aware Plasticity Allocation Tuning for Language-Preserving MLLMs](https://arxiv.org/abs/2608.08107) — arXiv (2026)

## Data sources

| Source | Status |
| --- | --- |
| arxiv | unavailable (TimeoutError) |
| arxiv_html_backfill | checked 48506/55254; 184 exact affiliation matches; 3576 pending; 3172 retry; last check 2026-12-21T06:02:53Z; discovery unavailable (HTTPError) |
| bza_official | unavailable (HTTPError) |
| core | optional key |
| crossref | ok (29 matched) |
| datacite | ok (36 matched) |
| europe_pmc | ok (0 matched) |
| github_projects | unavailable (TimeoutError) |
| lens | optional key |
| openalex | ok (0 matched) |
| semantic_scholar | optional key |

## Use the data

- [`public/data/works.json`](public/data/works.json) — normalized metadata
- [`public/data/works.bib`](public/data/works.bib) — BibTeX export
- [`public/data/stats.json`](public/data/stats.json) — collection statistics
- [`public/feed.xml`](public/feed.xml) — Atom feed

## Local development

```bash
npm ci
python3 scripts/pipeline.py build
npm run dev
```

Run networked discovery with `python3 scripts/pipeline.py fetch`. Optional API keys are documented in `.env.example` and should be stored as GitHub Actions secrets.

## Polite arXiv HTML backfill

Historical affiliation discovery uses the partner-university list published by
[`bjzgcai`](https://github.com/bjzgcai/.github/blob/main/profile/README.md#-partner-universities)
as a structured prefilter. OpenAlex first selects papers involving those institutions and an arXiv location; only that reduced queue is allowed to request `https://arxiv.org/html/<id>v1`.

```bash
python3 scripts/arxiv_html_backfill.py prefilter --from 2024-06-01
python3 scripts/arxiv_html_backfill.py start
python3 scripts/arxiv_html_backfill.py status
```

The local SQLite checkpoint is resumable and ignored by Git. arXiv requests are single-connection, at least 3.5 seconds apart by default, take a five-minute rest every 500 requests, and back off automatically after throttling or server errors. Only HTML matches in the author-affiliation region are published automatically; body-text matches remain audit-only associations.

GitHub Actions runs the same HTML check incrementally every day at 08:30 Asia/Shanghai. The committed `data/arxiv-html-state.jsonl` ledger prevents completed IDs from being fetched again; daily runs inspect the latest 120 days, while the weekly job rechecks OpenAlex discovery from June 2024 for delayed indexing.

## Corrections

Open an issue or pull request. Stable overrides live in `data/overrides.yml` and are never replaced by the automated pipeline.

## License

Code is MIT licensed. Aggregated metadata remains subject to its original source terms and always retains provenance links.
