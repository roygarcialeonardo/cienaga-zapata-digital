# 01 — Living Geoportal of the Ciénaga

## Digital trust infrastructure: one governed, offline map for deciding on the wetland with evidence

> Proposal in preparation for due diligence. **No partner, counterpart, endorsement, co-financing or financing partner named in this document is confirmed.** Every institution mentioned is a proposed pathway to be verified and agreed in writing before submission or any movement of funds. Figures marked as *assumption* or *estimate* are orders of magnitude for a concept note, not quotations or commitments.

## Cover sheet

| Field | Detail |
|---|---|
| Project | 01 — Living Geoportal of the Ciénaga |
| Portfolio | Ciénaga de Zapata Digital — 12 proposals; this document develops one in depth |
| Territory | Ciénaga de Zapata, Matanzas, Cuba — Ramsar Site No. 1062 (452,000 ha) and UNESCO-MAB Biosphere Reserve (628,171 ha) |
| Grant requested (*estimate* by scope) | USD 180.000–350.000 |
| Duration | 9 months |
| Proposed financing routes (unconfirmed) | GEF (component or MSP with co-financing) · European Union · UNESCO · digital component of PROCARIBE+ / Mi Costa |
| Status | Concept in preparation for due diligence; no confirmed partner or counterpart |
| Document date | 18 December 2026 |

## 1. Executive summary

This is not a proposal to fund a mapping app. It is a proposal to fund the **evidence infrastructure** without which every project in the Ciénaga de Zapata starts from zero: an offline-first geoportal that brings together, under signed data governance, the habitat, mangrove, peat, trail, community and well layers of the Ramsar site and Biosphere Reserve; lets rangers and technicians report from the field without connectivity, with deferred synchronisation; and publishes an aggregate dashboard that any financing partner, institution or resident can audit without accessing sensitive data. It is the first link in the portfolio's recommended sequence (01 Geoportal → 03 Water-Fire Alert → 12 One-Stop Window) because the other projects — sentinels, early warning, carbon — need exactly this common base for their data to be comparable.

Investment proposition is a grant of **USD 180,000–350,000 over 9 months** (*estimate* by scope; see budget), with plausible Cuban in-kind co-financing of 20–35% (*assumption to negotiate, not committed*) and a declared recurrent cost of USD 28,000–55,000/year that an anchor institution must assume with a budget line before scaling: without that line the geoportal dies when the grant closes, and this document prefers to say so on page one rather than discover it in the final evaluation. In return the financing partner gets, within 90 days, a usable version 0 with the priority layers and, at closure, a public asset with metadata, an API for other projects and a registry of decisions taken with its data.

## 2. Context and evidence

The Ciénaga de Zapata, in Matanzas Province, Cuba, brings together three international recognitions that rarely coincide: it is **Ramsar Site No. 1062** (452,000 ha, designated on 12 April 2001), a **UNESCO-MAB Biosphere Reserve** (628,171 ha according to UNESCO's current page, designated in January 2000) and the core of the Ciénaga de Zapata National Park within Cuba's National System of Protected Areas (SNAP). Since 2024 it also appears on the **World Heritage Tentative List (ref. 6750)**; precision matters: it is a nomination file, **not** an inscribed World Heritage site, and no serious proposal should present it as one.

Those surfaces are not interchangeable — park, Ramsar site and Biosphere Reserve delimit different areas — and mixing them up is the first error an international reviewer will spot. The 2024 nomination file estimates some **1,350 species, 164 endemic to Cuba and 258 bird species**, and attributes to the Ciénaga around **86% of the world's wild population of the Cuban crocodile** (*Crocodylus rhombifer*); both figures are cited here as estimates from that file, with their date, not as our own censuses. The 2001 Ramsar information sheet recorded 19 communities and 9,390 people; **current population and recent tourism figures are not verified** in the sources reviewed for this study (18 December 2026), so this document does not use them as impact denominators: where a per-person cost would require that datum, the gap is declared rather than the quotient invented.

The Cuban policy framework to which the proposal must align is known and verifiable: **Law 150/2022** on the System of Natural Resources and the Environment (in force since 11 March 2024), **Decree-Law 83/2024** on the SNAP, **Tarea Vida** (the State Plan to confront climate change, with a new 2026–2030 stage in preparation) and **Decree 86/2023** on confronting climate change. International cooperation is governed by **Decree-Law 16/2020**: programmes and projects received by Cuba are approved with MINCEX involvement and a Cuban counterpart; for the major funds there is no direct route that bypasses that architecture, and this proposal does not promise one.

The financing context also imposes honesty about scale. Cuba's GEF-9 allocation is only **USD 8.59 million for the whole country in 2026–2030** (USD 4.99 million for biodiversity), so a proposal of this size cannot be presented as if it competed in a vacuum: it must enter as a component of already-funded programmes, as a small evaluable pilot, or with co-financing that multiplies the grant. The Cuban precedents that did secure large funding share a pattern: **Mi Costa** (GCF, USD 23.9 million + USD 20.3 million national, with CITMA-AMA as executor and UNDP as accredited entity), **Manglar Vivo** (Adaptation Fund, USD 6,067,320, an evaluated pilot that later scaled into Mi Costa) and **Ecovalor** (GEF, USD 9,580,653 + USD 37.8 million from the Government, on the economic value of ecosystem services, including tourism in Zapata). **PROCARIBE+** (regional GEF, ~USD 15.43 million) foresees a blue-carbon inventory in the Ciénaga de Zapata National Park, which means the Ciénaga already sits inside funded portfolios: the realistic opportunity is to supply the digital and MRV component those programmes need, not to duplicate them.

## 3. Problem

The problem is not an absence of data but its dispersion without common governance. Official cartography, scientific studies, management plans and the local knowledge of rangers and communities all exist; what is not on record is a single, updated map usable without a connection that joins habitats, trails, communities, wells and alerts with metadata on origin, date and owner. Every new project — conservation, water, tourism or carbon — pays again for the initial survey, produces layers incompatible with the previous project's and leaves its data on a drive nobody maintains. The result is threefold: management decisions taken with old or partial information; inability to demonstrate comparable results across years and financing partners (the central requirement of modern MRV); and the risk of publishing, through ignorance, sensitive locations of threatened species or infrastructure.

Connectivity aggravates the problem and also defines the solution: in dispersed communities, with irregular coverage and blackouts, a platform that demands permanent internet is a platform that goes unused. Hence the offline-first design — capture and query without a connection, deferred synchronisation at connected points — and hence the real cost is not the server (a VPS costs a few euros a month) but administering it, securing it, updating the layers and training those who feed it. Budgeting only for hosting would repeat the classic error of donated platforms: inauguration photo, abandonment within a year.

## 4. Theory of change

**If** the wetland's priority layers are consolidated in a single geoportal with agreed data governance (what is public, what is restricted, who updates and how often), **and if** rangers, technicians and communities can report offline from the field, **then** institutions will take management, alert and financing decisions on a common, auditable base, later projects will inherit a baseline instead of rebuilding it, and the marginal cost of each new monitoring effort will fall. The critical assumptions are three: that the technical counterpart endorses data governance before layers are published; that an anchor institution assumes the recurrent cost; and that actors use the system because it solves real work — reports, routes, alerts — not because a project obliges them. Each assumption has an indicator and a verification gate in the monitoring plan.

## 5. Objectives

1. Consolidate 8–10 validated priority layers (low scenario) or 14–18 (high) for the Ramsar site/Biosphere Reserve, with complete metadata on origin, date, scale and update owner.
2. Put into operation an offline-first PWA for querying and georeferenced reporting, in regular use by 12 institutional/community actors (low) or 20+ (high) at closure.
3. Agree and sign data governance: public aggregate layers, role-restricted layers, protection of sensitive locations and an update procedure.
4. Publish a public aggregate dashboard with update latency under 48 hours for validated alerts and reports, plus a documented API for the portfolio's other projects.
5. Leave installed capacity: trained staff, manuals in Spanish, spares and an identified recurrent line to operate 24 months beyond the grant.

## 6. Results and outputs

- Geoportal v1 in production (offline PWA + public dashboard + API) with code and documentation handed to the anchor institution.
- Catalogue of validated layers with metadata and a data-governance act signed by the proposed technical counterpart.
- Synchronisation points and 4–8 rugged tablets with GPS in field teams' hands (*assumption* by scenario).
- Baseline report on use: active actors, layers consulted, recorded decisions citing geoportal data.
- Independent closing evaluation with an explicit recommendation to scale, maintain or close, and a verified recurrent cost.

## 7. Activities by phase

### Phase 0 — Prior gates (Month 1)

Confirm legal lead and proposed counterpart; agree data governance and layer list; ask ONHG/GEOCUBA what cartography may be published and with what credit; define pilot community and sites. Without a data endorsement no layer is published.

### Phase 1 — Version 0 in 90 days (Months 1–3)

Consolidate the first layers from permitted open data (published Ramsar/MAB boundaries, free satellite imagery) and own monitoring layers; offline PWA for query and reporting; public aggregate dashboard; first training of rangers and technicians.

### Phase 2 — Fieldwork and validation (Months 3–6)

Validate layers in communities and trails with local teams; synchronisation points; SMS/USSD reporting mode in the high scenario; orthomosaics of pilot sites only with a state entity sponsoring the drone and authorisations (Decree 34/2021), or a satellite alternative.

### Phase 3 — Opening and handover (Months 6–9)

Documented API for projects 02, 03 and 04; operational handover to the anchor institution with manuals and spares; independent evaluation; scale decision conditional on real use and signed recurrent funding.

## 8. Schedule

| Phase | When | Activities and exit milestone |
|---|---|---|
| Phase 0 — Prior gates | Month 1 | Confirm legal lead and proposed counterpart; agree data governance and layer list; ask ONHG/GEOCUBA what cartography may be published and with what credit; define pilot community and sites. |
| Phase 1 — Version 0 in 90 days | Months 1–3 | Consolidate the first layers from permitted open data (published Ramsar/MAB boundaries, free satellite imagery) and own monitoring layers; offline PWA for query and reporting; public aggregate dashboard; first training of rangers and technicians. |
| Phase 2 — Fieldwork and validation | Months 3–6 | Validate layers in communities and trails with local teams; synchronisation points; SMS/USSD reporting mode in the high scenario; orthomosaics of pilot sites only with a state entity sponsoring the drone and authorisations (Decree 34/2021), or a satellite alternative. |
| Phase 3 — Opening and handover | Months 6–9 | Documented API for projects 02, 03 and 04; operational handover to the anchor institution with manuals and spares; independent evaluation; scale decision conditional on real use and signed recurrent funding. |

## 9. Governance and proposed counterpart (unconfirmed)

The governance below is a **proposed design, not an agreement**. No legal lead for the project, no signed counterpart and no letter of support is currently on record; naming them is the first due-diligence gate, and no approach to a financing partner should precede it.

| Role | Who would hold it (proposed, unconfirmed) | What it decides / what it may not do |
|---|---|---|
| Fiduciary recipient | Accredited international agency according to the route (e.g. UNDP or FAO for GEF/GCF routes; an accredited implementing entity for the Adaptation Fund) | Receives and disburses funds, applies its fiduciary and safeguard standards; does not replace Cuban stewardship |
| Technical authority | CITMA → Environment Agency (AMA) → National Centre for Protected Areas (CNAP), with CITMA's Matanzas territorial delegation | SNAP endorsement, management plans, licences and sensitive-data governance |
| Territorial administration | ECOCIENZAP (Enterprise for the Conservation of the Ciénaga de Zapata, Flora y Fauna Group, MINAG) | Access, park rangers, trails, carrying capacity and public use on the ground |
| Local government | Municipal Assembly and Municipal Administration Council (CAM) of Ciénaga de Zapata; Governor of Matanzas at provincial level | Territorial endorsement, fit with the municipal development strategy and, if applicable, a Local Development Project vehicle (Decree 174/2026) |
| Cooperation approval | MINCEX (Decree-Law 16/2020 and complementary rules) | Approves the cooperation project Cuba receives and endorses the foreign source and parties |
| Communities | Popular Councils and community representatives of participating communities, with a vote on the project committee | Local priorities, documented social consent and first grievance channel |
| Local executor | Local entity to be defined (Local Development Project, subcontracted MSME or counterpart unit), never a direct recipient outside MINCEX | Executes contracted activities; controls neither funds nor verification |
| Verification and audit | Independent evaluator and external auditor, contracted by the fiduciary agency | Verify results and indicators; audit accounts; publish reports |
| Grievance mechanism | In-person and paper-based channel in the communities plus a digital channel, with registry, response deadlines and a ban on retaliation | Receives grievances from any affected person, including offline |

Three design rules protect both the financing partner and the communities: **no single actor controls everything** (whoever executes does not verify, whoever verifies does not execute, whoever receives funds does not audit itself); **every commitment is signed before it is announced** (no financing partner logos or partners on the cover until an agreement exists); and **the exit is designed at the start** (every asset, dataset and recurrent line has a named institutional owner for the day after the grant).

## 10. Beneficiaries and participation

Direct beneficiaries: rangers and technicians of the territorial administration, specialists of the technical counterpart, municipal and provincial governments, and the teams of the portfolio's other projects, which inherit a baseline. Indirect beneficiaries: the territory's communities — 19 communities and 9,390 people in the 2001 Ramsar record; current population unverified, to be updated in phase 0 — who gain a reporting channel and a public dashboard, plus visitors and researchers consulting aggregates. Community participation is documented with minutes and representatives with a vote on the committee; gender and youth targets are set with the counterpart in phase 0 and budgeted under community/training.

## 11. Detailed budget and co-financing

**Low scope (USD 180.000):** Offline PWA, 8–10 priority layers, 12 actors, deferred synchronisation and a public aggregate dashboard.

**High scope (USD 350.000):** 14–18 layers, pilot-site orthomosaics if drone sponsorship and permits exist, API for other projects, SMS/USSD reporting, 20+ actors and extended assisted operation by phases.

| Budget line | Low (USD) | % | High (USD) | % |
|---|---:|---:|---:|---:|
| Staff | 68.400 | 38 % | 119.000 | 34 % |
| Equipment / sensors | 18.000 | 10 % | 49.000 | 14 % |
| Software / hosting | 28.800 | 16 % | 52.500 | 15 % |
| Fieldwork / logistics | 12.600 | 7 % | 31.500 | 9 % |
| Training | 10.800 | 6 % | 21.000 | 6 % |
| Community | 9.000 | 5 % | 17.500 | 5 % |
| MRV / evaluation | 9.000 | 5 % | 17.500 | 5 % |
| Administration | 12.600 | 7 % | 24.500 | 7 % |
| Contingency | 10.800 | 6 % | 17.500 | 5 % |
| **Total** | **180.000** | **100 %** | **350.000** | **100 %** |

**Plausible co-financing (*assumption to negotiate, not committed*):** 20–35 % of the grant, i.e. roughly USD 36.000–63.000 in the low scenario and USD 70.000–122.500 in the high scenario, in kind/CUP valued by an explicit method.

**Recurrent cost from year 2 (*estimate*):** USD 28.000–55.000/year.

**Cost per unit of impact:** USD 15,000–17,500 per active institutional actor; USD 18,000–25,000 per validated, maintained layer (*estimate*).

Budgeting method (assumptions flagged). The low/high range **is not the same project at two prices: it is different scope** — fewer sites, fewer units of equipment, less coverage — with fixed costs spread over fewer units, so the low scenario is usually more expensive per unit of impact, and that is stated openly. Staff at intermediate project scales (*estimate*, to be validated with the agency and counterpart): coordinator USD 1,200–2,000/month, specialist USD 900–1,500, field technician USD 400–800, community stipend USD 100–300, international consultant USD 500–900/day only where local capacity does not exist. Equipment with a **delivered-on-site factor of +35–70%** over list price (*estimate*): freight, insurance, customs, internal transport to dispersed communities, installation in a saline environment, calibration and 10–15% spares. Administration 5–7% and contingency 4–6%. Agency fees are **not included** (GEF 9.5%; GEF Small Grants 4%; Adaptation Fund 8.5% + 9.5%) and are added on top according to the route. Plausible Cuban co-financing is in kind and in CUP (time of already-employed staff, premises, boats, existing data); it must be valued at each institution's real salary scale, declare the exchange rate used — at the official rate it is worth roughly 4.4 times more in USD than at the reported informal rate — and be headlined on the conservative basis. **None of that co-financing is on record as committed**: these are ranges to negotiate, not signed letters.

### 11.1 Detailed budget allocation: budget by sub-line (low and high scenarios)

The Ciénaga de Zapata —a Ramsar site and Biosphere Reserve— cannot be managed or financed well with scattered, incompatible layers and no one responsible for updating them: every decision on mangrove, water, trails or communities pays for the initial survey again, and no one can prove what changed. This project turns that repeated cost into a shared, auditable asset: a single offline, governed map on which the portfolio's other projects build their data. The table below opens the budget down to sub-line level so that whoever finances it can check, before committing a cent, exactly what each amount buys and with what evidence it will later be proven.

| Budget line | Sub-line | Low (USD) | High (USD) | Evidence of expenditure |
|---|---|---:|---:|---|
| Staff | Geoportal coordination and data governance (which layer is public, restricted or blurred, and who updates it) | 23,372.28 | 40,662.30 | Contracts, payroll and signed data-governance record |
| Staff | GIS specialists: consolidation of the 8–10 priority layers (low) or 14–18 (high), with origin, date, scale and owner metadata | 20,130.12 | 35,021.70 | Versioned layer catalogue with complete metadata |
| Staff | Development of the offline PWA for consultation/reporting, deferred synchronisation, public dashboard and API for projects 02, 03 and 04 | 16,593.84 | 28,869.40 | Repository, versioned releases and offline-use tests |
| Staff | Field technicians who validate layers in communities and on trails and support first users | 8,303.76 | 14,446.60 | Georeferenced validation reports by site |
| Equipment / sensors | Rugged GPS tablets for rangers and field teams, with cases, batteries and chargers | 6,530.40 | 17,777.20 | Invoices, serial numbers and handover record per device |
| Equipment / sensors | Synchronisation points in communities/pilot sites: mini-PC or NAS, router, power backup and salinity protection | 4,933.80 | 13,430.90 | Installation photos, serial numbers and synchronisation log |
| Equipment / sensors | Field GPS units, record cameras and spares (10–15%) for a saline environment | 3,448.80 | 9,388.40 | Asset inventory with location and custodian |
| Equipment / sensors | Pilot-site satellite imagery and, only in the high scenario with state sponsorship and drone permits, authorised orthomosaics | 3,087.00 | 8,403.50 | Image licences and, if applicable, flight authorisations and delivered orthomosaics |
| Software / hosting | Configuration and hardening of the offline PWA and deferred synchronisation | 10,998.72 | 20,049.75 | Acceptance records per release and fixed-defect log |
| Software / hosting | Hosting (VPS), domain, certificates, off-site backups and uptime monitoring | 6,442.56 | 11,744.25 | Provider invoices and test-restore log for backups |
| Software / hosting | Public aggregate dashboard, documented API and role-based access controls for restricted layers | 7,280.64 | 13,272.00 | Public URL, API documentation and access log |
| Software / hosting | GIS tools, offline base maps, security testing and sensitive-data protection | 4,078.08 | 7,434.00 | Licences/test reports and closed-findings list |
| Fieldwork / logistics | Travel to communities and trails to validate layers with local teams | 5,194.98 | 12,987.45 | Travel orders, GPS tracks and site reports |
| Fieldwork / logistics | Boat and fuel for coastal and mangrove sites | 3,046.68 | 7,616.70 | Fuel receipts and boat logbook |
| Fieldwork / logistics | Per diems and lodging for field validation teams | 2,446.92 | 6,117.30 | Expense settlements with attendees and dates |
| Fieldwork / logistics | Local workshops to validate public/restricted layers, with minutes | 1,911.42 | 4,778.55 | Signed minutes and attendance lists |
| Training | Training rangers and technicians in offline georeferenced consultation and reporting | 4,240.08 | 8,244.60 | Attendance lists and practical assessment per participant |
| Training | Training layer administrators: metadata, versioning and update procedure | 2,935.44 | 5,707.80 | Supervised, logged update exercise |
| Training | Spanish guides and manuals, printed and inside the PWA itself | 1,988.28 | 3,866.10 | Copies delivered and version published in the PWA |
| Training | Training of trainers and refresher training before handover | 1,636.20 | 3,181.50 | Registry of trainers accredited by the proposed counterpart |
| Community | Community representation on the data-governance committee | 2,553.30 | 4,964.75 | Committee minutes with recorded votes |
| Community | Community consultations on what is published, what is blurred and what is not published | 2,811.60 | 5,467.00 | Minutes per community and publication agreements |
| Community | Stipends for pilot local reporters who feed validated reports | 2,174.40 | 4,228.00 | Report log per person and signed payments |
| Community | Grievance mechanism accessible on paper and digitally, with response deadlines | 1,460.70 | 2,840.25 | Grievance and response log (no personal data made public) |
| MRV / evaluation | Use baseline: active actors, layers consulted and registry of decisions citing the geoportal | 2,447.10 | 4,758.25 | Baseline report with system data |
| MRV / evaluation | Metadata and layer-quality audit before each release is published | 2,642.40 | 5,138.00 | Audit report per release with closed findings |
| MRV / evaluation | Independent closing evaluation (proposed, not confirmed): scale, maintain or close | 2,815.20 | 5,474.00 | Report by the proposed independent evaluator |
| MRV / evaluation | KPI dashboard and verification of alert/report update latency | 1,095.30 | 2,129.75 | Public dashboard and measured latency series |
| Administration | Grant management and accounting: complete expense ledger by sub-line with unique codes | 5,314.68 | 10,334.10 | Expense ledger reconciled with bank and invoices |
| Administration | Contracting and procurement with competitive quotes under the agreed threshold | 2,932.02 | 5,701.15 | Procurement files with compared quotes |
| Administration | Project office, communications and bank charges | 2,317.14 | 4,505.55 | Invoices and bank statements |
| Administration | Financing partner reports and updated due-diligence data room | 2,036.16 | 3,959.20 | Delivered reports and data-room access log |
| Contingency | Reserve for price and freight variation on tablets and synchronisation points | 4,774.68 | 7,736.75 | Spent only with the financing partner's written approval; invoice and compared quote |
| Contingency | Reserve to replace equipment damaged by salinity or power outages | 3,583.44 | 5,806.50 | Damage record, retired and replacement serial numbers |
| Contingency | Reserve to extend field validation if a layer requires a second visit | 2,441.88 | 3,956.75 | Report justifying the visit and prior written approval |
| **Total** |  | **180,000.00** | **350,000.00** |  |

- The figures in this table are a concept-note *assumption*, shown to the cent so the sums can be checked, not quotations: before each tranche is disbursed, the final quotation for the sub-lines that tranche finances is presented, and any difference is explained in writing.
- The fiduciary agency's fee, if the route requires one, sits outside this budget and is declared separately; it is not deducted from any sub-line without the financing partner's written approval.
- Contingency is used only with the financing partner's prior written approval, sub-line by sub-line, with the evidence stated in the table. Any unspent balance is returned to the financing partner or reallocated only with their written approval; it is never absorbed silently.
- Every expense is recorded in a single ledger with a unique code, date, supplier, invoice or receipt, contract or order, proof of payment, exchange rate applied if the expense is in CUP or another currency, serial number and location of purchased assets, and the name of who approved it. Without that complete record, the expense is not recognised as executed.
- Procurement uses competitive quotes under a threshold agreed in writing with the financing partner before the first disbursement (number of quotes by amount, justified exceptions and publication of awards on the dashboard).
- The counterpart, independent verifier and auditor cited in this document are always 'proposed, not confirmed' until a signed agreement exists; no partner or commitment is taken for granted in this table.

### 11.2 Milestone-based disbursements and close financing partner follow-up

The money is not handed over in advance or against promises: it is disbursed in five tranches, each released only when the previous milestone is verified with the stated evidence. No verified milestone, no next tranche.

| Tranche | Verifiable milestone | Evidence that proves it | % | Low (USD) | High (USD) |
|---|---|---|---:|---:|---:|
| Tranche 1 — Phase 0 (Month 1) | Legal lead and proposed counterpart confirmed in writing; data governance and layer list agreed; consultation on publishable cartography answered; pilot sites and communities defined. No layer is published without data endorsement. | Signed agreements, data-governance record and official correspondence in the data room | 10 % | 18,000.00 | 35,000.00 |
| Tranche 2 — Phase 1 (Months 1–3) | Version 0 working offline within 90 days: first priority layers with metadata, consultation/reporting PWA, public aggregate dashboard and first training completed. | Live demonstration/virtual tour, layer catalogue, dashboard URL and training lists | 30 % | 54,000.00 | 105,000.00 |
| Tranche 3 — Phase 2 (Months 3–6) | Layers validated in communities and on trails; synchronisation points operating; in the high scenario, SMS/USSD reporting and orthomosaics only with sponsorship and permits, or a documented satellite alternative. | Site validation reports, synchronisation log and, if applicable, flight authorisations | 30 % | 54,000.00 | 105,000.00 |
| Tranche 4 — Phase 3 (Months 6–9) | Documented API in use by other projects; operational handover to the proposed anchor institution with manuals and spares; recurrent-cost line identified in writing. | API documentation, handover record and delivered asset inventory | 20 % | 36,000.00 | 70,000.00 |
| Tranche 5 — Closure | Independent closing evaluation delivered (proposed, not confirmed), expense audit reconciled and a documented decision to scale, maintain or close. | Evaluation/audit report and final reconciled expense ledger | 10 % | 18,000.00 | 35,000.00 |
| **Total** |  |  | **100 %** | **180,000.00** | **350,000.00** |

**Close follow-up plan.**

- **Monthly public dashboard:** budget versus executed by sub-line (aggregates), traffic-light status of the five tranche milestones, project KPIs (validated layers published with metadata; monthly active institutional/community actors; update latency of validated alerts/reports; management decisions citing geoportal data; and sensitive-data exposure incidents (target: zero)) and progress documents/photographs, with privacy and sensitive data protected: sensitive species and infrastructure locations are never published precisely: the public sees aggregates and blurred coordinates, and access to restricted layers is logged by role.
- **Brief monthly report to the financing partner** (maximum two pages plus the month's expense ledger): what was spent by sub-line, which milestone advanced, what deviated and what decision is needed. **Quarterly review call** with minutes and agreements.
- **Semi-annual independent verification and closing audit/evaluation** (proposed, not confirmed): the proposed, not confirmed, verifier/auditor checks milestones, KPIs and a sample of expenses against invoices, assets and field results, and their report goes to the financing partner and is published in aggregate form.
- **Proposed mid-term and closing visits** for the financing partner or their proposed verifier, plus a **monthly virtual tour** (live or date-stamped recorded video) of the financed sites and equipment, to see progress without relying only on reports.
- **Full ledger visible:** the financing partner sees the complete expense ledger with its evidence, with only the necessary privacy and security redactions (personal data, sensitive coordinates); the public sees the same amounts aggregated by sub-line on the monthly dashboard. There is not one accounting for the financing partner and another for the public: there is a single ledger, at two levels of detail.

- **Deviation alerts, with clear thresholds and notice without waiting for the monthly report:** deviation above 10% in a sub-line against the period budget; delay above 30 days on a milestone; KPI below 80% of the period target; and any safeguards or privacy incident, notified to the financing partner within a maximum of 72 hours of detection.
- **If a milestone is not met:** the next disbursement pauses automatically —no verified milestone, no next tranche—; within 15 days a correction plan is presented with cause, cost and new date; any reallocation between sub-lines or tranches requires the financing partner's prior written approval; and if the plan does not correct the failure, an orderly closure follows: assets and data already created are protected, spending is audited and the unspent balance is returned.

## 12. Sustainability and income

This is public infrastructure and is financed as such: initial grant plus operation by the anchor institution. Plausible own income, not promised as the base: a service fee from projects consuming the API and bespoke layers (projects 02, 03 and 04 already budget their own MRV and can pay for the service instead of duplicating a platform), and data services to regional programmes needing a Zapata baseline. The *estimated* recurrent cost of USD 28,000–55,000/year covers 0.5–1 data post, hosting and support, layer updates and tablet replacement. Proposed sustainability rule: if no written recurrent commitment exists by month 6, scope freezes at the low scenario and a maintainable asset is delivered, not a doomed platform.

## 13. Monitoring, evaluation and KPIs

Quarterly monitoring with a public aggregate dashboard, semi-annual reporting to the financing partner, independent closing evaluation and a decision registry. The targets below are proposal targets, to be fixed definitively with the counterpart after the phase-0 baseline; none is presented as an already-observed result.

| Indicator | Baseline | Target (proposal) | Verification |
|---|---|---|---|
| Validated layers published with metadata | 0 consolidated (to confirm in phase 0) | 8–10 (low) / 14–18 (high) | Geoportal catalogue + governance act |
| Monthly active institutional/community actors | No baseline | 12 (low) / 20+ (high) by month 9 | Auditable usage logs, not downloads |
| Update latency of validated alerts/reports | Not measured | <48 h in 90% of cases | Capture-to-publication timestamps |
| Management decisions citing geoportal data | 0 recorded | ≥10 documented at closure | Minutes and reports citing layer and date |
| Sensitive-data exposure incidents | — | 0 | Audit of public layers and access registry |

## 14. Risks and safeguards

| Risk | Mitigation |
|---|---|
| Publishing sensitive layers without endorsement (species, strategic wells, infrastructure) | Signed data governance before publishing; public aggregates and blurred coordinates; role-restricted layers; declared blocker: no CNAP/ECOCIENZAP endorsement, no publication. |
| Outdated base data forcing a re-survey | Phase-0 inventory with date and scale per layer; field budget for validation; declare age in metadata instead of disguising it. |
| Dependence on a single developer | Code delivered with documentation, counterpart staff trained and manuals in Spanish; procurement with handover criteria. |
| Insufficient connectivity to synchronise | Offline-first design, deferred synchronisation and SMS mode in the high scenario; no critical flow requires permanent internet. |
| Platform abandoned when the grant closes | Recurrent-funding gate at month 6 and scope freeze if unsigned; closing evaluation with an honest maintain-or-close recommendation. |

Minimum operational safeguards, to be formalised in the environmental and social framework required by the chosen financing route (GCF ESS, GEF safeguards or Adaptation Fund policy, as applicable): documented participation with minutes — not photographs — before indicators are fixed; gender and youth targets with their own budget, not as a declaration; personal-data protection under **Law 149/2022** (consent, role-based access, data-subject rights); sensitive species and infrastructure data **never** in public layers with exact coordinates; occupational and field safety with protocols, protective equipment and insurance where applicable; anti-corruption through competitive procurement, a conflict-of-interest registry and publication of awarded contracts; a grievance mechanism accessible offline and without retaliation; and sanctions screening before any payment, equipment or platform with a United States nexus — general OFAC licences exist for environmental and humanitarian projects (§515.575, §515.590, §515.591) with limits, banking risk persists and, since 13 July 2026, MINTUR's designation as an SDN is relevant if any tourism component had a US nexus; prior legal advice is non-negotiable and its cost belongs in the preparation phase.

## 15. Permits and legal framework

Minimum proposed counterpart: AMA/CNAP + ECOCIENZAP + CITMA Matanzas delegation. Critical permits: **data governance and sensitive layers** endorsed by the technical counterpart (blocker: publishing layers without that endorsement); **ONHG/GEOCUBA** if official cartography is used — MINFAR Resolution 5/2022 regulates maps, plans and aerial/space imagery; internet cartographic information may be used on the terms of the rule, but topographic plans and metric imagery are regulated —; licence for access to natural areas (CITMA Resolution 79/2015) if field data are collected outside approved public use; **Law 149/2022** if reporters' personal data are held. Drones only with a sponsoring state entity, IACC/MINFAR/MINCOM authorisation and authorised import (Decree 34/2021); the default fundable alternative is open satellite imagery. Cross-cutting: a Decree-Law 16/2020 cooperation file with MINCEX endorsement before receiving funds.

## 16. Comparable reference cases and adapted lessons

This project is guided by environmental data platforms that did obtain international financing, adapting their structure — a data hub with due-diligence-ready profiles, a shared baseline, governance before technology — without copying texts or promising their results.

| Funded case (cited) | What it did | Lesson adapted to this project | Difference preventing copying its result |
|---|---|---|---|
| Caribbean BluEFin Hub (GEF USD 6 M + USD 40.17 M co-financing) | Regional digital hub cataloguing blue-economy opportunities with investor-ready profiles. | The structural lesson: a hub is worth the quality and comparability of its profiles, not its technology; hence the layer catalogue with metadata and the API for other projects. | BluEFin is regional and financial; the Geoportal is territorial and managerial: its 'client' is public decision-making, not the investor. |
| Ecovalor, Cuba (GEF USD 9,580,653 + Government USD 37.8 M) | Economic valuation of ecosystem services, including tourism in Zapata, with municipal environmental planning in the Ciénaga. | Reuse already-funded data and planning instead of re-surveying; phase 0 inventories which Ecovalor/SNAP layers can be reused with credit. | Ecovalor was a national valuation programme; this project is the infrastructure that keeps those data alive. |
| PROCARIBE+ (regional GEF ~USD 15.43 M) | Caribbean marine protected area management; foresees a blue-carbon inventory in the Ciénaga de Zapata National Park. | Position as the data/MRV component of an already-funded programme, with compatible indicators, instead of competing for Cuba's scarce GEF-9 allocation. | PROCARIBE+ decides its components; the proposal must arrive as a technical offer through the counterpart, not as a rival project. |

## 17. Investment proposition

The financing partner is asked for: (1) a grant of USD 180,000 (low scope) to USD 350,000 (high) over 9 months, disbursed by milestones — signed data governance, v0 at 90 days, field validation, evaluated handover —; (2) acceptance that the agency fee is added according to the route; (3) funding of the independent closing evaluation within the grant, not as an extra; and (4) conditioning any scale-up on two proofs: measured real use and recurrent funding signed by the anchor institution. Partial-grant scenarios (on the USD 265,000 midpoint): 50% ≈ USD 132,500 buys a complete v0 with fewer layers — fewer complete things, not everything half-done —; 75% ≈ USD 198,750 covers the low scenario with reinforced field validation; 100% allows a solid low scope or the high scope with API and SMS.

## Annexes

### Annex A. Summary logical framework

| Level | Description | Indicators | Assumptions |
|---|---|---|---|
| Impact | Wetland decisions based on verifiable, comparable evidence | Validated layers published with metadata; Management decisions citing geoportal data | Counterpart and recurrent funding confirmed in writing |
| Outcome | Consolidate 8–10 validated priority layers (low scenario) or 14–18 (high) for the Ramsar site/Biosphere Reserve, with complete metadata on origin, date, scale and update owner. | Monthly active institutional/community actors | Permits and protocol signed in phase 0 |
| Outputs | Geoportal v1 in production (offline PWA + public dashboard + API) with code and documentation handed to the anchor institution.; Catalogue of validated layers with metadata and a data-governance act signed by the proposed technical counterpart.; Synchronisation points and 4–8 rugged tablets with GPS in field teams' hands (*assumption* by scenario). | Milestone-accepted deliverables | Equipment imported through an authorised channel, on time |

### Annex B. Declared assumptions and limits

- Active actors and layers: proposal targets to set with the counterpart in phase 0; not observed results.
- Tablets, local server and drone (high scenario only) at reference prices with a +35–70% delivered-on-site factor (*estimate*).
- Co-financing 20–35% in kind: plausible range to negotiate, with no signed commitment.
- Unit cost: USD 0.40–0.77 per Ramsar hectare with layers available (order of magnitude only); more defensible: USD 15,000–17,500 per active actor and USD 18,000–25,000 per validated, maintained layer.
- Recent population and tourism unverified; not used as impact denominators.
- No cited partner, endorsement, co-financing or financing partner is confirmed; every institution is a proposed pathway.

### Annex C. Due-diligence data room

Proposed index, to be completed with real documents before submission (none is assumed to exist): 01 legal/registration and legal lead; 02 governance and policies (safeguards, anti-corruption, grievances, data); 03 proposed team and partners with real CVs; 04 theory of change and logical framework; 05 Excel budget with 50/75/100% scenarios and co-financing method; 06 permits, land and authority consultations; 07 environmental and social safeguards; 08 MRV and baseline evidence; 09 risks and insurance; 10 finance and prior audits if any; 11 co-financing and letters — real ones only, none as a courtesy —; 12 communications and image consents; 13 due-diligence Q&A with a version registry.

### Annex D. Sources

- UNESCO-MAB, Ciénaga de Zapata: https://www.unesco.org/en/mab/cienaga-de-zapata
- Ramsar, Site 1062 information sheet (RIS): https://rsis.ramsar.org/RISapp/files/RISrep/CU1062RIS.pdf
- UNESCO, Tentative List ref. 6750: https://whc.unesco.org/en/tentativelists/6750/
- GCF, Cuba (Mi Costa): https://www.greenclimate.fund/countries/cuba
- GEF project database (Cuba; Ecovalor; PROCARIBE+): https://www.thegef.org/projects-operations/database
- PROCARIBE+, marine protected areas in Cuba: https://www.procaribeplus.org/es/pages/marine-protected-areas-cuba
- Vida Manglar (Colombia): https://www.conservation.org/projects/vida-manglar-carbon-project
- Base study for this portfolio: `ESTUDIO-ENTIDADES FINANCIADORAS-2026-12-18.md` and the counterpart, permits and budget matrix `CONTRAPARTE-PERMISOS-PRESUPUESTO-2026-12-18.md` (18 Dec 2026), source of the budgets, permits and routes cited here.

Declared limits: recent population and tourism unverified; current management plan and carrying capacity not on record in the open sources consulted; current institutional office-holders unverified (offices are cited, not persons); next GEF Small Grants call not on record. All of this must be verified with the counterpart before submission.
