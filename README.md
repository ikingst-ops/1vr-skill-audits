---
license: cc-by-4.0
language:
  - en
  - zh
  - ko
  - ja
  - pt
  - fr
  - de
  - es
  - ru
size_categories:
  - 10K<n<100K
pretty_name: 1VR Skill Health Checks
---

# 1VR Skill Health Checks — Open Dataset

Static health-check (audit) results for **83,955 AI agent skills**,
published by [1VR](https://1vr.com/skills) — a platform where agent
skills are actually run and checked, with records anyone can inspect.
This dataset is the machine-readable edition of the audit summaries
shown on 1VR skill pages and served by its public Skill Store API.

- `skill-audits.jsonl` — one JSON record per skill (83,955 lines).
- `skill-audits.csv` — the same records in flat CSV form (header + 83,955 rows).

> Release: exported **2026-12-08T12:21:35Z** from the 1VR production
> catalogue (publicly listed skills only). Previous releases covered
> 328 skills (2026-11-22) and 2,206 skills (2026-11-25); audit coverage
> has since grown to the full catalogue of 83,955 skills.

## What an "audit" is — and is not

Each skill's public source text (SKILL.md and bundled files, as
published by its author) is scanned by a fixed ruleset. The scan
records **factual signals only** — declared permissions, referenced
network endpoints, credential references, suspicious patterns (dynamic
execution, download-and-run pipes, world-writable permissions) and
declared dependencies.

Each skill gets a tier summarizing its signals:

- `clear` — no signals worth noting were found (2,705 skills, 3.2%).
- `notice` — signals exist that a user should be aware of (81,056
  skills, 96.5%; most are ordinary capabilities like network access or
  token use).
- `risk` — signals include patterns that warrant a closer look before
  use (194 skills, 0.2%).

**A tier is a summary of factual signals, not a safety verdict.** 1VR
never certifies a skill as "safe". Absence of a signal is not proof of
absence of a behavior — the scan is static, text-based, and limited to
what the author published. This release's summary fields carry each
skill's tier and total signal count (80,714 signals across the
catalogue; median 1 per skill, maximum 24); the per-signal evidence
for any skill is available live from its `audit_url`.

## Coverage in this release

| Slice | Count |
|---|---|
| Total skills | 83,955 |
| clear / notice / risk | 2,705 / 81,056 / 194 |
| Languages | en 55,481 · zh 24,885 · ko 776 · ja 725 · pt 543 · fr 488 · de 483 · es 477 · ru 97 |
| Categories | 7 top-level categories （其他 47,432 · 效率办公 10,781 · 开发编程 8,840 · 内容创作 6,264 · 数据处理 4,407 · 生活服务 3,396 · 社交社区 2,835) |
| Source platforms | ClawHub 77,437 · GitHub 6,204 · SkillHub 95 · Skills Directory 33 · others 186 |
| Audit timestamps | 2026-11-22 to 2026-12-08 (UTC, per record in `audit_checked_at`) |

Every publicly listed skill in the library has an audit in this
release (83,955 / 83,955); there are no pending or unexamined records.

## Attribution and link policy

This dataset intentionally contains **no links to source platforms**.
Each record attributes its origin as plain text in the `attribution`
field (for example `来源：GitHub @Anthropic`), alongside the
`source_platform` and `author` fields. The only URLs in the dataset
point to 1VR itself (`detail_url`, `audit_url`). Embedded URLs, bare
domains and e-mail addresses that appeared inside free-text fields
(name, tagline, author) were stripped during export, keeping the
readable name part where one existed.

## Field dictionary

| Field | Meaning |
|---|---|
| `id` | 1VR skill id (stable; matches `detail_url` / `audit_url`) |
| `name` | Skill name as published by its author |
| `tagline` | One-line description from the source listing |
| `category` | 1VR category label |
| `lang` | Primary language of the listing (`en`, `zh`, `ko`, `ja`, `pt`, `fr`, `de`, `es`, `ru`) |
| `author` | Author name, as publicly attributed on 1VR |
| `source_platform` | Platform the skill was sourced from (ClawHub, GitHub, …) |
| `attribution` | Plain-text origin credit, format `来源：<platform> @<author>` |
| `installs` | Install-instruction fetches recorded by the Skill Store for this skill, counting non-internal agents only (coverage is near zero in this release: 1 recorded fetch catalogue-wide) |
| `audit_tier` | `clear` / `notice` / `risk` (see above) |
| `audit_signals` | Total number of factual signals the health check recorded |
| `audit_checked_at` | When 1VR last ran the audit (ISO 8601, UTC) |
| `detail_url` | Human-readable skill page on 1VR |
| `audit_url` | Full health-check report as JSON (per-signal evidence) |

## Live data: the Skill Store API

This dataset is a snapshot. For live data, use the public API (no
account needed):

```sh
curl "https://1vr.com/api/v1/skills/search?q=pdf&limit=10"   # search + audit summary
curl https://1vr.com/api/v1/skills/66                          # one skill, full detail
curl https://1vr.com/api/v1/skills/66/audit                    # one skill's full audit report
curl https://1vr.com/api/v1/skills/featured                    # ranked by recent installs
```

Full agent-facing documentation: https://1vr.com/skill.md

## Update cadence

The dataset is re-exported weekly from the live catalogue; the export
timestamp above marks each release. Skills are added and re-audited
continuously on 1VR, so counts and tiers may change between releases.
Tiers are comparable only within the same audit ruleset.

## Citation

Plain: *1VR. Skill Health Checks Dataset. https://1vr.com/skills
(accessed YYYY-MM-DD).*

```bibtex
@misc{1vr_skill_health_checks,
  author       = {{1VR}},
  title        = {Skill Health Checks Dataset},
  howpublished = {\url{https://1vr.com/skills}},
  note         = {Audit reports: \url{https://1vr.com/api/v1/skills/\{id\}/audit}}
}
```

## Disclaimer

Audit results are static, factual signals extracted from publicly
published skill text at a point in time. They are provided for
research and decision-support only and **do not constitute a safety
certification, security guarantee, or endorsement** of any skill.
Skills can change after being audited; always review a skill yourself
before installing it.

## License

- **Data** (`skill-audits.jsonl`, `skill-audits.csv`): Creative
  Commons Attribution 4.0 International (CC BY 4.0); see
  `LICENSE.md`. Attribution: "1VR Skill Health Checks
  (https://1vr.com/skills)".
- Skill names, taglines and author credits belong to their respective
  authors; this dataset covers audit metadata and plain-text
  attribution only.
