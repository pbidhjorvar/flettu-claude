# Flettu

Research Icelandic companies in Claude. Flettu reads the annual reports that
companies file in Iceland, and answers with the figure, the year and the page
it was read from.

## Try it

- Which were Iceland's ten largest companies by revenue in 2025?
- What were Hagar hf.'s revenue and profit last year, and where do the figures come from?
- Compare Festi and Hagar: revenue, EBITDA and equity ratio over three years.
- Write a one-page profile of Bruggsmiðjan Kaldi.
- Which annual reports has Eimskip filed since 2019?

## What is inside

| Skill | What it does |
|---|---|
| `flettu` | How to find a company, read its figures and cite the source |
| `company-snapshot` | A one-page profile of one company |
| `peer-comparison` | A company beside others in the same industry and size |
| `industry-report` | The largest companies, totals and medians of an industry |
| `ownership-map` | Recorded owners, board and managers, each with date and source |
| `filing-finder` | Which annual reports a company has filed, and what a page says |
| `coverage-gaps` | Which years Flettu holds for a company and which are missing |
| `customer-list-screen` | A list of company ID numbers in, the latest accounts of each out |

The plugin contains text files only. It has no hooks and no scripts, and it
installs nothing on your computer.

## What it connects to

One server: `https://flettu.is/api/mcp`, run by Flettu. You sign in with a
Flettu account in the browser the first time. The plugin sends nothing to any
other service.

Claude sends Flettu the values each question needs, such as a company name, an
ID number or a year. Flettu keeps requests and answers for up to 90 days to
find errors and improve the data, and deletes them when you delete your
account. Personal ID numbers and the lists you send to `customer-list-screen`
are not kept.

Most tools only read. A few save something for you: opening a company can queue
a missing report for collection, and comparisons, screens and exports are saved
as results in your own Flettu account. `report_data_issue` sends Flettu a note
about a figure that looks wrong. No tool deletes anything.

Privacy policy: https://flettu.is/personuvernd
Terms: https://flettu.is/skilmalar

## Good to know

- A missing figure is missing. It is never shown as zero or estimated.
- Flettu shows facts from filed reports. It gives no credit rating, valuation
  or investment advice.
- Owners and board members are shown as recorded, with a date. Two people with
  the same name are not treated as one person.

## If something does not work

- **Claude does not find Flettu's tools:** open the plugin's page in Claude and
  connect Flettu under Connectors.
- **You are asked to sign in again:** reconnect there; the sign-in had expired.
- **A company or year is missing:** ask "What does Flettu hold for this company?"

Help: https://flettu.is/tengingar or flettu@flettu.is
