# Reading note — Congress and open-weight AI: House joint report, TRACE Act and related bills (Nov–Dec 2026)

**Sources:** a user-supplied research synthesis, "Open-Source vs Open-Weight AI Models" (rev. 1, 16 December 2026; **Tier 3**, secondary); House Homeland Security Committee announcement of the joint inquiry, 29 April 2026 (**Tier 1**, committee page, via search extract); press coverage of the 20 November 2026 joint report (The Record, others; Tier 3) and of the TRACE Act (The New Stack, Crypto Briefing, others; Tier 3). **Not read:** the joint report itself, the introduced text of H.R. 11301, the other bills. See the [sibling case study](https://github.com/felipelago17/Sanctions-and-Export-Controls-AI-and-Oil) for the export-control analysis and verification.

**Not legal advice.** None of the bills below has become law.

---

## What is reported

| Instrument | Status | Detail (as reported) | Tier |
|---|---|---|---|
| Joint report "Beijing's AI Playbook" (House Homeland Security Committee and Select Committee on the CCP) | Issued 20 Nov 2026 | Inquiry opened 29 April 2026; about 50 pages, 12 recommendations: keep PRC-developed open-weight models out of federal systems, federal contract work and high-risk critical infrastructure, build a national U.S. open-weight initiative, provenance standards, AI bill of materials | 1 (inquiry), 3 (report content) |
| TRACE Act, H.R. 11301 | Introduced 9 Dec 2026; bipartisan sponsors, one the Select Committee chair | Know-your-customer duties for platforms such as Hugging Face and GitHub on uploads and downloads of covered foreign models and tools; Commerce sets thresholds; per-transfer records including IP address | 3; read the text |
| SAFE AI Act | Discussion draft around 2 Dec 2026, not introduced | Pre-release safety evaluations for models trained with at least 10^26 operations | 3 |
| Open-Source AI Leadership Act, H.R. 10152 | Introduced around early Sept 2026 | Commerce to identify barriers to adopting U.S. open-weight models and compile adoption data against Chinese models; no ban | 3 |
| Cloud Security Act | Introduced June 2026 by the same two sponsors as the TRACE Act | Cloud-access measures (as described in press) | 3 |
| Items in the synthesis not verified | S. 5105 / H.R. 9914; China FIREWALL Act | Reported by secondary sites | 3, unverified |

Aggregation by committee and party only; no per-member positions or funding relationships are recorded here.

## Assessment against the repository's framework

1. **Linkage grade: `proximity-only`** between the House inquiry and any administrative action on open-weight models. No agency action implementing the report's recommendations was found; the TRACE Act is a pending bill, so `statutory-mandate` does not apply.
2. **No inference of causation is drawn.** Temporal proximity alone is never sufficient. The report and the bills share a committee and sponsors, which shows common origin, not effect on executive policy.
3. **Pattern across the instruments:** none tries to un-publish weights; they address procurement, critical-infrastructure use, platform identification, safety testing and government data collection. This matches the export-control analysis that item-based controls on published weights are limited.
4. **Link to compute controls:** the remote-access measures in the [BIS remote access note](bis-remote-access-ifr-and-rasa.md) operate on compute, while these bills operate on adoption and access to weights.
5. **Limits:** secondary sources; bill text not read; penalties and the definition of a Chinese model unclear in the coverage.

## What would change the assessment

| Development | Where to look | Effect |
|---|---|---|
| Committee markup or hearing on H.R. 11301 or the SAFE AI Act | congress.gov; committee sites | Verify text; add a grade only if enacted |
| Executive order, OMB or GSA procurement rule excluding PRC models | Federal Register | Could support `documented-request` if the agency cites the report |
| NDAA language on open-weight models | Conference text | Possible `statutory-mandate` |

## Tracker entries (candidate)

- `house-prc-open-weight-report`: report issued 20 Nov 2026; `proximity-only`; watch procurement action.
- `trace-act-h-r-11301`: pending; no grade; read bill text.
