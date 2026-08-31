# TEMPLATE_GUIDE — izvor stub
## Based on: stub_template_v1_0_10
## Convention: Strategos_Brand_Attribution_Convention_B1131_v1_14
## Session: SA/1.1.65 | Date: 31 August 2026

---

## Substitutions applied from stub_template_v1_0_10

| Placeholder | Value applied |
|-------------|--------------|
| PACKAGENAME | `izvor` |
| DISPLAYNAME | `Izvor` |
| REPONAME | `izvor` |
| ONELINER | `Intelligence feed aggregation tool.` |
| YEAR | `2026` |
| ATTRIBUTION | `by Strategos.` (Tier 2 — SA Tools) |

---

## Stub audit criteria — stub_template_v1_0_10 (C1–C21)

| Criterion | Status | Notes |
|-----------|--------|-------|
| C1 — src layout | ✅ | `src/izvor/` |
| C2 — hatchling build backend | ✅ | `build-backend = "hatchling.build"` |
| C3 — wheel target | ✅ | `[tool.hatch.build.targets.wheel]` |
| C4 — Proprietary licence | ✅ | `license = {text = "Proprietary"}` |
| C5 — Python floor >=3.11 | ✅ | `requires-python = ">=3.11"` |
| C6 — 3.11 classifier | ✅ | `Programming Language :: Python :: 3.11` |
| C7 — 3.12 classifier | ✅ | `Programming Language :: Python :: 3.12` |
| C8 — copyright + motto in pyproject | ✅ | Comment block at bottom of pyproject.toml |
| C9 — display name with diacritics | N/A | Izvor has no diacritics |
| C10 — correct one-liner (Product Directory) | ✅ | Izvor not yet in directory; B Pumpkin–confirmed one-liner used |
| C11 — attribution suffix | ✅ | `by Strategos.` (Tier 2) |
| C12 — GitHub link | ✅ | `Source = "https://github.com/ShadowStrike-CTF/izvor"` |
| C13 — plain text footer in README | ✅ | No asterisks, no markdown italics |
| C14 — LICENSE file | ✅ | Proprietary, filename `LICENSE` |
| C15 — .gitignore | ✅ | Standard Python ignores |
| C16 — publish.yml | ✅ | OIDC trusted publishing on `v*` tag |
| C17 — TEMPLATE_GUIDE.md | ✅ | This file |
| C18 — no War Room Suite | ✅ | N/A — new stub |
| C19 — PyPI trusted publishing configured | ⏳ | Configure via PyPI web UI after upload |
| C20 — name unified | ✅ | Single name `izvor` — stub = dev package |
| C21 — GitHub repo description | ✅ | `Intelligence feed aggregation tool.` (generic, no capability detail) |

---

## Files in this stub — git add sequence

```powershell
git add pyproject.toml README.md LICENSE .gitignore TEMPLATE_GUIDE.md
git add .github\workflows\publish.yml
git add src\izvor\__init__.py
```

COMMANDS.md is a local reference only — do NOT git add it.

---

## Attribution

Tool: Izvor | Stream: SA | Tier: 2 (SA Tools) | Attribution: by Strategos.
PyPI: `izvor` | GitHub: ShadowStrike-CTF/izvor

---

© 2026 Strategos Pty Ltd. All rights reserved.
Aut Viam Inveniam Aut Faciam
