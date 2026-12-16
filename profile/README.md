# AION Analytics (India) - Official GitHub Organization

**AI systems and software company building domain-specific intelligence infrastructure for India and Lithuania.** This is the **official GitHub organization** of AION Analytics Private Limited for AION's open-source packages, public model documentation and research. [Company website](https://aionanalytics.in/) · [Identity and scope](https://aionanalytics.in/llms.txt)

## Open-source tools

- **[Indian Market Calendar](https://github.com/AION-Analytics-India/aion-indian-market-calendar):** MIT-licensed calendar and session utilities for Indian markets, including settlement-day and expiry-date interfaces. [PyPI](https://pypi.org/project/aion-indian-market-calendar/)
- **[Lithuanian Market Calendar](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar):** MIT-licensed computed Lithuanian holidays, TARGET settlement-day utilities and exchange calendars using refreshed data. [PyPI](https://pypi.org/project/aion-lithuanian-market-calendar/)
- **[MCP Server](https://github.com/AION-Analytics-India/aion-mcp-server):** an AGPL-3.0-or-later-licensed wrapper for the hosted Indian Market Intelligence service. The wrapper license does not cover the proprietary inference service or confer API access. [License](https://github.com/AION-Analytics-India/aion-mcp-server/blob/main/LICENSE) · [Access and entitlements](https://aionanalytics.in/apis)

Install from PyPI:

```sh
pip install aion-indian-market-calendar
pip install aion-lithuanian-market-calendar
pip install aion-indian-market-intelligence-mcp
```

The two calendars need no AION account or API key. The MCP server installs freely, but answers come from the hosted service, which needs credentials and model-specific entitlements ([access](https://aionanalytics.in/apis)).

Current Calendar releases, verified on PyPI 10 December 2026:

- **[India 1.8.1](https://pypi.org/project/aion-indian-market-calendar/1.8.1/):** bundled 2026 data runs to 31 December 2026 (1.8.1, 3 December 2026; no holiday, session or event changed from 1.8.0). 1.8.0 added bounded 2026 exchange-session data, corrected NSE INR CDS hours (09:00-17:00 IST), separate currency holidays and date-specific Muhurat windows. Supported non-agri commodity hours distinguish US daylight-saving and standard-time seasons. No 2027 or agricultural-contract coverage claim. [Release details](https://github.com/AION-Analytics-India/aion-indian-market-calendar/blob/main/CHANGELOG.md)
- **[Lithuania 1.3.0](https://pypi.org/project/aion-lithuanian-market-calendar/1.3.0/):** 16 Lithuanian statutory holiday entries, TARGET settlement utilities, 19 European session templates and verified 2026 full-day closures for Vilnius, Riga and Tallinn. Session templates are not verified holiday coverage for all 19 venues. [Release details](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar/blob/main/CHANGELOG.md)

Both releases require Python >=3.10. Production automatic software installation remains disabled. Users must manually upgrade with pip; automatic calendar-data refresh does not install a new Python package. Earlier releases remain documented in the linked changelogs.

## Start here

**Canonical GitHub home:** [github.com/AION-Analytics-India](https://github.com/AION-Analytics-India). The separate AION-Analytics account is a secondary maintainer account, **not another official organization or product catalogue**. Use this organization for public releases, research and developer issues.

**This is the maintained publishing organization.** Start from the code repository if you plan to inspect, fork or contribute; use the listed PyPI release to install. The older [calendar documentation mirror](https://github.com/AION-Analytics-India/aion-indian-market-calendar-docs) is not the source repository.

**Choose your route:** [Developers](https://aionanalytics.in/for-developers) · [Institutions](https://aionanalytics.in/for-institutions) · [Citizens](https://aionanalytics.in/for-citizens) · [Full product registry](https://aionanalytics.in/models)

- **Python developers:** inspect, fork or contribute to the [Indian Market Calendar (source)](https://github.com/AION-Analytics-India/aion-indian-market-calendar) or the [Lithuanian Market Calendar (source)](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar). Both are MIT licensed; core calendar use does not require an AION account or API key. [India on PyPI](https://pypi.org/project/aion-indian-market-calendar/) · [Lithuania on PyPI](https://pypi.org/project/aion-lithuanian-market-calendar/)
- **AI and API developers:** install the [IMI client](https://pypi.org/project/aion-indian-market-intelligence/) or [MCP server](https://pypi.org/project/aion-indian-market-intelligence-mcp/). Installation is separate from the proprietary hosted service: inference requires credentials and model-specific entitlements. [API catalogue and access](https://aionanalytics.in/apis)
- **Researchers:** read [AION Research](https://github.com/AION-Analytics-India/aion-research), the [canonical library](https://aionanalytics.in/research) and [public validation records](https://aionanalytics.in/veritas/validation). Published findings, citations and limitations do not grant access to proprietary implementations.

Install the calendars from their canonical [Indian](https://pypi.org/project/aion-indian-market-calendar/) and [Lithuanian](https://pypi.org/project/aion-lithuanian-market-calendar/) PyPI distributions:

```sh
pip install aion-indian-market-calendar aion-lithuanian-market-calendar
```

For example, compare settlement days using the documented [India](https://github.com/AION-Analytics-India/aion-indian-market-calendar) and [Lithuania](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar) interfaces:

```python
from aion_indian_market_calendar import is_settlement_day as india_settles
from aion_lithuanian_market_calendar import is_settlement_day as euro_settles

india_settles("2026-04-01")  # False
euro_settles("2026-04-03")  # False
```

Both packages automatically obtain published calendar-data updates through the shared [versioned, hash-verified manifest contract](https://github.com/AION-Analytics-India/aion-market-calendar-data). Supported online installations do not need a new PyPI release for each ordinary holiday or closure update. The normal refresh interval is daily; verified cached or bundled data provides fallback. Offline installations do not receive new data until a permitted refresh can succeed. [Indian behavior](https://github.com/AION-Analytics-India/aion-indian-market-calendar) · [Lithuanian behavior and offline option](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar)

Next: [developer documentation](https://aionanalytics.in/for-developers), [institutional enquiries](https://aionanalytics.in/for-institutions), or [citizen services](https://aionanalytics.in/for-citizens).

## Featured public repositories

These six projects represent AION's current public developer tools and product disclosures. **Use the source repositories below**, not the older documentation mirror or the secondary GitHub user account.

| Project | What visitors can use or inspect | Access |
| --- | --- | --- |
| **[Indian Market Calendar](https://github.com/AION-Analytics-India/aion-indian-market-calendar)** | NSE/BSE/MCX/CDS trading and settlement days, phases, expiries and holidays in Python | [MIT source](https://github.com/AION-Analytics-India/aion-indian-market-calendar) · [PyPI](https://pypi.org/project/aion-indian-market-calendar/) |
| **[Lithuanian Market Calendar](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar)** | Lithuanian statutory days, TARGET euro settlement and supported European trading sessions | [MIT source](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar) · [PyPI](https://pypi.org/project/aion-lithuanian-market-calendar/) |
| **[AION Intraday Infrastructure](https://github.com/AION-Analytics-India/aion-intraday-infrastructure)** | Public documentation for professional intraday analytics, options Greeks, institutional APIs and proposed leased deployments. No raw market-data redistribution or retail signal access. | [Institutional review](https://github.com/AION-Analytics-India/aion-intraday-infrastructure) - [Data rights](https://github.com/AION-Analytics-India/aion-intraday-infrastructure/blob/main/docs/DATA_RIGHTS_AND_PRIVACY.md) |
| **[AION Sentinel documentation](https://github.com/AION-Analytics-India/aion-sentinel)** | Proprietary hosted financial, accounting and company-relationship analysis for human review; documentation only | [Product page](https://aionanalytics.in/models/sentinel) · [Public demo](https://aionanalytics.in/demo/sentinel) |
| **[Indian Market Intelligence (IMI)](https://github.com/AION-Analytics-India/aion-indian-market-intelligence)** | Public integration, API contract and documentation for Indian financial-event sector impact | [Hosted API access](https://aionanalytics.in/apis) · [Model page](https://aionanalytics.in/models/indian-market-intelligence) |
| **[Veritas](https://github.com/AION-Analytics-India/aion-veritas)** | Pre-open index probability bands and their public validation record, including misses (the methodology is not published) | [Public receipts](https://aionanalytics.in/veritas/validation) · [7-day NIFTY trial and plans](https://aionanalytics.in/veritas) |

For published evidence, see **[AION Research](https://github.com/AION-Analytics-India/aion-research)**. The **[market-calendar data repository](https://github.com/AION-Analytics-India/aion-market-calendar-data)** supports both calendars but is not a separate end-user package.

## Flagship infrastructure

**Flagship professional infrastructure:** [AION Intraday Infrastructure](https://github.com/AION-Analytics-India/aion-intraday-infrastructure) documents professional, licensed market-data processing, institutional quant analytics and proposed customer-isolated delivery. This is a documentation-only offer, not a retail trading product or a generally available signal lease.

**Flagship execution and provenance:** [AION Setu](https://aionanalytics.in/models/order-execution-agent) is a universal broker-execution architecture focused on simpler customer API onboarding, local customer-controlled execution safeguards and an auditable signal-to-order chain. Broker-specific deployment and exchange approval remain separate gates. Pending Indian provisional patent application **202621086466** was filed by Lokesh Gupta individually; it is not a granted patent or a representation of automatic company ownership. Public technical evaluation and licensing are by institutional enquiry.

## Hosted products

These services have separate access conditions. Public client code does not include their proprietary models or implementations. The [current product registry](https://aionanalytics.in/models) and [API catalogue](https://aionanalytics.in/apis) govern availability and plans.

- **[Indian Market Intelligence](https://aionanalytics.in/models/indian-market-intelligence):** financial headlines, circulars or notifications to structured sector-impact output. Hosted API with a credentialed free plan and paid plans; model-scoped quotas apply. [Access](https://aionanalytics.in/apis) · [Demo](https://aionanalytics.in/demo)
- **[Veritas](https://aionanalytics.in/models/veritas):** pre-open probability bands for NIFTY 50, BANK NIFTY and SENSEX, with public post-session receipts including misses. NIFTY 50 live access has a **free 7-day trial** (verified email and passkey, no card; 168 hours including non-trading days); continued or other-index access requires a subscription. Live bands are not public without an eligible key. A band is not a trade instruction. [Trial and subscriptions](https://aionanalytics.in/veritas) · [Public model card](https://github.com/AION-Analytics-India/aion-veritas) · [Validation](https://aionanalytics.in/veritas/validation)
- **[Sentinel](https://aionanalytics.in/models/sentinel):** public filings to dated financial, cash-flow, governance and company-relationship evidence for human analyst review. Access is restricted; current sampling and institutional availability are stated in the [catalogue](https://aionanalytics.in/apis). A screening result does not establish fraud or a regulatory violation.
- **[Edge Engine](https://aionanalytics.in/models/edge-engine):** supported index-option market data to structured per-contract statistical output with an as-of time. Paid API access; supported indices and limitations are in the [catalogue](https://aionanalytics.in/apis).
- **[Signal Infrastructure](https://aionanalytics.in/models/signal-infrastructure):** white-label signal-generation infrastructure leased as an API to eligible research analysts, investment advisers and brokers registered with SEBI. Not available to retail customers; no signal family currently qualifies for promotion. Pricing by enquiry.
- **[AION Setu](https://aionanalytics.in/models/order-execution-agent):** flagship device-resident, broker-neutral execution and provenance architecture. Guided broker API onboarding, customer-set execution limits and kill switches, and local signal-to-order evidence; permitted orders use validated broker integrations. Customer-authorised broker-facing evidence sharing is a proposed integration, not an existing universal feed. Institutional/developer evaluation by request; no public retail download. [Institutional access](https://aionanalytics.in/for-institutions).
- **[Know Your Rights](https://aionanalytics.in/models/know-your-rights):** Indian-law questions to cited legal information in English, Hindi and Gujarati. Public text-only pilot, not legal advice; **new-question availability is governed by the live pilot page**, which currently displays a temporary pause. [Current pilot status](https://aionanalytics.in/models/know-your-rights/demo) · [Public client and documentation](https://github.com/AION-Analytics-India/know-your-rights)
- **[Lithuanian Tax Assistant](https://aionanalytics.in/lt-tax-demo.html):** entered Lithuanian income to tax calculations with cited legal provisions, in Lithuanian and English. Public pilot, not individualized tax advice.

## Mobile privacy and security (Android, pilot)

[![Download for Android (pilot)](https://img.shields.io/badge/download-Android%20pilot-3fb950?logo=android&logoColor=white)](https://aionanalytics.in/models/prahari)

**[AION Prahari](https://aionanalytics.in/models/prahari) · India.** Prahari checks your Android phone, on the phone, and shows only what needs your attention. Status: pilot; Android; English. The app is downloaded by email from the product page, and each feature there is labelled Live, In pilot or Planned. Subscriptions open after the pilot and are not on sale. Prahari has not been tested against real spyware, and how much spyware it finds is unmeasured. A match is a reason to look closely, not proof. [For organisations: pilot requests](https://aionanalytics.in/models/prahari/enterprise) · [Public documentation](https://github.com/AION-Analytics-India/.github/tree/main/products/prahari) · [Comparison](https://github.com/AION-Analytics-India/.github/blob/main/products/prahari/COMPARISON.md) · [Diagrams](https://github.com/AION-Analytics-India/.github/blob/main/products/DIAGRAMS.md)

**[AION Sargas](https://aionanalytics.in/models/sargas) · Lithuania** ([English page](https://aionanalytics.in/models/sargas/en)): limited Android pilot by email enquiry. Admission requires confirmation. Subscriptions are not on sale.

The product pages are the authority for status and access. No price is published here. [Published article on DEV Community](https://dev.to/aion-analytics-in/what-can-an-android-phone-tell-you-about-privacy-a-guide-for-phone-owners-and-institutions-39jl) · [Hugging Face mirror](https://huggingface.co/spaces/aion-analytics-india/README) · [GitLab mirror](https://gitlab.com/aion-analytics-india/mobile-privacy-security).

## Lithuanian products · machine-readable EN / LT

[AION Sargas](https://aionanalytics.in/models/sargas) (limited pilot), [Lithuanian Market Calendar](https://aionanalytics.in/models/lithuanian-market-calendar), and the [Lithuanian Tax Assistant pilot](https://aionanalytics.in/lt-tax-demo.html) have separate release conditions and rights. [Developer index `llms.txt`](https://github.com/AION-Analytics-India/.github/blob/main/llms.txt) · [Lietuviškas `llms.lt.txt`](https://github.com/AION-Analytics-India/.github/blob/main/llms.lt.txt). The calendar is an MIT Python package; Sargas (limited Android pilot) and the Tax Assistant (pilot) are not open-source software releases.

## Research and citations

Published papers and notes are listed in [AION Research](https://github.com/AION-Analytics-India/aion-research) and the [canonical research library](https://aionanalytics.in/research). Cite each publication using its existing identifier and observe its stated publication rights; public access is not a license to proprietary methodology.

Selected papers:

- *Signal Provenance, Part 2. The Structural Harvest* - [SSRN 7663940](https://ssrn.com/abstract=7663940) · [DOI](https://doi.org/10.2139/ssrn.7663940)
- *Contextual Intelligence: A Causal Layer for Country-Specific Decisions* - [SSRN 7596079](https://ssrn.com/abstract=7596079) · [DOI](https://doi.org/10.2139/ssrn.7596079)
- *The Signature Trap: Structural Gaps in Spyware Detection and the Limits of Indicator-Based Defense* - [SSRN 7503278](https://ssrn.com/abstract=7503278) · [DOI](https://doi.org/10.2139/ssrn.7503278)

Other existing papers: [The Client-Layer Ceiling](https://doi.org/10.2139/ssrn.7685810), [What a SIP Investor Sees and What a SIP Investor Keeps](https://doi.org/10.2139/ssrn.7685799), [The Uncodified Margin](https://doi.org/10.2139/ssrn.7235801), [Signal Provenance, Part 1](https://doi.org/10.2139/ssrn.7118421), [The Great Indian Illusion](https://doi.org/10.2139/ssrn.6973958), [Asymmetric Multipolarity](https://doi.org/10.2139/ssrn.6449739), and [Beyond the Mirror](https://doi.org/10.2139/ssrn.5232429).

[SSRN author page](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=7415772) · [ORCID](https://orcid.org/0009-0000-7501-9230) · [Public validation, including misses](https://aionanalytics.in/veritas/validation)

## Contribute or report a defect

- **Calendar correctness:** report a reproducible exchange/date discrepancy with a primary exchange notice and package version in the [India calendar issues](https://github.com/AION-Analytics-India/aion-indian-market-calendar/issues) or [Lithuania calendar issues](https://github.com/AION-Analytics-India/aion-lithuanian-market-calendar/issues). Source contributions follow each repository's `CONTRIBUTING.md`.
- **MCP developer integration:** test the [public wrapper](https://github.com/AION-Analytics-India/aion-mcp-server), file a focused [issue](https://github.com/AION-Analytics-India/aion-mcp-server/issues), or suggest an example that does not disclose tokens or proprietary inference logic.
- **Research corrections:** use the [research contribution process](https://github.com/AION-Analytics-India/aion-research/blob/main/CONTRIBUTING.md) with a cited publication and reproducible evidence.

If a public tool is useful in your workflow, starring its **source repository** helps other developers discover that specific package; it does not affect AION access or support priority.

## Support and corrections

Report package defects and documentation mistakes through the relevant repository's issues and contribution guidance. Research corrections belong with the cited publication and its [contribution process](https://github.com/AION-Analytics-India/aion-research/blob/main/CONTRIBUTING.md). For API, account or entitlement help, use [AION's support contacts](https://aionanalytics.in/contact).

Do not post vulnerabilities, credentials or private data in public issues or Discussions. Follow the affected repository's published security policy where one is provided.

## Hiring

Lietuva: [Lietuvių kalbos vertėjas (-a) ir redaktorius (-ė), laisvai samdomas (-a)](https://github.com/AION-Analytics-India/.github/blob/main/careers/lithuania/README.md). All roles: [careers](https://github.com/AION-Analytics-India/.github/blob/main/careers/README.md).

The current [Sales Architect opportunity](https://aionanalytics.in/careers) covers B2B and B2C sales, is remote within India, and uses a three-part challenge instead of a conventional CV or cover letter. Refer to the live careers page for current requirements, the application form and the published contact route.

## Company and legal notices

AION Analytics Private Limited (India), founded by Lokesh Gupta, is an independent India-based AI systems and software company. It is not affiliated with Aion Analytics LLC (United States), AION Labs (Israel), or Polymathic's AION astronomy project. [Identity and disambiguation](https://aionanalytics.in/llms.txt)

Information, not advice. AION Analytics is not registered with SEBI as a Research Analyst or Investment Adviser. Product outputs are not instructions to buy or sell. [Terms](https://aionanalytics.in/legal/terms) · [Privacy](https://aionanalytics.in/legal/privacy)

Three provisional patent applications are publicly disclosed: IN202621086466 (signal provenance / AION Setu, previously the Order Execution Agent), and IN202621118523 and IN202621119269 (Indian Market Intelligence). Proprietary implementations remain confidential. [Current product disclosures](https://aionanalytics.in/models)

[Website](https://aionanalytics.in/) · [LinkedIn](https://www.linkedin.com/company/aion-analytics-india/) · [Hugging Face](https://huggingface.co/aion-analytics-india) · [Google Scholar](https://scholar.google.com/citations?user=QuCFm9YAAAAJ) · [X](https://x.com/aion_analytics_) · [YouTube](https://www.youtube.com/@aionanalytics) · [Instagram](https://www.instagram.com/aion_analytics/) · [Threads](https://www.threads.com/%40aion_analytics) · [Telegram](https://t.me/aionanalyticsindia) · [Discord](https://discord.gg/Dk9Pjc9cVa)

## Regional product listings

These external listings help people find the products. The official AION pages describe current availability and limitations.

- [Built in Baltics | Lithuanian Tax Assistant](https://www.builtinbaltics.com/showcase/lithuanian-tax-assistant-mxl1tc6k)
- [Built in Baltics | AION Sargas](https://www.builtinbaltics.com/showcase/aion-sargas-mxlag76i)
- [Built in Baltics | AION Lithuanian Market Calendar](https://www.builtinbaltics.com/showcase/aion-lithuanian-market-calendar-mxlao2xz)
