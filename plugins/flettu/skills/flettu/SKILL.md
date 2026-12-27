---
name: flettu
description: "Research Icelandic companies with Flettu: find a company by name or kennitala, read its annual-report figures with their sources, compare companies and rank or screen industries. Use when the user asks about an Icelandic company, its revenue, profit, equity, group or industry, mentions a kennitala, ársreikningur, ehf. or hf., or asks to compare or list Icelandic companies."
---

# Flettu: Icelandic company research

Flettu (flettu.is) holds Icelandic companies' registry facts and figures from
their filed annual reports, with the source and period of each figure. The
first call asks the user to sign in with a Flettu account.

## The workflow

1. **Lists, rankings and totals across companies:** `query_companies`. The
   largest by revenue, most profitable, most employees, fastest growth, a town,
   an industry (ÍSAT), a legal form or a founding decade; filters on any
   figure; totals per industry, town or legal form (a group counts once).
2. **One company:** `search_companies` with a name or kennitala, then
   `get_company` (profile, group, key figures) and `get_financials` (every
   figure by year with the change from the year before). If several companies
   fit a name, ask the user which one.
3. **Compare:** `compare_companies` (two to ten companies, chosen years).
4. **Show the source.** For a figure read from a filed report, call
   `get_report_evidence` and cite the document and page.
5. **Export:** `export_research` with `format` xlsx, pdf, csv or json when the
   user wants a file.

## How to present results

- **Financial years.** Some companies' years do not follow the calendar (Hagar:
  March to February). A year counts as the calendar year most of its months
  fall in; give the real period when Flettu returns one.
- **Groups.** Say when a company belongs to a larger group, especially when a
  parent and its subsidiary both appear.
- **Unusual figures.** When a row is flagged `unusual`, say the profit likely
  includes one-off items.
- **Missing is not zero.** When a figure is missing, say so. Never treat it as
  0 or estimate it.
- **Say what the number is.** Give the year, unit and scope (company or group)
  with every figure.
- **Icelandic formatting.** Millions of krónur as `502 m.kr.`, billions as
  `1,6 ma.kr.`; decimal comma, full stop for thousands (`13.196`). Kennitala
  as `541205-1520`.
- **Link** each company with the `page` or `company_url` the tools return.
  Never build a flettu.is URL yourself.
- **Cite** a figure's `source.pdf_url` (rows from `query_companies` and
  `compare_companies` carry `sources: {metric: {...}}`), or name the document
  and page.
- **People.** Flettu does not give personal data about private individuals.

## Workflows and call budgets

Pick the smallest workflow that answers the question. Each skill has the
details; the budget is the most calls a normal answer needs. Ask the user
before going past it.

| Workflow | Skill | Tool order | Budget |
|---|---|---|---|
| Company dossier | `company-snapshot` | `search_companies` → `get_company` → `get_financials` → `get_company_timeline` → `get_report_evidence` for years in `checks` | 6 |
| Owners and board network | `ownership-map` | `search_companies` → `get_company` → `search_company_relationships` per name followed → `query_companies(kennitalas=[...])` for the linked companies' figures | 8 |
| Peer comparison | `peer-comparison` | `search_companies` → `get_company` → `query_companies` (peers by ÍSAT and size) → `compare_companies` | 5 |
| Coverage and gaps | `coverage-gaps` | `search_companies` → `get_company` (`coverage`, `filed_reports`) → `get_financials` only for the years in question | 3 |

Rules for every workflow:

- **Missing is never zero.** A year or figure the tools do not return is
  missing; say so and never fill it in or estimate it.
- **Link the page the tools return** (`page`, `company_url`, `source.pdf_url`).
  Never build a flettu.is address yourself.
- **Lists in one call.** For more than two companies use
  `query_companies(kennitalas=[...], limit=100)`, never one `get_company` each.
- **Before a large pull** (dozens of companies or many years) call
  `get_account_usage` and stay within what is left.
- **When a tool fails**, read the error code (`not_found`, `invalid_arguments`,
  `not_permitted`, `coverage_gap`) and say what it means. Never answer with
  figures you remember instead.

## When the data is not there yet

If a company or year has not been collected yet, say the figures are not
available yet and offer to look again later.
