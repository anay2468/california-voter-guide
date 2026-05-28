[README.md](https://github.com/user-attachments/files/28351607/README.md)
# California 2026 Voter Guide Dashboard

A plain-English, interactive dashboard for the **June 2, 2026 California Primary Election** and the **November 3, 2026 General Election** — covering Governor, U.S. House, State Legislature, statewide races, county-level races for the largest counties, and statewide ballot measures.

**Live site:** _add your GitHub Pages URL here once it's live_

## What's inside

- **Overview** — last-updated stamp, race-at-a-glance, latest polling, Governor race ratings from Cook / Sabato / Inside Elections / DDHQ, and click-to-expand breakdowns of the big themes (affordability, housing, energy, public safety, ICE, healthcare).
- **Governor Candidates** — searchable, filterable profiles for the top-polling candidates. Each card now includes:
  - **★ Endorsements** — newspapers, unions, electeds, national figures
  - **💰 Money** — Q1 and cumulative fundraising with CalMatters / Cal-Access source links
  - **📚 Dig deeper** — campaign site, Ballotpedia, Wikipedia, CalMatters, KQED, and FEC/OpenSecrets where applicable
- **Compare Issues** — side-by-side stance grid across the issues for the top candidates.
- **Other Statewide** — clickable profiles for ~56 candidates across Lt. Governor, AG, Secretary of State, Controller, Treasurer, Insurance Commissioner, Superintendent, and Board of Equalization.
- **U.S. House** — all 52 California districts grouped by region (Bay Area & North Coast, Central Valley, LA County, Orange County & Inland Empire, San Diego) with incumbents, ratings, and notes. Includes a Prop 50 redistricting callout and a forecaster-rating table for every competitive seat.
- **State Legislature** — chamber leadership cards (Limón, Rivas, Jones, Gallagher, Ashby, Laird), notable State Senate and Assembly races, and a **live OpenStates API legislator-lookup widget** for searching all 120 current California legislators.
- **Local Elections** — county selector covering the **top 5 most populous counties** (Los Angeles, San Diego, Orange, Riverside, San Bernardino) plus the **major Bay Area counties** (Santa Clara, Alameda, Contra Costa, San Francisco, San Mateo). Each county has races to watch, registrar contact info, key dates, and overlapping federal/state districts.
- **Ballot Measures** — explainers and full official text for ACA 13, SCA 1, and SB 42 (November 2026 ballot).
- **How to Vote** — key dates, registration, voting options, plus a **Find Your Representatives** launcher that deep-links to the CA Secretary of State voter portal, Congress.gov, OpenStates, and CalMatters.
- **Glossary tooltips** — hover/tap definitions for California-specific terms (top-two primary, Prop 50, supermajority).
- **Sources & Bias Transparency** — every source rated by political lean (via AllSides & Media Bias/Fact Check).

## What changed in this update (May 2026)

- Added **U.S. House**, **State Legislature**, and **Local Elections** tabs.
- Added **Race Ratings** (forecaster table) to the Overview.
- Added **Endorsements / Money / Dig deeper** blocks to every top-polling Governor candidate card.
- Added **OpenStates API integration** for live state-legislator lookup (free API key from open.pluralpolicy.com; stored only in the user's browser).
- Added **Find Your Representatives** address/ZIP launcher in the How to Vote tab.
- Added **glossary tooltips** for jargon-heavy terms.
- Updated the tab navigation to fit nine sections on desktop and scroll horizontally on mobile.

## How it works

Everything lives in a single self-contained `index.html` file — no build step, no backend, no external scripts. To update content, edit the HTML directly.

`california-2026-voter-dashboard.html` is an identical mirror of `index.html` kept for direct linking.

## Sources

Built from the California Secretary of State's official 2026 Voter Information Guide, Ballotpedia, CalMatters (including the "Billionaire blitz" finance investigation and the 2026 Voter Guide), KQED, KPBS, LAist, the San Francisco Chronicle, Sacramento Bee + McClatchy California, NBC News, CNN, Emerson College Polling, Cook Political Report, Sabato's Crystal Ball, Inside Elections, OpenStates (Plural Policy), Transparency USA, FEC, OpenSecrets, and candidates' own campaign sites. Polling and finance numbers reflect late-May 2026 reporting and shift weekly. See the dashboard's "Sources & Bias Transparency" section for full attribution.

## License

Public information; no rights reserved on the dashboard itself. Original candidate statements and ballot-measure text belong to the State of California.
