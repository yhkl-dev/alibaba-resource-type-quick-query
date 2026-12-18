Quick lookup for Alibaba resource types

This repository contains `a.json` — a list of Alibaba Cloud resource types — and a small helper to perform quick lookups and optional GitHub code searches.

Quick start

- Ensure you have Python 3.8+
- Run a local lookup:

```bash
python tools/github_search.py --query ALIYUN::ECS::Instance
```

Optional: search GitHub for files mentioning the resource type

```bash
# Set GITHUB_TOKEN to increase quota and avoid rate limits
export GITHUB_TOKEN=ghp_xxx
python tools/github_search.py --query ALIYUN::ECS::Instance --github-search --repo yhkl/alibaba-resource-type-quick-query
```

What I added
- `tools/github_search.py`: simple CLI to search `a.json` locally and call GitHub Search API.
- `README.md`: usage notes.

Next suggestions
- Add caching for GitHub results
- Build a small web UI or VS Code extension for instant fuzzy lookup
- Periodically refresh `a.json` using a GitHub Action that collects resource types from official docs

Static GitHub Pages site

I added a static UI at the repository root that loads `a.json` and provides instant fuzzy search. Files added:

- `index.html`
- `static/app.js`
- `static/style.css`

To preview locally:

```bash
# from repo root
python3 -m http.server 8000
# then open http://127.0.0.1:8000 in your browser
```

Data source

`a.json` is a snapshot of the Alibaba Cloud ROS API `ListResourceTypes` (EntityType=All, region cn-hangzhou). Last updated: 2026-12-18, 1388 entries (1020 Resource + 351 DataSource + 17 Module).

Schema:

```json
{"ResourceTypes": [{"ResourceType": "ALIYUN::ECS::Instance", "EntityType": "Resource", "Provider": "ROS"}]}
```

Refresh:

```bash
aliyun ros ListResourceTypes --RegionId cn-hangzhou --EntityType All > /tmp/ros.json
python3 - <<'PY'
import json
src = json.load(open('/tmp/ros.json'))['ResourceTypeSummaries']
items = sorted(
    ({'ResourceType': x['ResourceType'], 'EntityType': x['EntityType'], 'Provider': x['Provider']} for x in src),
    key=lambda x: x['ResourceType'],
)
with open('a.json', 'w', encoding='utf-8') as f:
    json.dump({'ResourceTypes': items}, f, ensure_ascii=False, indent=2)
    f.write('\n')
PY
```

Note: old `ACS::` prefixed names are obsolete; current API returns `ALIYUN::` (resources), `DATASOURCE::` (data sources), and `MODULE::` (modules).
