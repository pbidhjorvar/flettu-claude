---
name: coverage-gaps
description: "Say what Flettu holds for one Icelandic company and what is missing: which years have figures, which filed annual reports it keeps, and which years or figures are not there yet. Use when the user asks whether Flettu has a company's accounts, which years are covered, why a figure or year is missing, or before a long analysis to check the data is there."
---

# Coverage and gaps

A short, factual answer about what Flettu holds for one company, so neither
the user nor you mistakes a gap for a zero.

## Tool sequence (budget: 3 calls)

1. `search_companies` with the name or kennitala. If several companies fit,
   ask the user which one.
2. `get_company` with the kennitala. Read, in this order:
   - `page`: the company's page on flettu.is, to link.
   - `coverage`: `figure_years` (years with figures), `report_years` (years
     with a filed report Flettu keeps), `has_figures`.
   - `filed_reports`: each report's year, `scope` (company, parent or group)
     and `document_id`.
   - `research_coverage`: whether collection of missing details is queued.
3. Only if the user asks about particular years or figures: `get_financials`
   with those `years` and `metrics`. Read `observations.missing_years`,
   `observations.missing_metrics` and `observations.note`.

Do not call `get_report_evidence` here unless the user asks to see a page.

## How to answer

- List the years with figures and the years with a filed report. A year with
  a report but no figures is a report not read yet.
- Name the gaps plainly: "No figures for 2021 and 2022", "No filed report
  for 2020". A gap is missing data, never zero, never a sign the company had
  no activity.
- If collection is queued, say the data may appear later and offer to look
  again.
- If `search_companies` finds nothing, say Flettu has no company by that name
  or kennitala; do not guess another.
- Link the company with `page`. Never build a flettu.is address yourself.

## Deliverable

```
<Name> (<kennitala 000000-0000>) <page link>
Figures: 2021–2025 (5 years)
Filed reports kept: 2019–2025 (2025 company and group)
Gaps: no figures for 2019–2020 (reports kept, not read yet)
```

## Hard rules

- Facts only. No judgement of the company from its gaps.
- Missing is never zero.
