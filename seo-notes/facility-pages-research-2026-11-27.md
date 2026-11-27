# Facility landing pages: research log (2026-11-27)

Pages:
1. /howard-r-young-correctional-institution-bail-bonds
2. /baylor-womens-correctional-institution-bail-bonds
3. /new-castle-county-police-jp-court-bail-bonds

## Status
- v1 pages pushed in commit 8928fe3 (thin content, no keyword research). User asked for full rework.
- Keyword metrics: PENDING. HindSEO (sm.hindseo.com) needs login in in-app browser. No metrics guessed.

## Verified facts (claim register)
| Claim | Source | Checked |
|---|---|---|
| HRYCI aka Gander Hill, Level 5, NE Wilmington, opened 1982 (first warden Howard R. Young), renamed Feb 2004 | doc.delaware.gov/views/hryci.blade.shtml | 2026-11-27 |
| HRYCI processes ~60% of all DOC admissions, houses majority of detainee population | same | 2026-11-27 |
| HRYCI address 1301 E 12th St, Wilmington; main phone 302-429-7700 | Bing local panel, jailexchange.com | 2026-11-27 |
| BWCI only women's prison in DE, opened Dec 29 1991, houses pre-trial and sentenced adult females, min/med/max | doc.delaware.gov/views/baylor.blade.shtml | 2026-11-27 |
| BWCI named for Delores J. Baylor (1995 SJR 25), first African-American warden in DE | same | 2026-11-27 |
| BWCI 660 Baylor Blvd, New Castle, DE 19720; phone 302-577-3004 | Bing local panel | 2026-11-27 |
| NCCPD HQ 3601 N DuPont Hwy, New Castle, DE 19720; 302-573-2800 | newcastlede.gov directory (via Bing) | 2026-11-27 |
| JP Court 11: 2 Penns Way Ste 100A, New Castle 19720, criminal, open 24/7, 302-323-4450 | courts.delaware.gov/locations/jpcourt.aspx, jp11 | 2026-11-27 |
| JP Court 20 Wilmington: 824 Market St Ste 210, Mon-Fri 8-4 | courts.delaware.gov/locations/jp20.aspx | 2026-11-27 |
| JP Court 7 Dover: 480 Bank Lane, 6am-midnight daily | courts.delaware.gov/locations/jp07.aspx | 2026-11-27 |
| Bail types OR, unsecured, secured, cash only; secured can be posted by relative or bail bondsman; paid to the Court | courts.delaware.gov/Help/Bail/ | 2026-11-27 |
| JP Court videophone system lets police/courts do business without travel | courts.delaware.gov/jpcourt/jpcriminal.aspx | 2026-11-27 |

## Competitor / SERP observations (Bing, region not verified)
- "howard r young correctional institution bail bonds": jailexchange.com (long FAQ page, inmate search, contacts, bail types, JP 11/20, public defender), bailbondfinders.com (402, down), delawareinmatesearch.org, doc.delaware.gov, inmateaid, wikipedia, 1stchoicebail.com resource page.
- "baylor women's correctional institution bail": bailbondfinders, doc.delaware.gov, jailexchange, delawareinmatesearch, inmateaid, prisonhandbook. No local bail agency page in top 10.
- "new castle county police arrest bail jp court 11": courts.delaware.gov jp11 + jpcriminal, courtnewcastlecounty.us, nccpdnews.com.
- Gap: SERPs dominated by directories; no local Delaware bail agency page with real process guidance for these facilities. Directories cover inmate lookup, contacts, bail types, FAQs; they lack a direct "who to call now" path.

## Content gaps to cover
- Inmate lookup (DOC locator / VINELink), what to have ready, bail paid at court not prison gate, bail types, holds/detainers delaying release, missing court consequences, scam warning (confirm licensed agent), visit/mail is facility business (point to DOC).

## Keyword metrics: Ahrefs via HindSEO (Keywords Explorer, Google US, 2026-11-27)
Semrush on HindSEO not active (user confirmed). Ahrefs lists: two lookups of 20 seeds + Matching terms.
SV = monthly US search volume, KD = Ahrefs KD. N/A = not in Ahrefs DB.

| Keyword | KD | SV | Page |
|---|---|---|---|
| baylor women's correctional institution | 0 | 500 | Baylor (PRIMARY) |
| baylor women's correctional institution inmate search | 15 | 40 | Baylor |
| baylor women's prison | 0 | 30 | Baylor |
| delores j baylor women's correctional institution | N/A | 20 | Baylor |
| baylor prison delaware | N/A | 10 | Baylor |
| baylor women's correctional institution address | N/A | 0-10 | Baylor |
| howard r young correctional institution | 5 | 250 | HRYCI (PRIMARY) |
| howard r. young correctional institution | 5 | 150 | HRYCI (same phrase, dotted form) |
| gander hill prison | 8 | 200 | HRYCI |
| howard r young correctional institution inmate search | 1 | 60 | HRYCI |
| wilmington delaware inmate search | 8 | 20 | HRYCI |
| howard r young correctional institution phone number | 0 | 10 | HRYCI |
| gander hill prison wilmington delaware | N/A | 10 | HRYCI |
| howard young prison | N/A | 10 | HRYCI |
| jp court 11 | 0 | 300 | JP/NCC (PRIMARY) |
| justice of the peace court 11 | 0 | 300 | JP/NCC |
| new castle county police | 9 | 250 | JP/NCC |
| new castle county jail inmate search | N/A | 50 | JP/NCC |
| new castle county jail | N/A | 40 | JP/NCC |
| new castle county police department | 8 | 10 | JP/NCC |
| new castle county police arrests | N/A | 10 | JP/NCC |
| jp court 11 phone number / jp court 11 new castle de | N/A | 0-10 | JP/NCC |
| delaware inmate search | 7 | 400 | EXCLUDED: statewide lookup intent, parent topic Sussex CI; future blog candidate |
| 24 hour bail bonds | 28 | 1.7K | Not assigned here (homepage / fast-release intent); natural mention only |
| bail bondsman near me | 46 | 3.2K | Not assigned (homepage / service-areas) |
| delaware bail bonds | 32 | 60 | Homepage owns |
| bail bonds delaware | 0 | 30 | Homepage owns |
| new castle county police news | 6 | 150 | EXCLUDED: news intent |
| delaware county inmate search | 22 | 150 | EXCLUDED: Delaware County, PA/IN/OH, wrong location |

Density rule (user): primary 0.8-1.0% of visible main-content words, measured with Blog Writing Skills content_check.py.

## v2 content (2026-11-27)
- Content lives in src/pages/facilityContent.js; renderer FacilityBailBondsPage in src/App.jsx.
- Each page: hero + urgent strip, facility intro + facts, 4 steps, inmate search, bail types (Delaware Courts), services (links to service pages + guides), release delays, after release, contact facility, scam warning (HRYCI/Baylor), FAQs (FAQPage schema), related links.
- Measured with content_check.py on prerendered <main>:
  - HRYCI "Howard R. Young Correctional Institution": 16 / 1750 words = 0.91%
  - Baylor "Baylor Women's Correctional Institution": 14 / 1531 = 0.91%
  - JP "JP Court 11": 14 / 1539 = 0.91%
- Titles: "Howard R. Young Correctional Institution Bail Bonds 24/7", "Baylor Women's Correctional Institution Bail Bonds 24/7", "JP Court 11 Bail Bonds | New Castle County Police Arrests".
- Not verified: live Google ranks, Google SERP (only Bing observed).
