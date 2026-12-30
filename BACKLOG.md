# BACKLOG.md — Wiki Improvement Queue

**CLAIM (2026-07-15, session 2z2oww, branch `claude/georgism-wiki-interlink-publish-2z2oww`):
the claim-lane enrichment wave — objection steelman "government will waste the rent"
(public-choice), lvt-reduces-sprawl 5th supporter, foldvary-reply-gochenour-caplan,
raley-citizens-dividend verify, T3 mechanical-debt batch (BC SVT rates + Sources
annotations). Does NOT touch the Slack lane (udw74p's).
UPDATE 2026-07-16: lane extended per Floyd — the GAFFNEY CORPUS (masongaffney.org, 190
files; hosting permission from the site's webmaster, Gaffney d. 2020). Triage ledger:
sources/gaffney-corpus-triage.md; tier-1 mirrored to sources/gaffney/ + OCR'd. BLOCKED
SUB-ITEM: Floyd's Notion priority list (app.notion.com/p/floydm/MAson-Gaffney-pages-…)
is a JS app; needs either the vault's Notion API key (Floyd's word required) or a paste
of the list. Cross-check tier-1 against it when available.**

## ⟳ RESUME HERE (updated 2026-07-15, session udw74p — post-deploy)

**CLAIM: the entire Slack-candidates lane (issue #24 waves + TIER-2 citation wave) is owned by
session udw74p on branch `claude/slack-research-triage-udw74p` — see LOOP.md "Claiming work".
Other sessions: pick a different BACKLOG lane or coordinate via a comment on the merge PR.**

**State:** branch `claude/slack-research-triage-udw74p`, all pushed through 26b4d67; lint 0
errors, 827 pages, 0 orphans; registry 1,098 rows, 0 dead links. Issue #24 CLOSED (waves
29-31: 25 research entries + universal-vs-targeted objection page). **Ghost DEPLOYED
2026-07-15** — full 827-page sync (25 created); key auto-resolves from renamed vaults via
scripts/_secrets.py (op item get fallback for the em-dash item name).

**Standing rules in force:** Floyd's UBI scope rule (EDITORIAL §0, 2026-07-15 — UBI only
with rent/commons tie); loop priority = enrich benefits/problems/objections lanes.

**Reconciliation pass (2026-07-18, T2 worker, BACKLOG.md-only):** audited every open item in
NOW/NEXT/GATED-PARKED (plus the addendum logs below them) against actual repo state — lint,
LOOPLOG, registry.csv, sources/verification-queue.md, sources/public-domain-texts.md. Roughly
two-thirds of open items were already done (files existed, ledgers reconciled, LOOPLOG recorded
completion weeks earlier) but left unchecked. Marked done/partial/refreshed below; this lane's
plan and claim are untouched. See the bottom of this file for the audit's own summary note.

**Next iteration plan (in order):**
1. TIER-2 citation wave continuation — remaining ~90 scope-relevant rows in
   `sources/slack-research-triage-2026-07-14.json` (tier=TIER2, Status still "Not scanned"),
   worked BY TARGET PAGE with the delta rule; flip cited rows to Referenced. Sub-batches
   done so far: SWF proposals, US LVT activity, Korea politics, NEF, Equal Right.
2. Parked research-entry candidates: NYC 1920s new-building tax exemption (primary sources
   needed — the morehousing post is navigation-tier); Fossum Petro-Canada (books/ page,
   needs text access); Hope-Limberg (only if a taxing-the-rich-vs-rents angle emerges).
3. Then fall through to the NOW lanes below (VERIFY burn-down; problems/benefits stub waves).
4. Ghost re-sync after each committed wave now that credentials work:
   chunked `xargs -a <filelist> python3 -u scripts/sync_to_ghost.py` (foreground shells only —
   background shells lack OP_SERVICE_ACCOUNT_TOKEN); or single files for small waves.


*Regenerated 2026-07-10 (branch `claude/georgism-wiki-campaign-h3n8qd`). The work queue for
the mission in EDITORIAL.md §0: the definitive, honest reference on Geoism and LVT.*

**Motions** (LOOP.md): `FIND` · `READ&MINE` · `SYNTHESIZE` · `VERIFY` · `EXPAND` — plus, per
the problems/benefits split (PLAN-problems-and-benefits.md, EDITORIAL §5b):
**`PROBLEM-BUILD`** (evidence-backed diagnosis pages) and **`BENEFIT-BUILD`** (evidence-backed
policy-effect pages). Tiers: T1 editor · T2 staff writers · T3 copy desk.

Task format, one per line — append follow-ups, never silently drop scope:
`- [ ] [MOTION] tier:T1|T2|T3 status:todo|in-progress|blocked|done — description`

**Ground truth, always fresher than this file:** `sources/verification-queue.md` (regenerate
with `python3 scripts/verification_queue.py`) for VERIFY work; `scripts/lint_wiki.py`
COVERAGE block for evidence gauges; `sources/hermes-workorder.md` for Hermes's lane.

**Standing rules live in LOOP.md/EDITORIAL.md, not here**: lint green before commit, debt
ratchet, campsite rule (≥5 fixes/shift), delta rule, evidence ordering, accept bar + stub
quota, registry edit ⇒ committed dated export, commit+push per shift. Loop ends at
commit+push+preview — publishing is Floyd's process.

---

**RECONCILED 2026-07-18 (session 2z2oww, branch claude/georgism-wiki-interlink-publish-2z2oww):
~14 waves this session (LOOPLOG "WoN Book II + Book IV deepen-scan" through "Gaffney tier-2
land-theory batch"), 855→867 pages, lint 0 errors throughout. Headline outcomes: the
WS-TECH-RENTS lane (a-d discovery + gated instrument-comparison synthesis) is fully COMPLETE;
Gaffney corpus work landed C9 "Land as a Distinctive Factor of Production" (rewritten),
D1 "Rising Inequality and Falling Property Tax Rates" (new page), and the Alaska 1977 Part II
appendices (155pp OCR'd, VERIFY resolved with independent econometric corroboration of the
bonus-bidding-undercaptures-rent case); the Doucet Ch. 21 capitalization cluster finished 5/5
de-referenced to primary text; the stub-queue leftovers wave closed out 3 named stale
"todo" stubs that already existed and backfilled 3 real gaps instead (henry-george-jr,
bc-assessment-authority, parliament-act-1911); a T3 mechanical-debt batch annotated 23 Sources
and expanded 4 thin articles. This pass also caught and corrected several stale BACKLOG notes
below (checked off, corrected, or tightened in place) — see the dated annotations throughout
NOW/NEXT. Below reflects true state as of this reconciliation; treat anything not re-dated
2026-07-18 as carried forward unchanged from its last verification.**

## NOW (in flight today, 2026-07-10)

- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-12) — Samantela & Maquiling (2024), "Examining Institutional Challenges of Land Value Capture: The Case of Implementing Land-based Taxes in the Philippines" (DOI 10.22004/ag.econ.340794): full text PDF at ageconsearch.umn.edu/record/340794/files/JHES_2_1_7.pdf not retrievable (blocked/202); abstract used on concepts/betterment-levy.md and concepts/land-value-capture.md. With the text, and Senate Bill 1824 (Land Value Capture Act, 19th Congress; ldr.senate.gov.ph blocked) and RA 12001 (2024) real property valuation reform, a places/philippines.md hub becomes viable alongside the Baybay mass-appraisal page. Also check whether the KKK51 seminar report (aisf.or.jp/sgrareport/) publishes Sarmiento's Muntinlupa paper.
- [ ] [LEAD] tier:T1 status:open (2026-10-12) — Australian betterment levies absent from concepts/betterment-levy.md: New South Wales' Land Development Contribution (1970–73) and the ACT's 1971 betterment charge, both described in Phil Day's essay (Tier 2) but needing Tier 1 anchors — the NSW Land Development Contribution Management Act 1970 and its repeal, the NSW Parliamentary Library's 'Land Tax: An Update' (Smith 2005; 403 from this network), and Else-Mitchell's Commonwealth Commission of Inquiry into Land Tenures First Report (AGPS 1973) and *Legacies of the Nineteenth Century Land Reformers* (UQP 1974), both print. Also the Brisbane 1987–89 Committee of Inquiry into Valuation and Rating report.
- [ ] [LEAD] tier:T1 status:open (2026-10-16) — Parcel-size scaling of land value: Thorsnes & McMillen (1998), JREFE 17(3), DOI 10.1023/A:1007772223239 (abstract only; Springer and SSRN blocked; a later survey, Guntermann et al. JRER 2015, reports the value–size function concave with no small-parcel discount) and Albouy & Shin, Philadelphia Fed WP 22-38, on per-square-foot land values by parcel size. With either full text, one paragraph on concepts/mass-appraisal-methods.md on size adjustment in land schedules. Also: Cashmore's October 2026 Harrison interview (Land Cycle Investor) is paywalled; Harrison's 'final book', if named, could update people/fred-harrison.md once a public source exists (Tier 2 ruling applies).
- [ ] [LEAD] tier:T1 status:open (2026-10-16) — Ireland's Derelict Property Tax and Residential Zoned Land Tax: the Budget 2027 Tax Policy Changes PDF (assets.gov.ie/static/documents/c6792805/Budget_2027_Tax_Policy_Changes_v2.pdf) returned 403 on every route, so the DPT's self-assessed-value basis, town-size phase-in (4,000+ population from 2027, 2,000+ from 2028) and 23 June 2028 first deadline rest only on KPMG/Arthur Cox summaries and are not on the wiki. Read the Finance Bill 2026 text or the Department PDF, then extend the dereliction section on places/ireland.md. Part 2 of the Sherry & O'Connor essay (TheJournal.ie, 22 Oct 2026) will arrive via the scanner. Separate gap: the Residential Zoned Land Tax (3% of market value on serviced zoned land, Finance Act 2021; first liability 2025) has no wiki coverage although it is Ireland's closest instrument to a land value tax — primaries at revenue.ie and the Finance Act; one section on places/ireland.md and a See Also from concepts/land-value-tax.md or concepts/split-rate-taxation.md.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-17) — Samsura, "Land Triadic Nexus: a conceptual framework for land governance through the strategic adaptive alignment of land use, rights, and values" (Land Use Policy, Jan 2027, DOI 10.1016/j.landusepol.2026.108346): open access (CC BY per Crossref) but the sole copy is the ScienceDirect PDF (pii S0264837726004308), blocked by a Cloudflare challenge on every route; no repository or preprint copy; abstract only via OpenAlex. Once the text is read: if the 'land as a shared trust' foundation or the value-capture passages (the references cite Alterman 2012 and Samsura 2012) are substantive, one paragraph on concepts/land-as-commons.md after the sentence ending "George asks who is entitled to the rent they generate", a See Also on research/rahmawati-indonesia-land-banking-housing.md, and possibly a Haven-Stad sentence on places/netherlands.md. A conceptual paper with no findings; no research page.
- [ ] [FIND-FULLTEXT] tier:T1 status:open (2026-10-18) — Ananya Roy, "The Fiction of Property," Current History 125(875): 28–29 (Nov 2026), DOI 10.1525/curh.2026.125.875.28: UC Press Cloudflare-blocked on every route, no repository copy; abstract only. A two-page essay with no references, so only worth a sentence if its Los Angeles luxury-vacancy passage names a dataset or count; candidate homes concepts/speculative-vacancy.md (Limits and Caveats), concepts/rentier.md (modern rentier-capitalism section), concepts/property-owning-democracy.md. Obtain the PDF by hand.
- [ ] [LEAD] tier:T1 status:open (2026-10-18) — Royalty versus rent-tax instruments for petroleum: concepts/resource-rents.md lacks a paragraph on why a fixed royalty and a profit-based tax split rent differently as costs rise; the Tier 1 anchors are IMF (2012), *Fiscal Regimes for Extractive Industries: Design and Implementation* (DOI 10.5089/9781498340069.007) and Tordo (2007), World Bank Working Paper 123, *Fiscal Systems for Hydrocarbons*. The UK's 78% headline rate from 1 Nov 2024 (Ring Fence Corporation Tax 30% + Supplementary Charge 10% + Energy Profits Levy 38%, EPL to end 31 Mar 2030) is confirmed only for the 30% against GOV.UK; verify SC and EPL on HMRC before use, then one sentence on places/norway.md Caveats that the UK matches Norway's headline rate with different deduction rules.
- [ ] [VERIFY] tier:T1 status:open (2026-10-19; narrowed 2026-10-22) — Vancouver 2026 election: the City declared results official on 21 Oct 2026 (noted on places/vancouver.md), but the Declaration of Official Results PDF (vancouver.ca/files/cov/2026-election-declaration-of-official-results.pdf) and the results news pages are Cloudflare-blocked from this network. Seat counts (Greens 4 / COPE 4 / OneCity 1 / ABC 1; Fry mayor) still rest on Canadian Press and The Tyee. Read the PDF when reachable, confirm the counts, and cite it. Then watch for whether the new council acts on COPE's land-value or Empty Homes Tax planks.
- [ ] [LEAD] tier:T1 status:open (2026-10-22) — November 2026 property-tax ballot measures: after the 3 Nov vote, consider a NEW events/2026-property-tax-revolt-wave.md with outcomes for Florida Amendment 3 (primaries: Florida EDR financial impact statement, Division of Elections results), North Carolina's levy-limit amendment (legislative text, NCSBE results) and Wyoming Initiative 1 (SoS results; places/wyoming.md already has the SoS ballot language), plus Ballotpedia's roster of 13 measures in 7 states cited on places/wyoming.md. Until then the Lincoln explainer sits on events/proposition-13.md. Also: DC B26-0777 record closes 30 Oct 2026; watch LIMS for a committee report or fiscal impact statement and for the LIMS hearing record (witness list, testimony PDFs), which returned 401 via the API.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-23) — Dai & Felsenstein (2026), "Short and long-run effects of inter-governmental redistribution of property tax on housing supply," Papers in Regional Science 105(2): 100138, DOI 10.1016/j.pirs.2026.100138, CC BY 4.0 at ScienceDirect pii S1056819026000047: Cloudflare blocks every route from this network; abstract only (PSM-DID plus spatial cointegration; equalising property-tax revenue across local governments raises residential construction; simulated transfers to peripheral municipalities raise housing starts and cut non-residential starts; no magnitudes). References point to Israel's area-based arnona. Once read: NEW research/dai-felsenstein-property-tax-redistribution-housing-supply.md on fiscal-zoning and the non-residential bias of local property taxes, cross-linked from concepts/tiebout-model.md, research/hamilton-benefit-tax.md, research/zodrow-three-views.md, research/lyytikainen-finland-three-rate.md; not LVT evidence.
- [ ] [LEAD] tier:T1 status:open (2026-10-28) — Kelowna, BC: councillors Davis Kyle and Brady Rogers (elected 17 Oct 2026) campaigned on split-rate / land-value tax shifts; council sworn in 2 Nov, first regular meeting 9 Nov 2026. Watch kelowna.ca agendas and UBCM resolutions for a motion on the rating base or a provincial-permission request; if one passes, consider people/davis-kyle.md and a Kelowna section on places/british-columbia.md. kelowna.ca is Cloudflare-blocked to curl; r.jina.ai reached the results release.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-29) — Oded Hochman (1981), "Land rents, optimal taxation and local fiscal independence in an economy with local public goods," Journal of Public Economics 15(1): 59–85, DOI 10.1016/0047-2727(81)90053-0: no abstract in any open index and the text is paywalled. Read the abstract or paper through a library, then add one sentence to concepts/henry-george-theorem.md Origin placing Hochman among the early formalisations (its reference list cites Flatters–Henderson–Mieszkowski 1974 and Stiglitz 1977, not Arnott–Stiglitz 1979). Also: Washington Post Editorial Board, "Property tax rage is justified. These ballot measures are not." (29 Oct 2026) is subscriber-only; if its text is supplied, one attributed sentence on events/proposition-13.md 2026 Revolt Wave.
- [ ] [LEAD] tier:T1 status:open (2026-10-31) — Technofeudalism critique corpus: Jeremy Gilbert (2024), Yan (2024) and Chuan (2026), cited by Garrod 2026 as rent-has-not-overtaken-profit critiques, were reachable only as abstracts; Nicholas Gane (2024, *Journal of Classical Sociology*) full text returns 403 from SAGE. If any becomes open (author repository, OA mirror by the publisher), strengthen the "2026 Special-Issue Exchange" section of concepts/technofeudalism.md with full-text quotations.
- [x] [LEAD] tier:T1 status:done (2026-11-04; unofficial returns carried on both pages) — After 3 November 2026: record outcomes of Oklahoma SQ 847 and the other eleven property-tax measures on events/proposition-13.md and places/wyoming.md; the Iowa SF 2472 levy limit takes effect for FY 2027-28, so its first certified budgets (spring 2027) will show whether the 102 per cent formula binds.
- [ ] [LEAD] tier:T1 status:open (2026-11-01) — Prop 13 "Legacy and Spread" section could cite Tier 1 Lincoln Institute work instead of secondary summaries: Bethany Paquin, "Chronicle of the 172-Year History of State-Imposed Property Tax Limitations" (Lincoln, Oct 2024) and Langley & Youngman, *Property Tax Relief for Homeowners* (Lincoln, 2021), both cited by NACo's 2026 report (endnote v). Open PDFs on lincolninst.edu; not fetched this pass.
- [x] [LEAD] tier:T1 status:done (2026-11-01) — places/wyoming.md: NACo lists Wyoming among ten states that changed assessments 2020–26 and names a senior homestead exemption (HB 3 / HB 45) and SF 49; verify against the Wyoming Legislature's enrolled acts (wyoleg.gov) before adding a sentence on the pre-Initiative 1 relief record. RESOLVED 2026-12-23: enrolled acts read; NACo "SF 49" is SF 69.
- [ ] [LEAD] tier:T2 status:open (2026-11-02) — "Georgist Party of Britain" (georgistparty.uk): no Electoral Commission registration under that name as of 2026-11-02; the nearest registered entity is PP1912 "Shared Ground" (formerly Young People's Party, registered 5 June 2012, last name change authorised 31 Oct 2025). Re-check the register in 2027; an organizations/ page is warranted only with a registration record or independent coverage as the anchor.
- [ ] [VERIFY] tier:T1 status:open (2026-11-04; 2026-12-22 — Georgia and Louisiana now official and Tennessee from a secondary copy of the certified count; Georgia Amendment 1 corrected from 67.76 to 53.85 per cent; only Florida, Oklahoma and an official Tennessee file remain; narrowed 2026-12-21 — Wyoming and North Carolina now certified on both pages from the Wyoming Secretary of State canvass and the NCSBE results file; Florida, Oklahoma, Tennessee, Georgia and Louisiana still unofficial: state sites 403 or JavaScript-only, Ballotpedia not readable by fetch. Also check source 26's Georgia Amendment 1 figure, 67.76 per cent, against the certified count — MultiState's uncertified tally shows 53.8 per cent) — Replace the unofficial 3 November 2026 returns on events/proposition-13.md (source 26) and places/wyoming.md (source 4) with certified results once the canvasses conclude: Florida Elections Canvassing Commission (mid-November), Oklahoma State Election Board (about 10 November), Wyoming State Canvassing Board (about 11 November), North Carolina State Board of Elections (late November). Oklahoma's results site returns 403 to curl; use the Election Board's PDF summaries or Ballotpedia's certified update. Retried 2026-12-23: no official Florida, Oklahoma or Tennessee file readable.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-04) — Edward A. Zelinsky, "Why New York's Pied-à-Terre Tax Is Unconstitutional," Tax Notes State 122:29 (5 Oct 2026) / SSRN 7590398: only the abstract and opening are open (SSRN and the Cardozo repository search both refuse ordinary requests). If an open copy appears (Cardozo LARC faculty deposit, author page), read it and expand the sentence on events/nyc-pied-a-terre-tax.md with his actual grounds and page locators. Same page: check the Ozzi order, the Hom stay and the October complaints on nycourts.gov/eCourts and replace the press citations (sources 6–7) with the court records; record the outcome of the Ross/Wynn and Mastro suits.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-05) — Desen Lin, "Beyond Property Values: Vacant Lot Greening and Property Tax Delinquency," SSRN 7647038 (Oct 2026, 73 pp): SSRN refuses ordinary requests and no open copy exists. If one appears (author page, CSUF repository, Lincoln Institute), read it for the delinquency-resolution estimates and extend the Philadelphia sentence on concepts/land-speculation.md.
- [ ] [LEAD] tier:T1 status:open (2026-11-05) — Lin's open Lincoln WP26DL1 (April 2026, saved full text) would support a short research/ page on vacant-lot greening and carrying costs in Philadelphia (LandCare; 4.6% price effect within 1,000 ft; concentration effects of ~12.5% for 8–20 greened lots; cost ~$1,500 plus ~$300/yr per lot) with inbound links from land-speculation, speculative-vacancy and pennsylvania; the Branas et al. 2016 firearm-violence study it cites is open on PNAS.
- [ ] [LEAD] tier:T1 status:open (2026-11-05) — Kiviaho (2026), "Planning for shrinkage through municipal real estate management," European Planning Studies, doi:10.1080/09654313.2026.2722269 (CC BY; Helsinki portal PDF refused the ordinary request): municipal demolition and property transactions in shrinking Finnish municipalities; low Georgist yield, possibly one sentence on concepts/land-banking.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-07) — Hannah J. Dawson, "Rentierism and Class Differentiation in an Informal Johannesburg Settlement," Development and Change 57(4) (CC BY-NC-ND): Wiley refuses ordinary requests and pure.uj.ac.za holds no PDF. When the body is open (Wiley OA HTML, author deposit), expand the Zandspruit paragraph on concepts/rentier.md with rents, tenure shares and the fieldwork span, and consider a sentence on places/south-africa.md.
- [ ] [LEAD] tier:T1 status:open (2026-11-07) — Related Philadelphia Fed paper not on the wiki: Baker (2025), WP 25-41 (property-tax or reassessment topic per the Ding–Hou–Zhang citations); read and pair with research/ding-hou-zhang-philadelphia-property-tax-incidence.md if it bears on incidence.
- [ ] [LEAD] tier:T2 status:open (2026-11-07) — Tony Vickers (Lib Dem Voice, 6 Nov 2026) cites an HM Treasury "Marginal Cost of Public Funds review" (30p per pound; SDLT 12% deadweight). No such document found on gov.uk; Green Book 2026 para 6.44 and the 2026 Discount Rate Review annexes (s5.6) and HMT response (para 2.14) discuss MCPF without figures. If the review surfaces, the deadweight-loss page can carry the official figures; otherwise the op-ed's numbers stay uncited.
- [ ] [LEAD] tier:T1 status:open (2026-11-08) — Korea's 1989 "public concept of land ownership" measures (Act on Ceiling on Residential Land Ownership; Land Excess Profit Tax Act, struck down 1994, repealed 1998; Development Gain Restitution Act, still in force, amended 2023) have no page of their own; the World Bank report's Annex 6 and Korean legal sources would support an events/ or concepts/ page linked from south-korea, land-value-capture and world-bank-korea-land-property-valuation. Also: Hong & Hwang (2024) on CREHT rate rises and asset inequality, cited by the report, is unread.
- [ ] [LEAD] tier:T1 status:open (2026-11-09) — Sindh Property Revenues Enhancement Program (World Bank P517498, approved 30 Oct 2026): the first Independent Verification Agent assessment (expected after FY2027/28) will give the first measured compliance figure against the 12 per cent proxy baseline; update places/pakistan.md then. Also reconcile the devolution date: the 2026 diagnostic's p.14 ("September 2024") against the Program Paper's September 2021 notification and FY2024/25 start.
- [ ] [LEAD] tier:T1 status:open (2026-11-09) — Jensen, Kumar & Poensgen (NBER 36002): the appendix tables and the AEA registry's pre-analysis plan (restricted) were not read; if the paper is published in a journal, re-grade the research page to A-claim and check whether the registry's second experiment (taxpayer–collector pairings) appears.
- [ ] [LEAD] tier:T1 status:open (2026-11-10) — Buffalo, New York: a February 2023 Common Council resolution to study land value taxation and a PPG count of about 15,300 vacant lots (Magavern 2025) are reported in a student brief; read the Council record and the PPG report directly before carrying either. Would belong on a places/new-york-state.md page (none exists; New York's 2026 Section 119-r renewal sits on events/2026-state-lvt-enablement-wave.md).
- [ ] [LEAD] tier:T2 status:open (2026-11-10) — Minnesota: Saint Paul Midway LVT-district proposal (Streets.mn, Nov 2026) says land value tax is not currently allowed under state law; if an enabling bill is introduced in the 2027 session, a places/minnesota.md page becomes warranted, anchored on the bill text rather than the explainer.
- [x] [VERIFY] tier:T1 status:done (2026-12-21; lincolninst.edu history page read: Lincoln Foundation 1946, Institute 1974 — frontmatter now 1974, body dated both; the 1947 in this lead is not what the Institute's page says) — organizations/lincoln-institute.md frontmatter says founded 1946; the Institute's own history dates the Lincoln Foundation to 1947 and the Lincoln Institute of Land Policy to 1974 (Davis 2014 says 1946). Check lincolninst.edu's history page and correct the frontmatter and any body text.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-11) — Jürgen Beyer, "The Rise of Digital Monopolies: A Historical-Institutionalist Perspective," Digital Society 5(3): 56 (2026), doi:10.1007/s44206-026-00298-8, CC BY 4.0: Springer serves only a client-challenge page to ordinary requests. If an open copy appears (PMC, a Hamburg repository, the DFG's OA mirror), read it for any rent or extraction argument before deciding whether concepts/data-rents.md gains a paragraph on the historical-institutionalist account of platform concentration.
- [ ] [SOURCE-BLOCKED] tier:T2 status:open (2026-11-13) — Cathal Leslie (Prosper Australia), AFR op-ed of 9 Nov 2026 proposing a 60% CGT discount, taxing gains at death (Keating's 1980s plan) and a land tax: paywalled beyond two paragraphs, no open copy. If Prosper republishes the text, read it for the land-tax design and any Treasury or PBO figures; a one-sentence origin-only mention on organizations/prosper-australia.md would then be warranted.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-13) — McMillen (1996), "One Hundred Fifty Years of Land Values in Chicago," JUE 40(1): paywalled; only the abstract is carried on research/hoyt-chicago-land-values.md. If an open copy appears (author page, RePEc working-paper version), read it for the data sources (Hoyt, Olcott) and any cycle content and consider a research page.
- [ ] [LEAD] tier:T1 status:open (2026-11-13) — Coleman & Grimes (2009), Motu WP 09-14, Fiscal, Distributional and Efficiency Impacts of Land and Property Taxes (open PDF, saved): a New Zealand scenario study of a national land tax with household-incidence regressions; would support a research/ page linked from new-zealand, gemmell-grimes-skidmore-nz and the Wellington review page.
- [ ] [LEAD] tier:T1 status:open (2026-11-13; 2026-12-22 — council hub account of the 10 Dec in-principle decisions now cited; still open: committee minutes and vote counts, final decision May 2027) — Wellington rating review: consultation closes 15 Nov 2026, council decision in December; update events/2026-wellington-rating-policies-review.md with the resolution and vote from the council's own record (wellington.govt.nz/news returns 403 to curl; use the meetings portal or Te Taurapa minutes).
- [ ] [LEAD] tier:T3 status:open (2026-11-13) — Bage & Wilson, "Pinning the Wage to Scarcity and Technology" (SSRN 7226858; authors' repo github.com/wilsoniumite/labor): revisit only if peer-reviewed (an Economic Modelling version is mentioned in the repo). The durables-vs-shelter deflated wage divergence (about 4.8× over 1964–2024) reproduces from BLS series and could be cited to the data on a wages-and-rent page if one is written.
- [x] [VERIFY] tier:T1 status:done (2026-11-27) — New Zealand general election, 7 Nov 2026: places/new-zealand.md carries RNZ's relay of the preliminary count (TOP 144,298 votes, 6.0%, 7 seats of 131). Replace with the Electoral Commission's official results once declared (expected 27 Nov 2026); electionresults.govt.nz and elections.nz refuse ordinary requests, so use the Commission's published PDF or a relay that quotes it. Also decide whether to rename the party "Opportunity" per its November 2025 rebrand. DONE 2026-11-27: official results carried from RNZ's relay (seats, 130-seat Parliament, 65–65 split); the Commission's site still refuses ordinary requests, so TOP's final party-vote count and percentage remain the preliminary figures — residual LEAD below.
- [x] [LEAD] tier:T1 status:done (2026-12-22 official 175,093 / 6.1% and both recounts on the page; government formation still open, re-check in January) — New Zealand 2026 official results: the Opportunity Party's final party-vote count and percentage (electionresults.govt.nz 403; try elections.nz's results release or a later RNZ table once) to replace the preliminary 144,298 / 6.0 per cent on places/new-zealand.md; also record any recount outcome and the government-formation result when known.
- [ ] [LEAD] tier:T1 status:open (2026-11-14) — Reuven Avi-Yonah (2023), "Antitrust and the Corporate Tax, 1908–1928," cited by Jarsulic (PERI WP 642) for the view that rent taxes are an antitrust tool; a Tier 1 legal scholar's history that would support a paragraph on concepts/economic-rent.md or the excess-profits-tax page if openly available (SSRN refuses; check the Michigan Law repository).
- [ ] [LEAD] tier:T2 status:open (2026-11-14) — Hoskins (PPI, Nov 2026) asserts that by 1895 the graduated land tax was three-quarters of New Zealand's direct-tax revenue, that 90% of councils rated on land value by 1982 and that ratepayer polls on the rating base were abolished in 1988; the first cites Te Ara (403 to curl), the others an advocate site. Check against McCluskey, Grimes & Timmins (2002) and Te Ara before adding any to places/new-zealand.md's history section.
- [ ] [LEAD] tier:T1 status:open (2026-11-15) — Circuit breakers: the Lincoln Institute's live Significant Features database (JavaScript query tool) holds the current state-by-state circuit-breaker parameters; when a static export or the Institute's next summary table is published, update the counts on concepts/property-tax-circuit-breaker.md (33+DC in 2008; 30+DC in 2018; ITEP's 29+DC in 2025). Michigan Treasury's homestead-credit page returns 403 to curl; Michigan's 3.2% threshold is carried from Lincoln's table.
- [ ] [LEAD] tier:T1 status:open (2026-11-15) — Haveman & Sexton (2008), Property Tax Assessment Limits: Lessons from Thirty Years of Experience (Lincoln Institute Policy Focus Report), is the standard critique of assessment caps and is cited on the circuit-breaker page only through Kenyon–Langley–Paquin 2010; the report is openly served by Lincoln and would support a research/ page linked from proposition-13, wyoming and kentucky.
- [ ] [LEAD] tier:T1 status:open (2026-11-17) — New Jersey A5386 (222nd Legislature; transit financing-mechanisms study incl. value capture): committee referral, any Senate companion, fiscal estimate and later action are unverified because njleg.gov's status pages are script-rendered; check the Legislature's PDF bill-history or the OLS fiscal note and update events/2026-state-lvt-enablement-wave.md if it moves.
- [x] [VERIFY] tier:T1 status:done (2026-12-22 adopted 41 to 8 on 12 Nov per the Legistar record; narrowed 2026-12-21 — the Department of Finance's published 2026-27 rates are the amended Res. 726 figures, now on the page as source 9; the adoption date and vote are still unread, so "would set" stands) — NYC FY2027 amended tax-fixing resolution (Res. 726; 0.3 percent class-share limit; Class 1 rate 19.972): adoption at the 12 Nov 2026 stated meeting is unverified (Legistar status pages not read; two searches found no record). After 1 Dec check Legistar or the Department of Finance's final FY2027 rates and change "would set" to the enacted wording on places/new-york-city.md.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-18) — Joan Youngman, "Property Taxation as a Revenue Source and a Land Policy Instrument," ch. 2 in *Taxing Real Estate (Ownership)*, EATLP International Tax Series (IBFD, 9 Nov 2026), DOI 10.59403/1rk51ve002: IBFD serves metadata only. If Lincoln Institute or the author posts an open version, it would support concepts/property-tax-vs-lvt-style pages and the walters value-capture page.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-18) — Nishihata, Kobayashi & Ishikawa, "Nudging automatic debit for property tax" (ITAX 2026, DOI 10.1007/s10797-026-10015-3): subscriber-only; the notes mention a RIETI discussion-paper seminar, so an open RIETI DP copy may exist. With sample sizes and arm designs it would support a research/ page; now cited at abstract level on research/jensen-kumar-poensgen-tax-education-ghana.md.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-19) — Martin Jacobson, "Opening the Commons: Community Land Trusts as a Strategy for Geoist Land Reform," *Basic Income Studies* (De Gruyter), 11 Nov 2026, DOI 10.1515/bis-2026-0002: degruyterbrill.com serves an empty script shell to an ordinary request. If an open copy appears (author page, PhilPapers, repository), read it for concepts/community-land-trust.md (Relation to Georgism) and objections/homevoters-will-block-lvt.md; a scholar's position, stated as such.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-19) — Australian Taxation Office, "Petroleum resource rent tax gap" (updated 28 Oct 2026): ato.gov.au returns 403 to ordinary requests. The ATO annual report (transparency.gov.au) carries the tax-gap tables; confirm the 2023–24 net PRRT gap (scanner relays 2.6%, about $40m) and add one sentence after the transparency-series sentence in "What the PRRT Raises" on research/australia-mining-royalties-prrt.md, keeping the design-not-evasion reading to what the Nassios page already sources.
- [ ] [VERIFY] tier:T1 status:open (2026-11-20) — Wielga/Prosper 2026 resource-capture inputs: check the Queensland coal royalty schedule (QRO) and 2022–23 to 2024–25 coal royalty actuals (Queensland Budget Paper No. 2) and the ATO Taxation Statistics 2023–24 fine-industry company tax for oil and gas and for coal and metal ores; if they hold, the royalties page's Queensland tier structure (now sourced to a C-grade business site) can be re-sourced to the QRO schedule, and the Queensland post-2022 production and employment figures could be stated in the wiki's own voice.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-22) — Jieming Zhu, "Social justice in spatial change: mechanisms of land rent dissipation and collective spatial governance in common urban communities in China's high-density metropolises," *Eurasian Geography and Economics*, online 19 Nov 2026, DOI 10.1080/15387216.2026.2764063: tandfonline.com serves a Cloudflare challenge and Crossref has no abstract. If an open copy or the publisher abstract becomes reachable, one attributed sentence on research/liu-zhu-china-scalar-rent-politics.md (a different paper that shares the rent-dissipation vocabulary) or a research/ page if the cases (Shipai, Guangzhou; two Shanghai clusters) carry figures.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-22) — David Schleicher, "The Great American Property Tax Freak Out," SSRN 7377158 (32 pp.): SSRN 403; abstract taken from Crossref. An open copy (Yale Law School repository or faculty page) would support a research/ page with the state-by-state account and the zoning and housing-cost mechanism; now cited at abstract level on events/proposition-13.md and objections/homevoters-will-block-lvt.md.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-23) — Asker, Collard-Wexler, De Cannière & De Loecker, "Beyond the First Best: Welfare and OPEC Market Power," NBER WP 36058: PDF 403. An author-hosted copy would give the price basis, end year and the marginal versus infra-marginal split for the figures now on organizations/opec.md, and could support de-stubbing that page.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-23) — Nathan, Perez-Truglia & Zentner, "Are Republicans and Democrats Different Taxpayers?" NBER WP 36055: PDF 403. Full text would give the direction of the 0.29-point gap, the sample and the designs; now one Nuances bullet on research/holz-perez-truglia-simon-zentner-ai-tax-appeals.md. Check whether the "Nathan et al. (2025)" mailed-guide experiment that page cites is the predecessor WP 27816.
- [ ] [LEAD] tier:T1 status:open (2026-11-24) — UN-Habitat / GLTN, *Valuation of Unregistered Lands: A Policy Guide* and the companion *Practice Manual* (c. 2021; IVSC-aligned): the wiki has nothing on valuing untitled or informally held land for taxation. gltn.net serves a Cloudflare challenge; try the unhabitat.org publications server once. If readable, a section on concepts/mass-appraisal-methods.md and a sentence on research/franzsen-mccluskey-property-tax-africa.md (which already notes informal tenure narrowing the base). A post-event outcome report from the 3 Dec 2026 GLTN webinar on inclusive land valuation and taxation may also surface; the announcement itself is not citable.
- [x] [VERIFY] tier:T1 status:done (2026-12-21; confirmed from Scranton's 2026 budget, File of the Council #102 of 2025: single millage from tax year 2026, reasons given are simplicity and comparability, not ITEP's "blowback"; pennsylvania.md and maryland.md updated. Open remainder: a current count of active Pennsylvania split-rate municipalities — Hughes's 16 is 2006, ITEP says 11 — and a dated note on concepts/split-rate-taxation.md) — Scranton's split-rate tax: ITEP's November 2026 brief states that Scranton, split-rate since 1913, "stopped using LVT in … 2025 … due to political blowback over new assessments" (Lackawanna County's countywide reassessment). The wiki still lists Scranton as an active and the largest Pennsylvania split-rate city (places/maryland.md, places/pennsylvania.md, places/harrisburg-pennsylvania.md). Confirm from the Scranton City Council ordinance or 2025 budget (scrantonpa.gov) or the Times-Tribune before changing the three pages; if true, the Pennsylvania page needs a dated end and the Pittsburgh page a parallel.
- [ ] [SOURCE-BLOCKED] tier:T3 status:open (2026-11-25) — Joe Collins, "Pricing the Value of Land: Ground Rent and the System of Housing Land Provision in Australia," Preprints.org, 18 Nov 2026, DOI 10.20944/preprints202611.1837.v1: preprints.org 403; Crossref abstract only. If an open PDF appears and the author's affiliation is established, one attributed sentence on concepts/ground-rent.md or concepts/mass-appraisal-methods.md on the critique of hedonic and mass-appraisal methods; the 19-fold 1990–2025 land-value figure would need its own primary (ABS national accounts).
- [ ] [LEAD] tier:T1 status:open (2026-11-26) — From Landscape 11 (CLE, 25 Nov 2026), events the wiki lacks with no Tier 1 primary yet: Alexandria, Virginia's draft 2027 state legislative agenda reportedly seeking split-rate authority (check the city council docket); Roanoke's November 2026 council election and the mayor's remarks on land value taxation (check council minutes); the Maryland Department of Planning's LVT study ordered by HB 78 (unpublished per the Landscape; check planning.maryland.gov); the 2026 New York budget bill number and signing date for the §119-r renewal (the consolidated statute now cited shows only the April 2027 sunset). One ordinary request per primary when attempted.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-11-28) — Teeramungcalanon & Rattanaprichavej, "Take It or Leave It: An Effect of the Property Tax Regulations Reform on Thailand Residential Real Estate Market," *Planning Malaysia* (27 Nov 2026), article 2459: the journal site answers an ordinary request with a cookie challenge. If a PDF becomes reachable (the journal is open access), a research/ page on the 2019 Land and Building Tax's effect on vacant-land transfers, linked from research/piyajitmetta-puttanapong-thailand-land-rent-spa.md and concepts/speculative-vacancy.md.
- [ ] [VERIFY] tier:T1 status:open (2026-11-30; 2026-12-22 — not yet voted; press reports a 19 Dec revised ordinance raising the charge to $1,900 and a rival aldermanic budget, neither checked against the ordinance; re-check after the vote, due by 31 Dec) — Chicago's proposed $1,000 annual charge on privately owned vacant land (Mayor Johnson's 24 Nov 2026 memo; 2027 budget due 31 Dec): places/chicago.md carries the terms from Block Club Chicago's report. After the budget vote, check the City Clerk's legislation site (chicityclerk.com) or the adopted 2027 revenue ordinance for whether the charge was enacted, its Municipal Code chapter, per-parcel basis and exemptions, and update the section's status; drop or confirm the $12m estimate against the adopted revenue ordinance. 2026-12-23: revised $1,900 ordinance O2026-0030781 read from the Clerk; in committee; re-check after the final vote. 2026-12-24: still in committee; rival budget failed a rules suspension by six votes on 23 Dec; deadline 29 Dec. 2026-12-25: Clerk record still in committee. 2026-12-26: Clerk record still "In Committee"; deadline 29 Dec. 2026-12-27: unchanged. 2026-12-28: Clerk record now SO2026-0030781, substituted 27 Dec, in committee, substitute text not posted; the Sun-Times reports $2,500 a year in the revised plan. Check the substitute's rate, exemptions and the vote after 29 Dec. 2026-12-29: substitute SO2026-0030854 (filed 29 Dec) read from the Clerk: $2,500 a parcel, Chapter 3-34 otherwise unchanged; revenue schedule SO2026-0030857 carries $26.3m; an earlier substitute SO2026-0030820 (23 Dec) kept $1,900. All in committee, no vote recorded, and no press report of an outcome by the time of this run. Re-check the vote and which text passed. 2026-12-30: the Council passed revenue and spending plans 27–23 on 29 December; Block Club Chicago reports the $2,500 vacant-lot tax in the plan as passed, and the page says so. The Clerk's records (O2026-0030781, SO2026-0030820, SO2026-0030854, SO2026-0030857) still read "In Committee". Remaining: confirm from the Clerk's record which text was adopted, whether the mayor signed, vetoed or let it take effect, and any January amendment.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-01) — Xiangguo Zhang & Yaling Zhu, "The Collateral Cost of Taxing Industrial Land in China" (Mendeley Data abstract, 23 Nov 2026, DOI 10.17632/kdmrxng2dx): no text deposited. Watch for an SSRN/NBER/journal version; the collateral channel (a holding tax lowers a constrained firm's borrowing limit by loan-to-value over the capitalisation rate) would be a new nuance for concepts/tax-capitalization.md and objections/cycles-are-credit-not-land.md. Establish first whether China's urban land use tax is per-area or value-based.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-01) — Olivier Crevoisier, "Land rent theories and contemporary urban production: A territorial approach," *Cities* 180 (Dec 2026) 107819: ScienceDirect 403; Crossref shows a CC BY licence, so an open full text likely exists (try the DOI once more later, or the Neuchâtel repository). If readable, one attributed sentence on concepts/ground-rent.md (typology: Ricardo, Marshall, Marxian absolute rent; "integrated urban rent") and a See Also on research/buchanan-historical-rent-theory.md. Retried 2026-12-23: ScienceDirect 403; Neuchâtel repository not yet tried.
- [ ] [VERIFY] tier:T1 status:open (2026-12-02) — Cook County classification ordinance assessment levels (vacant land 10 per cent, commercial 25 per cent; two levels since the 2008 ordinance): places/chicago.md carries them on the Civic Federation's 2008 statement and the Abundant Housing Illinois post. The Clerk's 2008 ordinance PDF and the Assessor's site refuse ordinary requests; try Municode (Cook County Code of Ordinances, Sec. 74-63 and 74-64) once and re-source the sentence to the ordinance text; also check whether the pre-2008 vacant-land level was 22 per cent as the post claims. Municode 403 on 2026-12-23.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-05) — Corinne Mulley, "Land-value capture and public transport funding" (ITF Working Group background paper, 2023; ITF repository page www.itf-oecd.org/repository/future-public-transport-funding): itf-oecd.org serves a Cloudflare challenge to ordinary requests and no open copy was found via Crossref, OpenAlex or the University of Sydney repository. The ITF Research Report that incorporates it (*The Future of Public Transport Funding*, 2024, doi 10.1787/82a4ba65-en) is open on oecd.org and is cited on concepts/land-value-capture.md instead. Re-check for an open copy of the paper; three Mulley handbook chapters (doi 10.4337/9781789900477.00052; 10.4324/9780367816698-11; 10.4337/9781035330522-00113) are probably paywalled — check OA status via OpenAlex before any request.
- [x] [VERIFY] tier:T1 status:done (2026-12-05) — Crossrail business rate supplement: research/smith-brown-dunning-lord-crossrail-lvc.md and places/london.md carry £4.2 billion (TfL 2017 / CIB study) against an £18.8 billion outturn, while the ITF report (2024, p. 48) gives £4.1 billion against the £15.9 billion 2010 estimate and a CIL figure of £300 million where Smith et al. report MCIL above £1 billion. Different vintages rather than a contradiction, probably; reconcile from the GLA's BRS prospectus if openly available and harmonise the three pages. RESOLVED 2026-12-23: reconciled from GLA, TfL and NAO documents (Crossrail research page, London); ITF £15.9bn estimate left as attributed.
- [ ] [LEAD] tier:T1 status:open (2026-12-05) — ITF *The Future of Public Transport Funding* (2024), remaining material not yet used: Dublin light-rail LVC example, the Hankyu/Kobayashi integrated-development model, Gold Coast and Sunshine Coast transport levies (p. 47), the Hong Kong land-supply remark (pp. 56–57), fare-box ratios by country (ch. 3). Text saved with the 2026-12-05 context brief.
- [ ] [VERIFY] tier:T2 status:open (2026-12-05) — City of Johannesburg Inclusionary Housing Policy (2019): the 20-unit threshold and 30% affordable share on places/south-africa.md are the authors' account (Faboye & Musonda 2026); make one request for the policy text on joburg.org.za and cite it directly. Also note the article's internal date inconsistency (ethics approval dated June 2026 against fieldwork stated as June–August 2025; page header "Volume 38 (2027)"); re-check for a correction or final issue assignment.
- [x] [VERIFY] tier:T2 status:done (2026-12-21; Hudson's attribution is right: the passage is in Madison to Jefferson, 24 October 1787, Papers 10:207–15, read in the Founders' Constitution and Encyclopedia Virginia transcriptions, since founders.archives.gov does not render to fetch. The sentence continues "a mercantile interest, a manufacturing interest". No page quotes it) — Madison's 1787 "There will be rich and poor; creditors and debtors; a landed interest, a monied interest…" as quoted in Michael Hudson's 5 Dec 2026 essay: the essay attributes it to a letter to Jefferson but the wording resembles Madison's 26 June 1787 Convention speech (Farrand) and Federalist 10. Check the Papers of James Madison (founders.archives.gov, open) before any page quotes it; not reproduced on people/michael-hudson.md.
- [ ] [LEAD] tier:T2 status:open (2026-12-06) — Simon Patten's "fourth factor of production" (public infrastructure), attributed by Hudson in the same essay and in his earlier writing: locate the phrase in Patten's own work or a Tier 1 history-of-thought source (zero wiki hits for Patten); a short Patten people page or a paragraph on concepts/public-goods or infrastructure pages would follow. Also look for the Democracy Collaborative article the essay's addendum was written for.
- [ ] [LEAD] tier:T1 status:open (2026-12-07) — Adkins, Cooper & Konings, *The Asset Economy* (Polity, 2020; class as asset ownership) and Jens Beckert, *Inherited Wealth* (Princeton UP, 2008), both cited in Tholen (2026): neither is on the wiki; candidates for concepts/rentier.md and the inheritance material. Also Becker & Waitkus (2025) survey finding inherited wealth rated the least legitimate form of wealth (Tholen p. 7) — locate the open record before use.
- [ ] [LEAD] tier:T1 status:open (2026-12-08) — Developer-built streetcar lines as a historical value-capture precedent (real-estate syndicates financing streetcar extensions to their subdivisions, c. 1880–1920): no wiki coverage; source to Sam Bass Warner, *Streetcar Suburbs* (Harvard UP, 1962) or Robert Fogelson, *The Fragmented Metropolis: Los Angeles 1850–1930* (1967; Huntington's Pacific Electric), not to the a16z post that mentions it. Anchor: concepts/land-value-capture.md Instruments or a short history section; cross-link organizations/mtr-corporation.md.
- [ ] [VERIFY] tier:T2 status:open (2026-12-08) — Boring Company funding model on concepts/land-value-capture.md rests on the a16z post's description. Look for the 2019 Las Vegas Convention and Visitors Authority contract or board minutes (lvcva.com) and Clark County approvals for Vegas Loop stations to see whether station costs are in fact borne by property owners; the post's $52.5m LVCC figure conflicts with the company's own ~$47m firm-fixed price.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-08) — Yilin Hou, "A Theory of the Contributors to Estimated Regressivity in Property Assessment" (Syracuse SURFACE working paper, 19 Nov 2026, doi 10.14305/gsdmsa.21500): the repository record returned an empty 202 to an ordinary request; DataCite shows a CC BY 4.0 PDF but no URL. Retry the record page once in a later pass; if the PDF is obtained, it bears on the Berry (2021) "typically regressive" sentence on concepts/mass-appraisal-methods.md (line ~73) and could warrant a research page. Related: Berry (2021) and Avenancio-León & Howard (2022) have no dedicated pages; Amornsiripanitch's assessment-regressivity paper is uncited on the wiki and its venue unverified. Retried 2026-12-23: SURFACE record 403.
- [ ] [LEAD] tier:T1 status:open (2026-12-08) — Enrique R. Silva, "Increments Earned/Unearned" (Routledge Companion to Urban Planning, 2026): carried from the abstract on concepts/unearned-increment.md. Look for an open copy (author's or Lincoln Institute page) and for an openly served Lincoln Institute bio confirming the affiliation; also check the Companion's sibling chapters for land value capture or property-tax content.
- [x] [VERIFY] tier:T1 status:done (2026-12-10; decision carried from RNZ's 10 Dec report — unanimous against land value, 10–8 for the differential cut to consultation; council minutes, results release and staff report still to be obtained for re-sourcing) — Wellington Rating Policies Review: the Te Taurapa | Planning and Finance Committee decided on 10 December 2026 whether the land-value rating change proceeds to the 2027–37 Long-term Plan consultation. events/2026-wellington-rating-policies-review.md and places/new-zealand.md carry the submission figures from RNZ (8 Dec) and stop at the decision point. Obtain the decision (RNZ/1News report, or the council's minutes), the council's results release (reportedly "Strong 79 per cent opposition to land value rates", c. 7 Dec) and the staff report (Options A/B, 5,686 total submissions, February 2027 policy-settings report, per the unread Scoop item); wellington.govt.nz listing pages returned 403 and meetings.wellington.govt.nz is a script shell, so try the council's news URL pattern once (…/news-and-information/our-wellington/2026/12/…) in a later pass and re-source the figures to the primary.
- [ ] [LEAD] tier:T1 status:open (2026-12-10) — India property-tax base figures to reconcile: research/adb-chen-goyal-india-property-tax-performance.md carries 0.15% of GDP (ADB 2026, citing Roy, CSEP Working Paper 111, 2026) while research/india-mohua-value-capture-framework.md carries "under 0.2%" against an OECD 1.1% (IMPRI). Locate Roy (2026) and the World Bank's *Property Taxation in India: Issues Impacting Revenue Performance* (Awasthi & Nagarajan, 2020) as Tier 1 anchors for the ARV/UAM/CVM history, and MoHUA's *Toolkit for Property Tax Reforms* (2020); a places/india.md country page is still missing.
- [ ] [LEAD] tier:T1 status:open (2026-12-11) — AI and land's share: concepts/taxing-tech-rents.md now carries Edwards & Doucet's "Plan G" essay as a proponent position resting on the claim that automation shifts income to land. Look for Tier 1 empirical or model work on land/natural-resource shares under automation beyond Korinek & Stiglitz (2017) and Korinek & Lockwood (2026), and read the AI Futures Project's "AI 2040" Plan A document (the essay's figures: $180T permit revenue, $1m dividend) before any page states its numbers. Also: Moses & Brigham, *The Natural Dividend* (on the wanted list).
- [ ] [LEAD] tier:T1 status:open (2026-12-11) — Quantifying monopoly and rent-seeking losses: concepts/rent-seeking.md now carries Hang, Shen & Cui (2026) for China. Candidates for a fuller treatment: Posner (1975) "The Social Costs of Monopoly and Regulation"; Baqaee & Farhi (2020) on markups in production networks; Edmond, Midrigan & Xu (2023) on the cost of markups; Hsieh & Klenow (2009) on misallocation in China and India. Check which are open before drafting.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-12) — Deb, Eeckhout & Lores-Diz, "The Effect of Market Power on the Risk-free Rate" (CEPR DP22210, Nov 2026): cepr.org is Cloudflare-blocked to ordinary requests and no open record exists yet. Look for an author-hosted PDF (Eeckhout's or Lores-Diz's university page) or a later NBER/journal version; it would extend research/de-loecker-eeckhout-unger-markups.md and the rentier-economy narrative. Scanner-relayed figures (2.91 of 5.43 points; 14.51% vs 5.63%) are unverified.
- [x] [SOURCE-BLOCKED] tier:T2 status:done (2026-12-12) — Amirou & Benrbia, land speculation in Taourirt, Morocco (AMJAU, IMIST, 2026, CC BY-NC-ND, French): the landing page and PDF failed with a transport error, not a refusal; retry the PDF once in a later pass. Only the French abstract is in hand; a sentence on concepts/land-speculation.md (no Morocco coverage yet) would need the full text. RESOLVED 2026-12-23: PDF read; section added to land-speculation.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-12-12) — Ortega Ávila & González Escobar (Urban Science 2026, Bogotá reference land values): carried on concepts/land-value-capture.md from the abstract; mdpi.com returns Akamai 403. Read the full text if an open copy appears, especially the 2017–2026 series and the public-facilities result, and consider a line on concepts/valorization-tax.md.
- [ ] [SOURCE-BLOCKED] tier:T2 status:open (2026-12-13) — Kuroishi, LaPoint & Miyauchi, "Interest Rate Caps, Corporate Lending, and Bank Market Power: Evidence from Bangladesh" (NBER WP 36108, Dec 2026): the DOI did not resolve (404) and Crossref/OpenAlex had no record yet. Make one request to nber.org/papers/w36108 in a later pass; if the abstract is open, a sentence on concepts/fire-sector.md (next source 10) on bank pricing power is the candidate. Scanner's "36 percent" lending figure unverified. Retried 2026-12-23: nber.org 403.
- [ ] [VERIFY] tier:T1 status:open (2026-12-14; 2026-12-22 — gov.ie loads in the Browser pane though curl gets 403; 19 Oct and 17 Dec releases now cited; Cabinet adoption of the December design still unconfirmed; rechecked 2026-12-21 — no post-Cabinet report found, gov.ie still 403; RTÉ's 13 Dec report has ministers due to update Cabinet the following week) — Ireland's Derelict Property Tax: places/ireland.md now carries RTÉ's 13 Dec report of the design going to Cabinet (107 then 171 towns, annual inspections, 7% of building value, June 2028 first payments). Re-source to the Government's own announcement or the Finance Bill/Revenue guidance once openly reachable (gov.ie returned CloudFront 403s on 2026-12-14), and confirm whether Cabinet adopted the design. Unverified scanner details: about 450,000 properties to be surveyed in Dublin City; an 18-month period for owners to bring sites back into use. Residential Zoned Land Tax section added 2026-12-24 from Revenue's guidance and October 2026 statistics. 2026-12-24: no Cabinet decision found.
- [ ] [VERIFY] tier:T1 status:open (2026-12-24) — Paraphrase-as-quotation audit: a sentence of our own summary on one page was found quoted on another page as the source's words (nine attributions corrected on 2026-12-24). The scan compares quotations with unquoted text on other pages, and Gaffney quotations with sources/gaffney/text. It cannot test quotations whose source is not held; next candidates are the Barker, Andelson and Bryson quotations on concepts/georgism.md and concepts/single-tax.md. 2026-12-25: public-domain George, Smith, Paine, Churchill and held Gaffney quotations scanned and corrected; the Barker, Andelson, Bryson, Barnes, Noyes and Burgess quotations remain, needing the books. 2026-12-26: problem, benefit and objection pages checked against cited web sources, and all pages compared for differing versions of one quotation; 15 passages corrected. Still differing or unread: the two IMF property-rights quotations on research/imf-gen-ai-future-of-work.md, the ICLE quotation on research/tech-rent-dissolution-vs-capture.md, Barnes "entity/entities" (Capitalism 3.0 p. 2), Daniel p. 23, Friedman as given in books/land-is-a-big-deal.md, and Borio (BIS PDF text not extractable). 2026-12-27: concept, narrative, place, event, organization, people, book and research pages compared with every cited source that opened. Open full texts found for two books listed as needed: Barker's biography (progressandpovertyinstitute.org PDF; quotations match after one correction) and Barnes, Capitalism 3.0 (archive.progress.org PDF; page corrected, "entity/entities" resolved as publisher's description, not Barnes). Barnes's 2014 book, Andelson, Bryson, Noyes and Burgess still need the books. 2026-12-28: they do not. Extracted texts of these and about 20 other books are at /Users/OpenClaw/wiki-books/extracted/ on the Mac mini, and quotations from them were compared and corrected. Several files are assembled from search snippets, so a phrase missing from those files is not evidence that it is missing from the book. Not found in an open source: "limited alternative to a land value rating system" on events/2026-wellington-rating-policies-review.md and the earthsharing.ca quotation on organizations/henry-george-foundation-canada.md (sources did not open). 2026-12-29: the earthsharing.ca quotations opened and match (About Us, Economic Rent). The IMF note opened through the Wayback Machine: the second property-rights quotation joined two sentences and is now the executive summary's sentence in full; the first is verbatim. Still unread: the Wellington committee agenda of 25 June 2026 (no address on the page, not found by search), ICLE, Daniel p. 23, Friedman as Doucet gives it, Borio.
- [x] [VERIFY] tier:T1 status:done (2026-12-27) — books/capitalism-3-0.md carried a passage not in the book, publisher's copy cited as "p. 2", and lines from another Barnes book. It was written in one batch with 16 other book pages on 2026-07-06 (commit 3efc445). Check the quotations on the rest against the books, first those whose text is obtainable: commoners-neeson, ecological-economics-daly, how-the-indians-lost-their-land, public-revenue-without-taxation, now-the-synthesis, land-a-new-paradigm, rendezvous-with-destiny, from-wasteland-to-promised-land, with-liberty-and-dividends-for-all. 2026-12-28: done. Quotations on 27 book pages compared with the extracted texts at /Users/OpenClaw/wiki-books/extracted/ on the Mac mini; no invented passage found.
- [x] [VERIFY] tier:T1 status:done (2026-12-26) — IAAO replaced its 2013 Standard on Ratio Studies in September 2026 at the same web address. Five pages updated. Check whether the Standard on Property Tax Policy (2020) and Standard on Mass Appraisal (2017) have also been replaced at their cited addresses. 2026-12-27: both checked at their cited addresses and unchanged (Property Tax Policy July 2020; Mass Appraisal July 2017).
- [ ] [LEAD] tier:T1 status:open (2026-11-02) — Müller & Wrede (CESifo WP 13067) footnote 10 asserts Baden-Württemberg's land-value base "structurally favors multi-family housing" without a source; if a peer-reviewed or official distributional analysis of the Bodenwertsteuer appears, carry it on places/germany.md.
- [ ] [LEAD] tier:T1 status:open (2026-10-14) — Australian gas-tax debate follow-ups: the Parliamentary Library reconciliation cited in Senator Pocock's additional comments ($15.165bn of tax, excise and royalties in 2023–24 against the industry body's $21.5bn) not located; Treasury's 2023 gas transfer-pricing review not fetched; Chevron Gorgon's reported first PRRT payment in 2025 uncorroborated by any primary. Also: Doucet's land-supply series — revisit for a single page once Part 3 appears (Part 1 progress.org 11 Oct 2026; Part 2 carried on concepts/deadweight-loss.md).
- [ ] [LEAD] tier:T1 status:open (2026-10-10) — Cao et al. (2015), *Understanding the economy-wide efficiency and incidence of major Australian taxes*, Treasury Working Paper 2015-01 (read in full; PDF at treasury.gov.au/sites/default/files/2019-03/TWP2015-01.pdf): a research page in its own right — the CGE model, Table 5's marginal excess burdens by tax with sensitivity ranges, the land-tax incidence chart (Chart 28) and the foreign-ownership mechanism behind the minus-10-cent result, the stamp-duty 72-cent result and its fall to under 10 cents when structures and land are separated. Inbound from concepts/deadweight-loss.md, places/australia.md, research/tideman-avoidable-excess-burden.md, research/mirrlees-review.md. Also locate the KPMG Econtech (2010) Treasury report behind the ANU appendix's Table A7.2 (two guessed URLs 404) and the full texts of Genesove (2003) and Gallin & Verbrugge (2019) for the short-run-frictions bullet on the incidence benefit page.
- [ ] [LEAD] tier:T2 status:open (2026-10-09) — Rentier-state politics is uncovered: no page treats how resource-rent distribution shapes electoral accountability. Alhalban & Alawin (AJMEIS 2026, DOI 10.1080/25765949.2026.2722759, Kuwait economic voting 1975–2020) was rejected (no abstract or text reachable; modest regional journal). Better-fitting Tier 1 candidate: Tavana & York, *British Journal of Political Science* 2025, on Kuwait's legislative cooptation; pair with the Mintz–Chen and Namo pages if a concepts/rentier-state.md is ever built. Low priority.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-09) — Bulloch, Gaertner & Hoopes, "Do Commercial Property Taxes Affect Business Microlocation Decisions?" (*The Accounting Review* 2026, DOI 10.2308/TAR-2025-0248): published text behind AAA's wall on every route; page built from the published abstract and the February 2024 working paper. Once the article is read: replace draft design detail with the final data window and county coverage, add any owner-versus-lessee or industry heterogeneity, and check whether the final text says anything about the land component.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-08) — Fernandez, Arundel & Duque-Calvache, "Who Benefits from Property Undertaxation? Housing Values and Tax Inequity in Urban Spain" (SSRN 7417258, DOI 10.2139/ssrn.7417258, 21 pp): SSRN returns 403 on every route; no repository copy. Carried at abstract level on places/spain.md. Once the body is read: a research page with the vertical-inequity result, the assessment ratios by value decile and the microsimulation figures; then See Also on concepts/tax-capitalization.md, objections/land-cannot-be-assessed.md and objections/homevoters-will-block-lvt.md as the findings warrant. Sibling lead: Tubío-Sánchez, Lago-Peñas & Cadaval-Sampedro (2026), "Uneven value capture in Spain," *Cities* 168, DOI 10.1016/j.cities.2025.106389 (no abstract retrieved).
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-07) — Bai & He, "Class-monopoly rent and contested retail spaces under financialization" (EPA: Economy and Space, 2026, DOI 10.1177/0308518X261480524): SAGE's Cloudflare wall blocks every route from this network although Unpaywall, OpenAlex and Semantic Scholar flag it free to read on the publisher site. Abstract-level use only so far (sections on places/singapore.md and places/hong-kong.md, sentences on financialization-of-land and government-granted-privileges). Once the body is read: a research page research/bai-he-class-monopoly-rent-retail-financialization.md in the Anderson class-monopoly-rent series pattern, with the companion Bai & He (2025) *Economic Geography* 101(5–6) 'property state 2.0' paper on how REITs came to hold the stock. Also unread: the Hong Kong bill text (LC Paper CB(1)963/18-19(01)), the 2005 Court of Final Appeal judgment, and the Lease Agreements for Retail Premises Act 2023 beyond its title.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-06) — City of Vancouver PDFs behind Cloudflare on every route: the multiplex density-bonus update (rezoning.vancouver.ca/applications/mm-rs/multiplex-proposal-density-bonus-update-2023-06-30.pdf), the 5 Oct 2021 Streamlining Rental referral report (council.vancouver.ca/20211005/documents/spec1.pdf), the annual CAC and density-bonus reports (vancouver.ca/files/cov/2025-05-23-2024-annual-reporting-on-community-amenity-contributions.pdf), the CAC Policy for Rezonings, and the July 2026 amenity-cost-charge by-law (council.vancouver.ca/20260728/documents/Bylaws34to38.pdf). Needed to verify the City-report quotations and the 600 / 2,600 sq ft figures in Wiebe's 30 Sept 2026 essay, to replace the Daily Hive-relayed ACC rates on places/vancouver.md with the by-law's, and to add CAC totals by year. Also the 2005 Council report on the Capitol 6 cultural-amenity bonus (council.vancouver.ca/20050721/documents/pe2.pdf, unread).
- [ ] [LEAD] tier:T1 status:open (2026-10-04) — Tim O'Reilly, Ilan Strauss & Mariana Mazzucato, "Algorithmic attention rents: a theory of digital platform market power," *Data & Policy* 6 (2024), Cambridge Core open access, and Rock, Strauss, O'Reilly & Mazzucato, "Behind the clicks," *International Journal of Industrial Organization* (2024): peer-reviewed theory and an Amazon search-ads test of the placement-fee mechanism Wu's *Age of Extraction* describes. Tier 1 via Mazzucato. UCL PDFs returned 403; fetch from Cambridge Core or ResearchGate. Candidate research page anchoring concepts/data-rents.md and the Wu subsection on concepts/rentier.md; verify the reported median 17-position ad lift in the paper itself before use.
- [ ] FLOYD'S CALL tier:T2 status:open (2026-10-04) — Plain self-references ("the wiki's X page", "on this wiki", "the wiki carries both sides") survive on roughly 670 pages. The lint §4b scanner catches only process-narration forms. Options: (a) a corpus-wide mechanical sweep rewording reader prose but leaving Sources-section cross-citations ("— used for …") alone; (b) prose-only sweep by section; (c) leave legacy text and fix only pages the loop touches (current practice). Needs Floyd's choice before a sweep of that size is started.
- [ ] [LEAD] tier:T1 status:open (2026-10-03) — India land-ceiling / land-reform page (none exists; the only Indian land-reform coverage is comparative). Anchor on the Tamil Nadu Land Reforms (Fixation of Ceiling on Land) Act 1961 (text saved from the state gazette: s.5(1) ceiling of 15 standard acres per family of up to five, plus 5 per extra member; originally 30, cut by Act 17 of 1970 and restated by Act 37 of 1972; s.18 surplus vests in the government), Besley & Burgess, "Land Reform, Poverty Reduction, and Growth: Evidence from India," QJE 115(2) 2000, 389–430 (DOI 10.1162/003355300554809), MoRD/NITI Aayog ceiling-surplus statistics and the Supreme Court rulings on the Ninth Schedule. Use places/taiwan.md's land-reform coverage as the comparison. Prompted by an SSRN student preprint (7476999) rejected as Tier 2. UPDATE 2026-10-13: two more SSRN student papers on the topic were rejected (7505838 Divyapriya M.; 7491498 'Priya Kumar', ORCID registered to another name), but the Tier 1 record is now located: Constitution of India, Legislative Department text as on 1 May 2024 (cdnbbsr.s3waas.gov.in/s380537a945c7aaa788ccfcdf1b99b5d8f/uploads/2024/07/20240716890312078.pdf) — art. 31A second proviso (ceiling-limit compensation rule), Ninth Schedule entries 21–64 added by the Seventeenth Amendment 1964 with entry 46 the Madras Land Reforms (Fixation of Ceiling on Land) Act 1961, art. 300A from the Forty-fourth Amendment; Kesavananda Bharati v. State of Kerala (1973) at indiankanoon.org/doc/257876/ (a challenge to the Kerala Land Reforms Act); I.R. Coelho (2007) id still to locate; Besley & Burgess full text behind OUP's wall; Ministry of Rural Development ceiling-surplus statistics (a 69.20 lakh-acre figure seen only in a search snippet) unverified.
- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-10-03) — Kang & Yoon, "Property tax capitalization and local fiscal capacity" (Applied Economics Letters 2026, DOI 10.1080/13504851.2026.2734530): closed access and no abstract on Crossref, OpenAlex or Unpaywall; Taylor & Francis returns 403 on every route from this network. Re-queue when an abstract or text is reachable, for concepts/tax-capitalization.md and places/south-korea.md. Its reference list also names post-2016 capitalization papers not on the wiki (Elinder & Persson 2017; Oliviero & Scognamiglio 2019; Livy 2018; Bradley 2017) and a 2013 Seoul capitalization study (DOI 10.4236/cus.2013.14012) worth a separate look.
- [ ] [LEAD] tier:T2 status:open (2026-10-02) — After the 3 November 2026 US elections: an overview of the thirteen state property-tax ballot measures (Florida Amendment 3 homestead exemption and 5% cap; Georgia, Louisiana, North Carolina levy limit, Oklahoma, Tennessee, Wyoming Initiative 1) with results, cited to the states' official texts and results, for events/ or places/united-states.md.

- [ ] [DEFERRED] tier:T1 status:open (2026-09-30) — Common Wealth Canada's BC LVT hub (commonwealth.ca/lvt-hub-bc) and homepage widget: preliminary V13C model results (2025 BC Assessment roll, 2021 Census tenure), documentation pending, figures unreconciled with the October 2025 /bc-lvt numbers on places/british-columbia.md. Re-queue when CWC publishes the model note; then reconcile or replace the BC page's figures rather than carrying both.

- [ ] [LEAD] tier:T2 status:open (2026-09-29) — US split-rate enablement bills not yet on events/2026-state-lvt-enablement-wave.md: Maryland (DONE 2026-10-16 — the bill is HB 78 / SB 457 of 2026, not HB 1178, which is an annexation act; carried on places/maryland.md and the enablement page), and the Colorado and Minnesota bills a Shelterforce op-ed mentions without citation. Fetch from the legislatures' own bill pages (mgaleg.maryland.gov; leg.colorado.gov; revisor.mn.gov) before adding.

- [ ] [SOURCE-BLOCKED] tier:T2 status:open (2026-09-28) — Rossi, "Aggregate Market Power" (JOES 2026, DOI 10.1111/joes.70160) is CC-BY open access but Wiley's bot wall blocks every route from this network. Fetch from elsewhere and promote from the See Also entries on de-loecker-eeckhout-unger-markups and kaplow-market-power to a research page anchoring the market-power cluster.

- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-09-27) — Shibani Mishra & Alok Kumar Mishra, *Public Finance for Cities* (OUP, publishes 29 Oct 2026): ch. 3 "Land and Property Tax as Benefit Taxes" (India ULB property-tax experience: Patna, Hyderabad, Bengaluru) and ch. 5 "Designing Urban Finance on the Benefit Principle" (Wicksell → Mohring–Harwitz → Stiglitz synthesis). Abstract-only in September; re-queue both DOIs (10.1093/9780198998075.003.0003 and .0005) after publication for concepts/henry-george-theorem.md and the India research pages. A places/india.md hub is also still missing.
- [ ] [SOURCE-BLOCKED] tier:T2 status:open (2026-09-27) — Baik & Lee, "Endogenous syndicate formation in (rent-seeking) contests," JEBO 2026, DOI 10.1016/j.jebo.2026.107736: no abstract or text reachable from this network. Retry elsewhere; at most a sentence for concepts/rent-seeking.md.

- [ ] [SOURCE-BLOCKED] tier:T1 status:open (2026-09-23) — Mushtaq Khan's framework chapters in Khan & Jomo (eds.), *Rents, Rent-Seeking and Economic Development* (CUP 2000): the rent typology, the land/natural-resource rent passage and the explicit Krueger/Tullock critique. eprints.soas.ac.uk is blocked at the session proxy and every mirror served a bot challenge; needs a fetch from a different network or a library copy. Until then concepts/rent-seeking.md carries only the 2010 working paper.

### Problems/benefits Phase 2 — stub waves (the main event; acceptance rule EDITORIAL §5b:
### ≥2 big-name anchors claim-level verified before leaving stub, counter-evidence mandatory)
**[RECONCILED 2026-07-15, session 2z2oww — this block was stale: every NOW item below has
shipped.** problems 1–6 all live (incl. `problems/homelessness-is-housing-cost-problem.md`);
benefits 7/8/10 live; justice pair lives in `narratives/` (land-justice-and-indigenous-
reconciliation, land-and-the-black-white-wealth-gap); people stubs shipped under corrected
names (ronald-burgess, richard-noyes, eric-goldman, david-redfearn); the public-choice
"government will waste the rent" steelman = `objections/public-choice-critique.md` +
`objections/rent-revenue-breeds-corruption.md`; canons-of-taxation, sector-model,
margin-of-production, progress-and-poverty-institute stubs all exist. Kept below only for
provenance — do not re-plan.]**
- [x] [PROBLEM-BUILD] tier:T2 status:done — problems 1–6 (PLAN §Gap analysis):
      (1) rising land values/housing costs drive poverty; (2) homelessness is a housing-cost
      problem (Colburn-Aldern anchor); (3) housing unaffordability is a land problem
      (KSS/Glaeser-Gyourko/Hsieh-Moretti — first stub landed this shift:
      problems/housing-unaffordability-is-a-land-problem.md); (4) rent-seeking drags growth
      (Murphy-Shleifer-Vishny, Baumol); (5) the young are locked out of land wealth;
      (6) land underuse / speculative vacancy in high-demand cities.
- [x] [BENEFIT-BUILD] tier:T2 status:done (verified 2026-08-01) — benefits 7, 8, 10 all
      shipped: benefits/taxing-land-raises-productivity.md,
      benefits/lvt-improves-housing-affordability.md (prices-vs-rents distinction kept),
      benefits/rent-dividends-reduce-poverty.md (three evidence classes kept distinct).
      Benefit 9 note honored — split-rate-increases-construction expanded, not duplicated.
- [x] [PROBLEM-BUILD] tier:T1 status:done (verified 2026-08-01) — justice pair 11–12
      shipped as narratives (correct home for intersection-not-overclaim framing):
      narratives/land-justice-and-indigenous-reconciliation.md,
      narratives/land-and-the-black-white-wealth-gap.md.
- [x] [SYNTHESIZE] tier:T1 status:done-as-standing-rule (audited 2026-08-01) — both
      indexes verified complete against the page inventory: concepts/problems.md carries
      all 13 problems/ pages, concepts/benefits.md all 15 benefits/ pages, each with an
      evidence grade. Standing rule remains: every new claim page lands in its index in
      the same shift (EDITORIAL §5b).

### People stubs from book scanning (sources/inbox/T1-TODO-people-pages-from-book-scanning.md)
- [x] [EXPAND] tier:T2 status:done (verified 2026-07-18) — stale duplicate of the
      RECONCILED note above: all remaining named authors shipped under corrected names
      (people/ronald-burgess.md, richard-noyes.md, eric-goldman.md, david-redfearn.md all
      present in the repo). TODO file already moved to
      sources/inbox/consumed/T1-TODO-people-pages-from-book-scanning.md.

### VERIFY burn-down (queue regenerated this shift: 121 markers on wiki pages)
- [ ] [VERIFY] tier:T1 status:recurring — the **unclassified channel (82 markers)** is the
      biggest lane: triage each into a channel or resolve directly. Recent pace: 4–8
      markers/wave (waves 10–11). Channels snapshot: owner-input 2 · book-copy 8 ·
      unblocked-web 23 · new-source 6 · unclassified 82. Queue file is ground truth.
- [x] [FIND] tier:T2 status:done (2026-07-18) — Cherokee casino-dividend primary
      (Costello/Akee line) resolved via genuine source-by-source access check, not memory:
      Costello et al. (2003, *JAMA*) is paywalled (Cloudflare-gated, Unpaywall closed, no
      free mirror) — only the full structured PubMed/Europe PMC abstract (with exact
      numbers/odds ratios) is verified; Akee et al. (2010, *AEJ:App*) full text read free via
      PMC author manuscript; Akee, Simeonova, Costello & Copeland (2018, *AER*) read free via
      NBER WP 21562 (new — adds personality-trait/psychiatric-symptom findings through age
      16). An unverifiable "$6,000-by-2001" figure from the prior draft was removed.
      research/great-smoky-mountains-casino-dividend.md rebuilt with an Access Level section;
      registry.csv rows corrected (Costello Scan Depth Deep→Medium, Akee 2010 Deep→Heavy,
      new Akee 2018 row added); wired into resource-rent-dividends-work.md and
      rent-dividends-reduce-poverty.md.
- [x] [FIND] tier:T2 status:done (2026-07-18) — 3 of the "5 needs-new-source markers" this
      note flagged were **already resolved** (Loop wave 4, 2026-07-11, "forage x8" —
      commit ed8f40b) and this note was stale; re-verified genuinely this session (fetched
      primaries, not memory) rather than re-foraged from scratch:
      (1) **Letchworth empirical data** — concepts/garden-city-movement.md's "Letchworth:
      the empirical record" section already anchors on Katie O'Sullivan, *Berkeley Planning
      Journal* 28 (2017, peer-reviewed) + the Heritage Foundation's audited *Report &
      Accounts 2024*; both re-fetched this session and every quoted figure verified verbatim
      (O'Sullivan's abstract language matches exactly; the Report's £14.4m income, "65p
      managing / 34p reinvestment," and £600k grants figures all confirmed via pdftotext
      against the actual PDF). No further action needed — RESOLVED, not open.
      (2) **COST/Harberger-tax self-assessment evidence** — concepts/harberger-tax.md's
      Evidence section already had genuine field/theory sourcing (Weyl-Zhang 2022 *AEJ:EP*,
      Gstach 2009 *Metroeconomica*, Taiwan's Equalization of Land Rights Act Art. 16, all
      re-verified this session). ENRICHED further: Alven Lam & Steve Tsui's Lincoln
      Institute working paper (1998) — already a Light-scanned registry row used on
      land-value-increment-tax.md — was read in full this session (pdftotext) and yields
      real performance data absent from the page: Taiwan's owner-self-declaration-plus-
      purchase-right design was superseded by a government-set "publicly declared value"
      benchmark from 1968/1977 on, and measured LVIT capture (Taipei City 1979-1993) ran
      far below statutory rates (~32% of the assessed-value increment vs. 40-100% statutory;
      an estimated <20-24% of true market-value gains). Registry Scan Depth Light→Heavy,
      citations 1→2. Also logged (not cited — genuinely paywalled, no free mirror on
      Springer/SSRN/ResearchGate/Academia.edu): Niou & Tan, "An Analysis of Dr. Sun
      Yat-sen's Self-Assessment Scheme for Land Taxation," *Public Choice* 78(1), 1994 —
      new registry row, flagged for the Hermes unblocked-web channel.
      (3) **Symmetry/decrement objection's academic anchor** — objections/
      symmetry-decrement-objection.md already carries Hagman 1977 (*Univ. Queensland Law
      J.*, re-verified via search-indexed exact-quote match after AustLII 403'd this
      session), the Uthwatt Report (1942), Hagman & Misczynski's *Windfalls for Wipeouts*
      (1978, the field's canonical statement — its title literally is the objection), and
      Alterman's cross-national durability analysis. This is already the strongest
      available academic anchor; checked the task's Hayek *Constitution of Liberty* ch. 22
      lead and it does not hold up — ch. 22 is "The Monetary Framework," not betterment
      levies, so no substitution needed. No further action — RESOLVED, not open.
      Net: BACKLOG's "5 remaining" count was wrong; 3 were already shipped. lint 0 errors
      after registry edits; dated export sources/exports/registry-export-2026-07-18.csv
      regenerated. The other "+2 others" referenced in the old note were not identified
      (no matching marker found anywhere in the repo) and are presumed to be a similarly
      stale reference — a future VERIFY-burn-down wave should re-run
      `python3 scripts/verification_queue.py` and treat its live output as ground truth
      over old BACKLOG prose.

### Public-domain texts program (sources/public-domain-texts.md; 12 texts/ pages live)
- [x] [READ&MINE] tier:T2 status:done (2026-07-18) — Henry George Jr., *The Life of Henry
      George* (1900) full text was already ingested (2026-07-09 wave: books/life-of-henry-george.md
      + sources/publicdomain/life-of-henry-george.md, Scan Depth Heavy). This shift did the
      READ&MINE: mined chapters III (1871 "flash of insight"), IX-X (P&P composition, "wept
      like a child"), VIII-IX (1886 campaign, McGlynn/excommunication), IV (Loughrea/Athenry
      arrests), XIV (1897 death) into books/progress-and-poverty.md, people/henry-george.md,
      events/1886-nyc-mayoral-election.md, people/michael-davitt.md; new sourced stubs
      people/edward-mcglynn.md, events/1897-nyc-mayoral-campaign.md,
      organizations/anti-poverty-society.md. registry.csv In-Wiki Citations 2→10; dated
      export regenerated. NEXT for this ledger: Mill Principles (Gutenberg 30107),
      Progress & Poverty (55308), Garden Cities (46134), Pigou Welfare (Econlib), Hoyt 1933
      (check renewal).
## NOW (opened 2026-07-10; 2026-07-18 reconciliation — nearly every lane below is DONE, see
## per-item evidence. The live NOW work is upstream in RESUME HERE's TIER-2 continuation.)

### Source figures — embed the load-bearing charts (Floyd + Liam's ask, 2026-07-16; EDITORIAL §3c)
- [x] [EXPAND] tier:T1 status:done — figure pipeline (`scripts/source_figures.py`) + first
      four embeds: Bonnet Fig 1 (bonnet-land-is-back), Rognlie Fig 3 (rognlie-capital-share),
      Jordà-Schularick-Taylor Fig 2 (great-mortgaging), KSS Fig 27
      (knoll-schularick-steger-house-prices). Branch claude/wiki-image-sourcing-ij2cr3.
- [x] [EXPAND] tier:T1 status:done (2026-07-16) — loop machinery shipped: `LOOP-FIGURES.md`
      (runbook) + `scripts/build_figure_queue.py` → `sources/figure-queue.md` (341 candidates
      scored by tier/inbound/outcomes/PDF-access; 13 re-embed placements). First four synced
      live to Ghost same day.
- [x] [EXPAND] tier:T1 status:done (2026-07-18) — 12-wave autonomous campaign complete:
      29 pages carry figures (22 source entries + 7 evidence-page re-embeds), all synced
      live. Queue machinery in steady-state.
- [ ] [EXPAND] tier:T2 status:todo — figure loop STEADY-STATE: future shifts work
      sources/figure-queue.md as normal editorial work (no self-wakeup chain). Restart
      triggers: (a) new research entries land (queue regenerates and surfaces them);
      (b) Hermes delivers book scans (12 chart-bearing books blocked:book-scan) or WP
      mirrors (saiz, brueckner, plassmann-tideman, barkai, davis-heathcote Fed WP,
      cunningham, foldvary-cycle, hilber-vermeulen LSE repo, bezemer-samarina DNB WP,
      guettabi, dye-england, world-bank-changing-wealth fetch); (c) Floyd/Liam point at a
      chart. Per-figure protocol unchanged: LOOP-FIGURES.md step 4.

### Problems/benefits Phase 2 — stub waves (the main event; acceptance rule EDITORIAL §5b:
### ≥2 big-name anchors claim-level verified before leaving stub, counter-evidence mandatory)
- [x] [PROBLEM-BUILD] tier:T2 status:done (verified 2026-07-18) — problems 1–6 all shipped and
      well past the acceptance bar: rising-land-costs-drive-poverty.md (9/5 anchors),
      homelessness-is-housing-cost-problem.md (5/5), housing-unaffordability-is-a-land-
      problem.md (11/5 — the "first stub" is long since expanded), rent-seeking-drags-
      growth.md (7/5), young-locked-out-of-land-wealth.md (7/5), speculative-vacancy-
      wastes-cities.md (8/5). Evidence: `python3 scripts/lint_wiki.py` COVERAGE block shows
      all 6 at ≥5 supporting papers (well above EDITORIAL §5b's ≥2-anchor bar).
- [x] [BENEFIT-BUILD] tier:T2 status:done (verified 2026-07-18) — benefits 7, 8, 10 all shipped:
      taxing-land-raises-productivity.md (13/5), lvt-improves-housing-affordability.md (11/5),
      rent-dividends-reduce-poverty.md (8/5). Benefit 9 (split-rate-increases-construction.md)
      also at 15/5. All confirmed via lint COVERAGE block.
- [x] [PROBLEM-BUILD] tier:T1 status:done (verified 2026-07-18) — justice pair 11–12 shipped:
      narratives/land-justice-and-indigenous-reconciliation.md and narratives/land-and-the-
      black-white-wealth-gap.md, both `last_reviewed: 2026-07-18`, both hold the intersection
      framing (shared diagnosis / divergent remedy) without overclaiming.
- [x] [SYNTHESIZE] tier:T1 status:done (verified 2026-07-18) — indexes are concepts/problems.md
      and concepts/benefits.md (not concepts/the-problems.md/the-benefits.md as literally
      named here — stale filenames, corrected). Checked: all 6 problem pages and all 4 benefit
      pages above are listed in their respective index. Recurring task — recheck each time a
      new problem/benefit page ships.

### People stubs from book scanning (sources/inbox/T1-TODO-people-pages-from-book-scanning.md)
- [x] [EXPAND] tier:T2 status:done (Wave 12a, verified 2026-07-18) — all 4 remaining authors
      now have pages: people/ronald-burgess.md, people/richard-noyes.md, people/eric-
      goldman.md, people/david-redfearn.md (all stub:false). All 14 listed authors are live.
      NOTE: the source TODO file is still at sources/inbox/ (not moved to consumed/) — a
      one-line housekeeping move, out of scope for this BACKLOG-only pass; flagged for the
      next session touching sources/inbox/.

### VERIFY burn-down (queue regenerated this shift: 121 markers on wiki pages)
- [x] [VERIFY] tier:T1 status:steady-state (verified 2026-07-18) — queue is now down to **2
      markers total**, both structurally blocked, not actionable by scouting:
      research/giovannoni-labor-share-decomposition.md (needs-book-copy) and research/august-
      rental-financialization.md (needs-unblocked-web, T&F paywall). See
      sources/verification-queue.md (regenerated 2026-07-18). This is steady state, not a
      to-do list — recurring only in the sense that new pages may add markers; there is
      currently nothing to burn down.
- [x] [FIND] tier:T2 status:done (verified 2026-07-18) — the needs-new-source items this line
      named are all resolved: Cherokee/GSMS casino-dividend primary → research/great-smoky-
      mountains-casino-dividend.md; Letchworth empirical data → places/letchworth.md +
      narratives/community-creates-land-value.md; COST self-assessment evidence → the
      radical-markets research cluster (research/vickrey-counterspeculation-auctions.md,
      research/buterin-on-radical-markets.md, concepts/harberger-tax.md); symmetry/decrement
      objection steelman → objections/symmetry-decrement-objection.md (full page, not a stub).

### Public-domain texts program (sources/public-domain-texts.md; 12 texts/ pages live)
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-18 against sources/public-domain-
      texts.md, which is the ledger of record) — every title this line still listed as a
      "next target" is ingested: Mill *Principles* (sources/publicdomain/principles-of-
      political-economy.md, ledger-reconciled 2026-07-18 with a documented Laughlin-abridged-
      edition scoping decision), *Progress & Poverty* (texts/progress-and-poverty-full-
      text.md, ledger-reconciled 2026-07-18), *Garden Cities* (sources/publicdomain/garden-
      cities-of-to-morrow.md), Hoyt 1933 (sources/publicdomain/hoyt-100-years-chicago-land-
      values.md, 35,499 lines — supersedes the earlier "do NOT ingest yet" verdict). Pigou's
      *Economics of Welfare* was deliberately NOT ingested (a considered decision, not a gap):
      only the 1920 1st ed. is PD-clear, and its LVT-relevant ~15pp were extracted as quotes
      into research/pigou-land-taxation.md instead of a full `texts/`/`publicdomain/` page —
      see the ledger's own reasoning. *Life of Henry George* also confirmed reconciled. This
      program line can retire; any further PD acquisitions should open as a fresh line
      referencing sources/public-domain-texts.md directly.

---

## NEXT (pick up when a NOW lane clears)

- [x] [SYNTHESIZE] tier:T1 status:done (verified 2026-07-15, session 2z2oww) — the
      public-choice steelman shipped as objections/public-choice-critique.md (Buchanan/
      Brennan Leviathan + Tullock transitional-gains trap) with
      objections/rent-revenue-breeds-corruption.md beside it; objections dir now 37 pages.
- [x] [FIND] tier:T2 status:done (2026-07-18) — WS-TECH-RENTS lane COMPLETE, a-d + gated
      synthesis all shipped this session: (a) DSTs-as-tried →
      research/digital-services-taxes.md (UK/France/India/Canada record, Pillar One still
      unsigned); (b) attention/ad rents → research/maryland-digital-ad-tax.md (the Romer
      proposal page itself, research/romer-digital-advertising-tax.md, was found ALREADY
      shipped from an earlier wave — stale note, no duplication); (c) rent DISSOLUTION vs
      capture → research/tech-rent-dissolution-vs-capture.md (DMA fines/interop record vs
      US antitrust remedies); (d) is-it-rent diagnosis update → Furman/Korinek-Stiglitz/
      De Loecker all verified ALREADY Heavy-scanned (no-ops), but two genuinely new papers
      mined instead: research/korinek-vipra-ai-concentration.md and research/
      korinek-lockwood-ai-public-finance.md. THEN the gated synthesis (T1) landed on
      concepts/taxing-tech-rents.md: DST grade reconciled with Korinek-Lockwood's
      consumption-tax-like classification; new §6 AI-specific taxes (compute/token/robot)
      graded D-provisional; new §7 public equity stakes (SWF/windfall-clause/UBC) INCLUDED
      at B-minus with the fair-value-acquisition trap stated plainly. 863 pages at lane
      close, lint 0 errors.
- [x] [FIND] tier:T2 status:done (2026-07-18) — WS-GEOISM financial-rents & seigniorage
      domain sweep. Inventory found the domain already substantially built (Hudson,
      Bezemer×2, Philippon×2, Borio, Greenwood-Scharfstein, Bazot, Lapavitsas all had
      research/ pages; fire-sector.md and finance-growth-is-land-credit.md existed).
      Gaps filled: (1) Philippon (2015) unit-cost page — already existed, verified
      complete, no action needed. (2) Cochrane (2013) "Finance: Function Matters, Not
      Size" — was a Light-scanned registry row cited only as a footnote; read in full
      and given its own page `research/cochrane-finance-function-matters.md` (tier
      Important), the wiki's honest steelman for "finance's growth reflects genuine
      services, not rent," wired as `challenged_by` into
      problems/finance-growth-is-land-credit.md and into concepts/fire-sector.md.
      (3) Seigniorage — no coverage existed; assessed and accepted (Huber & Robertson's
      NEF report explicitly cites Mason Gaffney and models itself on Georgist land-rent
      logic — a genuine Georgism-adjacent gap, not scope creep). New page
      concepts/seigniorage.md, wired into bank-money-creation.md, positive-money.md,
      new-economics-foundation.md. Lint 0 errors/850→851 pages. Registry rows added
      (Huber-Robertson, Beneš-Kumhof) and Cochrane row upgraded Light→Heavy. **IP-rents
      remainder note was stale** — see correction below.
- [x] [FIND] tier:T2 status:done (2026-07-18) — WS-GEOISM IP-rents remainder:
      Boldrin-Levine and prize-vs-patent. Inventory found this note was stale: both
      research/boldrin-levine-against-intellectual-monopoly.md (Tier Important, Scan
      Depth Medium — thesis, ch.8's 23-study "weak or no evidence" finding, Watt's
      steam engine, the pharma chapter addressed head-on as the hardest case) and
      research/prizes-vs-patents.md (Wright 1983 mechanism-choice theory, Kremer 1998
      patent-buyout-then-public-domain, the pneumococcal AMC field result) already
      existed and were wired (commit 620c8e5, 2026-07-11) into concepts/ip-rents.md
      and objections/taxing-quasi-rents-kills-innovation.md's Response section, with
      registry rows present (3 rows, Scanned). Genuinely open piece was the
      instrument-comparison call: read concepts/taxing-tech-rents.md's five families
      and judged IP does NOT belong as a sixth family there — platform rent is a
      structural moat, patent rent exists only because a statute grants it, so the
      remedies act on different objects. Added a "Why Patents Aren't a Sixth Family
      Here" section to taxing-tech-rents.md explaining the call and cross-linking
      ip-rents/boldrin-levine/prizes-vs-patents, plus reciprocal See Also links both
      directions. Rent-gradient discipline verified present on both research pages
      (Schumpeterian objection given its due, pharma/hardest-case honestly flagged,
      no land-certainty bleed). Lint 0 errors.
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-15, session 2z2oww) —
      research/foldvary-reply-gochenour-caplan exists and is fully wired
      (bears_on: search-theoretic-critique + lvt-austrian-critique; registry row 515;
      abstract-only access honestly disclosed on the page — Springer paywalls the full text).
- [x] [EXPAND] tier:T2 status:done (verified 2026-07-16, session 2z2oww) — lvt-reduces-sprawl
      is at 6/5 supporters (COVERAGE gauge ✓; wave 21 completed it without flipping this line).
      Brueckner-Kim correctly lives in challenged_by (theoretical ambiguity result), Song-Zenou
      deliberately excluded (conventional-property-tax mechanism) — lane discipline verified
      against primaries.
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-18, session 2z2oww) —
      Doucet ACX de-referencing Parts 1 & 3 complete (see
      sources/doucet-acx-dereferencing.md, prior wave: 12 sources added, 5 rejected).
      landlords-outcome Ch. 21 cluster (Borge-Rattsø, Capozza-Green-Hendershott,
      Hilber 2017, Buettner, Choi-Sjoquist) now 5/5 de-referenced to primary text:
      3 already had dedicated pages from an earlier wave; Buettner and Choi-Sjoquist
      full texts located this wave via gwern.net's Georgism archive and read in full.
      Choi-Sjoquist promoted from an abstract-only cluster-page row to its own page,
      research/choi-sjoquist-atlanta-lvt-cge.md (revenue-neutral-rate figures with an
      honestly flagged source-internal inconsistency, the 18–19%-of-revenue welfare
      gain vs. DiMasi's 6.6%, and a new progressivity-across-income-groups result).
      Buettner's page deepened from abstract-only to the full 675-municipality
      Baden-Württemberg regression results. See addendum in
      sources/doucet-acx-dereferencing.md for the full ledger. Lint 0 errors.
- [x] [FIND] tier:T2 status:done (verified 2026-07-16) — research/raley-citizens-dividend
      candidate already verified and shipped: author/venue confirmed against the primary PDF
      (Prof. Bill Raley, Hanyang University School of Law, "The Citizen's Dividend," 18th BIEN
      Congress, Tampere, Finland, Aug 2018; abstract, Hanyang affiliation, and Locke-Paine-George
      quotes cross-checked against the archived PDF text — grey literature, not peer-reviewed,
      correctly tiered `supplementary`). Page exists, wired into concepts/citizens-dividend.md
      (body sentence + list item + numbered source), and has registry.csv row 516. No further
      action needed.
- [~] [EXPAND] tier:T3 status:recurring — mechanical debt, batched: annotate unannotated
      Sources (~25/wave, oldest pages first); thin-article burn-down (3–5/wave by inbound
      links); trim/attribute over-cap quotes. **CORRECTION (2026-07-18): the "UPDATE
      places/british-columbia.md stale SVT rates" sub-item was wrong** —
      places/british-columbia.md already carries the current 2026 1%/3% SVT rates with a
      sound gov.bc.ca cite (independently re-verified by fresh fetch 2026-07-18, wave
      "Gloudemans LVT feasibility papers + BC SVT rate check"); it was vancouver.md, not
      british-columbia.md, that this note had backwards — vancouver.md never carried SVT
      rate figures itself, it correctly defers to the BC page. No edit needed on either
      page. **Batch shipped 2026-07-18** (wave "T3 mechanical debt batch"): 23 Source
      annotations across 15 most-neglected pages (1 honestly left unannotated, role not
      determinable from page text); 4 thin articles expanded from material already in the
      repo — henry-george-theorem (358→749 words), rent-seeking (346→802),
      split-rate-taxation (322→632), 1909-peoples-budget (355→673). ~400 pages from later
      cohorts still remain for future recurring batches; over-cap quote trimming untouched
      this round.
- [x] [EXPAND] tier:T2 status:done (2026-07-18) — cohesion items from the 2026-07-04 audit:
      BC/Vancouver scope split is DONE (executed in the 2026-07-11 addendum wave —
      british-columbia.md carries province/SVT context, vancouver.md carries city
      history/EHT, each cross-linking to the other for its complementary scope;
      re-confirmed live 2026-07-18 while checking the SVT rates above). **Terminology
      normalization pass shipped 2026-07-18** (wave "cohesion terminology-normalization
      pass"): wiki-wide grep audit of citizen's dividend / 18-year cycle / single-tax
      variants against the house style already ruled in EDITORIAL.md §Terminology
      (2026-07-11) found the corpus already ~98% compliant. 10 mechanical fixes across
      8 files: 5 stray "Citizen's Dividend" mid-sentence capitals (concepts/benefits.md,
      3x in sources/books/summaries/land-is-a-big-deal-research-summary.md,
      books/land-is-a-big-deal.md) normalized to lowercase; 5 single-tax casing/hyphenation
      fixes (places/denmark.md, research/doucet-does-georgism-work.md x2,
      organizations/commonwealth-land-party.md, people/william-s-uren.md, one summary
      table cell). 18-year cycle family needed zero content fixes — 18.6-year is already
      correctly gated to Anderson-attributed claims throughout, with explicit sourcing
      caveats already in place. EDITORIAL.md §Terminology extended with the audit findings
      and the "18-year land cycle" vs "property cycle" distinction so future waves don't
      re-litigate. Lint: 0 errors, 31 warnings (unchanged from baseline). This item is
      now fully closed — both halves done.
- [x] [EXPAND] tier:T3 status:done (2026-07-18) — stub-queue leftovers, wave "stub-queue
      leftovers (3 backfills created, 4 honest skips)": all three NAMED candidates
      (concepts/sector-model, margin-of-production, progress-and-poverty-institute) turned
      out to ALREADY EXIST fully written — stale backlog notes (progress-and-poverty-
      institute was below the accept bar at 1 inbound link and got wired to 4). Real output
      = the lloyd-george/BC backfill candidates, accept-bar-tested one by one: CREATED
      people/henry-george-jr.md, organizations/bc-assessment-authority.md,
      events/parliament-act-1911.md (5 inbound, consolidating near-duplicate passages).
      SKIPPED with reasons: 1913-bc-crash (would duplicate vancouver/l-d-taylor coverage),
      land-enquiry-committee (1 substantive mention, fails bar), 1925-green-book
      (single-page mention only), balfour (all 5 mentions tangential).
- [x] [SYNTHESIZE] tier:T1 status:done 2026-07-17 — public-choice "government will waste
      the rent": folded into objections/public-choice-critique.md (which already carried
      the Leviathan side) as objection prong 4 (Buchanan's Level-2/3 budget rent-seeking +
      Niskanen) and response move 5 (Buchanan's own nondifferential-distribution escape
      valve = the dividend design; fiscal-illusion visibility). A separate page would have
      duplicated the existing one.
- [x] [FIND] tier:T2 status:done (verified 2026-07-18; also recorded in the 2026-07-11
      addendum below as "WS-GEOISM complete" but never checked off here) — WS-TECH-RENTS
      remaining discovery all shipped: (a) DSTs-as-tried → research/digital-services-tax-
      incidence.md; (b) attention/ad rents → research/romer-digital-advertising-tax.md;
      (c) rent dissolution vs capture → research/dma-interoperability-dissolution.md;
      (d) is-it-rent diagnosis update → research/furman-review-digital-competition.md +
      research/korinek-stiglitz-ai-rents.md. Gated synthesis also live: concepts/taxing-
      tech-rents.md (instrument comparison).
- [x] [FIND] tier:T2 status:done (verified 2026-07-18; same stale-checkbox situation as
      above) — WS-GEOISM domain sweep complete: financial rents & seigniorage →
      research/bezemer-hudson-finance-is-not-the-economy.md, research/borio-financial-
      cycle.md, research/philippon-great-reversal.md, research/philippon-finance-
      efficiency.md; IP-rents remainder → research/boldrin-levine-against-intellectual-
      monopoly.md, research/prizes-vs-patents.md. concepts/data-rents.md already live.
- [x] [READ&MINE] tier:T2 status:done (pre-2026-07-17, confirmed this date) —
      research/foldvary-reply-gochenour-caplan exists (abstract-sourced, honestly flagged);
      full text re-confirmed paywall-blocked everywhere 2026-07-17 (foldvary.net is
      domain-squatted; bepress discontinued; SSRN/RG bot-gated). Institutional access only.
- [x] [EXPAND] tier:T2 status:done (stale item, closed 2026-07-17) — lvt-reduces-sprawl
      gauge already at 6/5; brueckner-kim exists as research/brueckner-kim-sprawl.md,
      correctly wired as challenged_by (theoretical ambiguity); McGrath 2005 already in
      supported_by. No work was needed.
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-18 against sources/inbox/T1-TODO-
      doucet-parts-1-3-dereferencing.md, the citation-ledger audit itself) — de-referencing
      is done and its own top-ranked MISSING shortlist is now ingested: AEI Land Price
      Indicators → research/aei-land-price-indicators.md, Bencure iLVM →
      research/bencure-ilvm-baybay-philippines.md, Saez-Zucman → research/saez-zucman-
      wealth-inequality.md, Barr-Smith-Kulkarni → research/barr-smith-kulkarni-manhattan-
      land.md, Kolbe adaptive-weights companion + Artola Blanco Spain + McKinsey balance
      sheet all have registry rows. landlords-outcome Ch. 21 cluster complete: Borge-Rattsø,
      Capozza-Green-Hendershott, Hilber (hilber-capitalization-synthesis.md + hilber-
      vermeulen-england-supply.md), Buettner, and Choi-Sjoquist (research/site-value-ge-
      simulations.md) all exist. Remaining tail is low-value registry-rows-only per the
      TODO file's own tail list (Yalpir & Unel, Kilić, Raslanas, Aragonés-Beltrán, Xue,
      Kettani) — not worth a dedicated wave; move sources/inbox/T1-TODO-doucet-parts-1-3-
      dereferencing.md to consumed/ next time inbox/ is touched.
- [x] [FIND] tier:T2 status:done (verified 2026-07-18) — research/raley-citizens-dividend.md
      exists and is wired (see concepts/citizens-dividend.md, narratives/citizens-dividend-
      narrative.md).
- [x] [EXPAND] tier:T3 status:done (verified 2026-07-18, recurring — recheck each wave) —
      mechanical debt is at zero right now: `python3 scripts/lint_wiki.py` shows 0 "not
      annotated" Sources warnings, 0 thin-article warnings, 0 quote-cap warnings (11 total
      warnings, all unrelated — banned-certainty words + the 2 live VERIFY markers). BC SVT
      rates sub-item already closed per the note kept here. Since this is explicitly a
      recurring/batched debt category rather than a one-shot deliverable, it isn't "gone"
      forever — flag it again if a future lint run shows nonzero counts.
- [x] [EXPAND] tier:T2 status:done (verified 2026-07-18) — both cohesion items closed:
      BC/Vancouver scope split executed (research/vancouver-empty-homes-tax.md +
      places/vancouver + places/british-columbia now split per the 2026-07-11 addendum
      below); terminology normalization ruled and in force (EDITORIAL.md §6 "Terminology
      (house style, ruled 2026-07-11)" — citizen's dividend / single-tax / 18-year-cycle
      forms all specified).
- [x] [EXPAND] tier:T3 status:done (verified 2026-07-18) — all three named stubs backfilled:
      concepts/sector-model.md (118 lines, stub:false), concepts/margin-of-production.md
      (110 lines, stub:false), organizations/progress-and-poverty-institute.md (backfilled
      per LOOPLOG 2026-07-06). "Candidate events/orgs from the lloyd-george/BC backfills" is
      too vague to verify against a specific artifact — left as CANNOT VERIFY; if this is
      still a live idea it needs a named candidate list to be actionable.

---

## GATED / PARKED (surface these, don't chase)

- ~~Phase 3 directory split~~ EXECUTED 2026-07-10 on Floyd's sign-off (`outcomes/` → `problems/` + `benefits/`, indexes at /wiki/problems/ + /wiki/benefits/, lint + scripts + EDITORIAL updated). Old line kept for record:
- **Phase 3 directory split** (`outcomes/` → `problems/` + `benefits/`, redirects, inbound
  link rewrite, registry/inventory rebuild) — **GATED on Floyd's sign-off** of the Phase-1
  grouping. Do not start early; the split touches 400+ pages of links.
- **learning-paths** — **PARKED by Floyd.** Do not start.
- **Provenance attestation** (books/economic-theory-in-retrospect, books/rethinking-
  economics-land-housing) — **still genuinely blocked; THIS ENTRY IS NOW THE ONLY RECORD.**
  On 2026-09-19 the irregularity audit removed the `[BLOCKED — legal provenance
  attestation...]` markers from both pages' reader-facing Origin lines (EDITORIAL §4b: work
  items do not publish). The underlying condition is unchanged: the delivering agent named a
  prohibited acquisition source for each electronic copy in Floyd's private archive
  (`/Users/OpenClaw/wiki-books/`), so per the free/legal-sources rule no deeper scan or
  re-extraction from either file may be reused until Floyd confirms a legitimately owned or
  licensed copy. Content accuracy is not in question — the Blaug quotations are corroborated
  verbatim against Cleveland (2004) in *AJES*, and the Ryan-Collins page's facts rest on
  publicly accessible material. Only Floyd can clear the attestation. Note: Rothstein *Color of Law* (justice page 12,
  narratives/land-and-the-black-white-wealth-gap.md) is now cited via secondary sourcing —
  the full book is still wanted for deeper mining but isn't blocking the page.
- **needs-book-copy channel — now 1 marker, not 8** (re-verified 2026-07-18 against
  sources/verification-queue.md: only research/giovannoni-labor-share-decomposition.md).
  The broader wanted-books DEEPEN-SCAN wishlist (sources/wanted-books.md, ~20 titles across
  3 tiers) is separate and still substantially open — unblock as Floyd supplies copies;
  spawn one [READ&MINE] per title as they land.
- **needs-unblocked-web channel — now 1 marker, not 23** (re-verified 2026-07-18: only
  research/august-rental-financialization.md, T&F paywall). Exa people-enrichment sweep
  status unchanged — proxy allowlist (api.exa.ai, ssrn, nber, worldbank, etc.) or route via
  Hermes.
- **Hermes lane — now 2 items, not 31** (re-verified 2026-07-18 against sources/hermes-
  workorder.md, regenerated same day: the 2 needs-book-copy/needs-unblocked-web items above,
  routed there because only Hermes's environment can reach them). T1 reviews deliveries
  against provenance rules before merge.
- **progress.org full scan** — blocked on Ghost Content API key or allowlist (TOP-16
  triage is COMPLETE 16/16). **gameofrent.com + Progress & Poverty Substack** — future
  loops per Floyd, do not scan yet.
- **Registry one-time import from the old master Sheet** — needs Floyd to share the CSV
  once; low priority (repo registry + dated exports are the registry of record).

---


### Late-shift addendum (2026-07-10 evening, T1)

Everything in the NOW lanes above completed or advanced this evening; verified state at close:

- **Phase 2 COMPLETE and Phase 3 EXECUTED** (Floyd sign-off): `outcomes/` split into
  `problems/` (13) + `benefits/` (15); indexes live at `/wiki/problems/` + `/wiki/benefits/`;
  lint + all scripts + EDITORIAL updated. First Ghost sync will create the
  `wiki-problems`/`wiki-benefits` tags.
- **Justice pair live** (T1 line-reviewed): land-justice-and-indigenous-reconciliation,
  land-and-the-black-white-wealth-gap.
- **Objections build-out complete**: public-choice-critique added (14 objection pages).
- **VERIFY burn-down**: raw wiki-dir marker count 55 at close (121 at queue regen this
  afternoon; ~660 campaign start). Actionable tail exhausted — the remainder is honest
  blocks (paywalled/print/owner-input/2026-calendar-gated).
- **Corrections propagated this shift**: Bakker (2023) mischaracterization fixed wiki-wide
  (measurement, not misallocation); Tullock/England attribution corrected (Olson framework);
  Harrison/Busey chapter fix; Goldman paraphrase-as-quote; fabricated "Andelson 1991
  biography" removed; Ozdilek author fix; Paine pension age 50 (not 55); Ralston-Nolan
  = H.R. 12397; Doucet's Almy/Hefferan-Boyd figure conflations flagged on the new pages.
- **PD program**: 5 new full texts this shift — Life of Henry George (books+publicdomain),
  Agrarian Justice (upgraded, tables rebuilt), Saratoga George-Seligman exchange,
  Deportations Delirium (books+publicdomain, via Harvard IIIF), Irish Land Question
  full proofread (~130 fixes). In flight at close: Johnson 1914 critique, Limehouse 1909.
- **Research ingests**: WS-TECH-RENTS cluster complete (5 pages incl. Korinek-Stiglitz AI
  rents + DMA); financial-rents (Greenwood-Scharfstein, Bazot); mass-appraisal trio
  (Kolbe/Almy/Hefferan-Boyd — Doucet Part-3 gap closed); Hornbeck-Moretti (double-edged,
  wired honestly); Kuminoff-Pope + Hudson (measurement cluster).
- **SPN sweep**: 176/~330 registry URLs archived at close; resumable
  (scripts/spn_sweep.sh, log sources/exports/spn-sweep.log).
- **Floyd-only items surfaced**: CWC founding date/legal form; Ryan-Collins + Blaug
  provenance attestations; the CWC Table 5 "24% HGFC royalty" appears to be a
  back-calculation (fn 32 sourceless) — his paper, his call.

## DONE this shift (2026-07-10) — retired from the queue

- **Phase 1 of the problems/benefits split** (commit 8ecde77): `claim_type: problem|benefit`
  on all 20 outcomes pages; reader indexes `/wiki/problems/` + `/wiki/benefits/`
  live; lint rule active (outcomes missing claim_type = ERROR); EDITORIAL §5b written.
- **sources/verification-queue.md regenerated**: 121 markers (raw `grep -rc '\[VERIFY'`
  across all .md is 214, but ~90 of those live in meta files — inbox reports, LOOPLOG,
  this file — the queue script's wiki-page count is the real number). Waves 9–11 resolved
  ~20 markers incl. Banzhaf-Lavery, Schularick, Hamilton/Foldvary, Clark, Ely; **fabricated
  Alaska PFD poverty figures purged from 4 pages** (Goldsmith correction now the cited line).
- **Old-backlog items verified shipped and retired**: objections 9→13 (credit-cycles,
  homevoter, revenue-insufficiency, transition-shock, assessment steelmen all live);
  WS-TECH-RENTS follow-up research pages (meade-report, schwerhoff ×2); concepts/
  public-land-leasing + concepts/data-rents backfilled; texts/ program at 12 pages
  (Agrarian Justice → Crime of Poverty → Irish Land Question → People's Budget cluster …);
  people waves from PR #14 book scanning (10 of 14 author pages live); spectrum/congestion/
  resource/carbon FINDs (geoism table has 5 evidenced rent domains); TOP-16 16/16; all 10
  Hermes w1 discovery reports triaged and consumed.
- **SPN Wayback sweep script** added (scripts/spn_sweep.sh — link-rot insurance).

## Addendum — loop session 2026-07-11 (waves 1–5 on claude/wiki-loop-2026-07-11)

**Done (see wave commits 75b4503 / 620c8e5 / 46a806b / ed8f40b + this one):** taxing-tech-rents
synthesis; finance-rents + IP-rents lanes CLOSED (WS-GEOISM complete); landlords page 10/5;
Doucet Parts 1&3 de-referenced + shortlist ingested; GSMS casino-dividend primary; symmetry-
decrement objection steelman; BC/Vancouver scope split + vancouver-empty-homes-tax (EHT 3%,
never 5% — the 5% was reversed May 2023 pre-levy); Feldstein-1977/Tideman-2002 incidence pair;
Wertzuwachssteuer + Kiautschou→Sun lineage (Silagi-sourced, caveated); site-value GE cluster;
mohammad-rail 7 markers resolved via the Imperial PhD-thesis route; terminology house style
ruled (EDITORIAL §6). **PD program:** Garden Cities (43.7k w), Progress & Poverty (177k w,
Memorial Ed. 1898), **Wealth of Nations (381.9k w, Georgist-lens book page)** all in
sources/publicdomain/.

**New queue items:**
- [x] [READ&MINE] tier:T2 status:done 2026-07-18 — DEEPEN-SCAN Progress & Poverty executed:
      Book-by-Book scout mapped all 10 Books against existing coverage; four T1-approved
      enrichments shipped (Bk IX -> benefits/taxing-land-raises-productivity; Bk VI Ch I
      six-way rival-remedies critique -> objections/nationalization-solves-the-land-problem;
      Bk VII Ch III no-compensation position, paired with Mill's design ->
      objections/lvt-transition-wealth-shock; Bk I -> concepts/wages-fund-doctrine
      stub-to-full upgrade). Registry Scan Depth bumped Medium -> Heavy. Scout's do-NOT-do
      list honored (Bk III interest theory, Bk IV granularity, Bk VII history, Conclusion).
- [ ] [SYNTHESIZE] tier:T1 status:blocked-on-Floyd — the one remaining P&P gap: Book X
      (Law of Human Progress — association+equality theory of civilization, Rome analogy)
      has zero wiki footprint. It is George's most speculative, least evidential material;
      a concepts/law-of-human-progress page is a legitimate but discretionary addition.
      FLOYD'S CALL whether the wiki should carry it.
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-18) — DEEPEN-SCAN Wealth of Nations:
      the named candidate (Smith on primogeniture/entails, Book III Ch. II) is mined and
      verified verbatim into people/adam-smith.md and concepts/land-monopoly.md (both note
      "verified verbatim against the repo-hosted text 2026-07-11/12"). Registry Scan Depth
      is Heavy. Beyond Book I/III/V (this line's ask), no further systematic gap identified.
- [x] [SYNTHESIZE] tier:T3 status:done (verified 2026-07-18) — concepts/canons-of-taxation.md
      exists (stub:false).
- [x] [FIND] tier:T2 status:done (verified 2026-07-18) — all three now registered and wired
      into problems/land-rent-could-fund-government.md: Steven Cord (registry.csv row 570),
      Ebeling (row 571), PLACES Lab (row 572); people/steven-cord.md and organizations/
      places-lab.md also exist.
- [x] [VERIFY] tier:T1 status:done/steady-state (verified 2026-07-18) — needs-book-copy is
      down to 1 (not 6; Daniel Francis L.D. Taylor bio no longer listed there — people/l-d-
      taylor.md exists and covers the subject from other sources); Foldvary-reply Springer
      paywall still genuinely blocked (unchanged, see NEXT section above); natural-common-
      wealth independent assessment → research/natural-common-wealth-economic-rent-
      canada.md exists.
- SPN sweep: retry pass running (first pass 163 archived / 205 retryable overload fails).
      [Not re-verified this pass — no current SPN sweep log checked; leave as-is, low stakes.]
- [x] [READ&MINE] tier:T2 status:done (verified 2026-07-18 against sources/public-domain-
      texts.md) — Hoyt ingested: sources/publicdomain/hoyt-100-years-chicago-land-values.md
      (35,499 lines), ledger-reconciled 2026-07-18.

## Steady state — end of loop session 2026-07-11 (16 waves)
All workable queues cleared. What remains needs inputs beyond this environment:
- [ ] [VERIFY] tier:Floyd — book-copy channel: **re-verified 2026-07-18, this list is stale.**
      Current sources/wanted-books.md still wants (unstruck): Harrison *Power in the Land*
      pagination detail, Reid *Secondary Banking Crisis*, Cannon *Land Boomers*, Jackson
      *Crabgrass Frontier*, Samuelson *Economics* editions, Barnes *Who Owns the Sky?*.
      Widerquist-Howard PFD volume got a partial unblock (Ch. 12 obtained 2026-07-14 via a
      contributor PDF; Goldsmith's central Ch. gap still open). Daniel Francis L.D. Taylor
      biography specifically is no longer needed as a blocker — people/l-d-taylor.md exists,
      built from other sources. Genuinely still Floyd-gated; not actionable by scouting.
- [ ] [VERIFY] tier:Floyd — institutional access: Foldvary RAE 27(4) reply full text (still
      paywalled, re-verified 2026-07-18) and Cunningham JUE regression tables (still
      paywalled, research/cunningham-seattle-options.md documents the exhausted attempt) both
      still open. Light JUH 2010 — no page or registry row found for this title; unclear if
      it was ever started. Genuinely still Floyd-gated.
- [~] [VERIFY] status:calendar-gated — **partially resolved 2026-07-18:** the Oxford Review
      cycle piece is no longer calendar-gated — research/oxford-review-george-2025.md exists,
      fully ingested, no VERIFY markers, wired to objections/progress-and-poverty-outdated.md.
      Still genuinely gated: Duggan Michigan governor race (Nov 2026, hasn't happened yet) for
      the Detroit LVT revival; other 2026-forecast/year-end markers.
- [x] Publishing: status:done (verified 2026-07-18) — claude/wiki-loop-2026-07-11 was merged
      long ago; repo is now well past that state (834 pages, Ghost fully deployed through
      2026-07-15 per the RESUME HERE block above). This line is obsolete.

### Wave-20 flags (2026-07-12, next-wave review)
- DONE (same day): kolbe-berlin-land-value-map and barr-manhattan-land-values were Doucet-discovery duplicate stubs of the fuller verified pages (kolbe-berlin-land-value-appraisal, barr-smith-kulkarni-manhattan-land); folded, links repointed, registry repointed. The Barr stub also carried a $1.74T transposition of the verified $1.47T figure — corrected at the repointed link.

### Phase 2: legacy-article interlinking (planned 2026-07-12, Floyd approved "do it all"; starts after merge+publish)
608 published non-wiki articles on progress.org (2006-05 to 2026-06, still active). Plan:
1. **Tagging pass** (agents, read-only inventory then Ghost API tag updates): classify each article against the wiki topic taxonomy (align to wiki-research-* subcategories + portal topics); add topic tags. No content edits.
2. **Theme block** (needs Floyd/theme access OR per-article footer alternative): "From the Georgism Wiki" block rendering 3-5 wiki entries by shared tag. If theme editing is out of scope, fall back to API-inserted footer cards on the top-traffic slice only.
3. **In-text editorial links** (top ~50-100 articles by traffic/recency): 2-4 contextual /wiki/ links per article, inserted via Admin API with ?source=html; every edit diff-reviewed before update.
4. Reverse links: wiki pages may cite legacy articles as commentary/further reading only (never as evidence).
Ghost API state: 771 wiki posts published; next full sync adds guides/ + wave-21/22 pages (790 total) and needs the three stray unpublishes (kolbe-berlin-land-value-map, barr-manhattan-land-values, feldstein-1977-incidence-pure-rent).

### Phase 2 status (2026-07-12 evening)
- Tagging: DONE — 413/608 legacy articles tagged with wiki-research-* topics (georgism 151, lvt 136, finance 66, inequality 55, resources 44, urban 23, housing 22); 195 off-topic left untagged. Verified on-server, existing tags preserved.
- In-text wiki links: DONE for the top-100 slice — 87 articles edited (10 pilot + 42 batch A + 35 batch B), 284 links, every edit byte-identical lexical roundtrip + live-verified at /articles/<slug>/. Snapshots in session scratchpad (pilot-snapshots/, scale-snapshots/, scale-snapshots-b/). Method: lexical link-node surgery (scripts lexedit.py/scaleedit.py/deepdiff.py in session scratchpad — recreate from this description if scratchpad is gone: mirror link-node schema from real nodes, split text runs, PUT lexical without source param, deep-diff, restore on drift).
- FINDING: posts published ~2021 and earlier have lexical=null (HTML-only). The lexical method cannot edit them; extending in-text links to the older ~300 tagged articles would need the ?source=html path (roundtrip degradation risk — test on one sacrificial article first) or can simply be left to the theme block.
- Theme block: paste-ready install guide delivered to Floyd (from-the-wiki-theme-block.md); requires his Ghost admin (integration key cannot manage themes). Nav item "Wiki" -> /wiki/start-here/ also recommended, also Floyd-manual.
- Ghost admin manual queue (Floyd): install theme block; add nav item; hard-delete 4 drafts (_framework, kolbe-berlin-land-value-map, barr-manhattan-land-values, feldstein-1977-incidence-pure-rent) + empty "Outcomes" tag.

## Addendum — Slack deep-scan triage session 2026-07-14 (issue #24, branch claude/slack-research-triage-udw74p)

**Processed this session (wave 29):**
- Triaged all **516** candidates from `sources/slack-research-candidates.json`:
  **74 TIER-1** (academic/gov policy) · **117 TIER-2** (think-tank/long-form) ·
  **263 TIER-3** (news briefs — not registry-worthy) · **49 SKIP** (dupes, mirrors of
  already-ingested sources, homepages, ephemeral/social, 1 sci-hub). Per-URL map committed:
  `sources/slack-research-triage-2026-07-14.json`. 12 confirmed-dead URLs carried as
  "Dead link"; 2 dead+unidentifiable OECD numeric PDFs dropped.
- Registry: **+196 rows** (191 triage + 5 sources used by new entries), 10 rows corrected/flipped
  to Scanned. Dated export refreshed.
- **10 research/ entries shipped** (T2-drafted, T1-reviewed, all sources fetched):
  brown-land-speculation-lvt · cohen-coughlin-two-rate-taxation ·
  mintz-chen-capturing-resource-rents · dachis-buyers-beware-housing-barriers ·
  forget-mincome-town-with-no-poverty · bc-basic-income-panel-final-report ·
  pbo-guaranteed-basic-income-costing · openai-industrial-policy-intelligence-age ·
  imf-gen-ai-future-of-work · baunsgaard-vernon-windfall-profits.
  Claim-lane wiring: lvt-dampens-land-speculation +1 support; resource-rent-capture-works +2;
  rent-targeting-taxes-reduce-debt-bias +1; housing-unaffordability-is-a-land-problem +1;
  rent-dividends-reduce-poverty +1 challenger (BC panel); quasi-rents objection steelman +2;
  land-speculation-is-productive response +1; 5 concept pages enriched.

**Remaining / queued:**
- [x] [READ&MINE] tier:T2 status:done — **Loop wave 30 SHIPPED 2026-07-15** (12 entries + the
      universal-vs-targeted objection page + 12 dead-link repairs; see LOOPLOG). ~46 TIER-1 rows
      remain "Not scanned" — mostly StatCan data releases and reference documents that stay
      registry-only by design; genuine entry candidates left after Floyd's 2026-07-15 UBI scope
      ruling (EDITORIAL §0 — pure redistributive UBI struck from the queue: Clavet-Duclos-Lacroix,
      Corsica, JEC 1968, Senate Pate, IRPP BI volumes): Hope-Limberg tax-cuts-for-the-rich ·
      SWAY LVT/wealth-tax realist review (retitled in registry) · Fossum Petro-Canada (needs books/
      treatment) · Carney future-of-work speech · Walks Toronto polarization · Brown JPE follow-ups.
- [x] [REVIEW] tier:Floyd status:done — **UBI scope ruling, disposition RESOLVED** (Floyd,
      2026-07-15): namibia-big-pilot and de-schutter-poverty-beyond-growth DELETED on owner
      instruction (wiring unwound; registry rows retained as unscanned supplementary; Osterkamp
      companion rows dropped). Forget/BC-panel/PBO/World-Bank pages kept — wired as evidence on
      rent-dividend claims and the universal-vs-targeted objection. Future waves apply the rule
      at triage (TIER-2 wave: skip UBI items without a rent/commons tie).
- [~] [READ&MINE] tier:T3 status:in-progress claimed:claude/slack-research-triage-udw74p (2026-07-15) — **Slack TIER-2 citation wave** (scope-filtered per
      EDITORIAL UBI rule). Batch 1 done 2026-07-15 (SWF proposals landscape ×5, US LVT activity ×2 —
      7 rows Referenced). Remaining ~100 rows: work through by target page, citing only where the
      delta rule is satisfied and the rent/commons tie is real; skip pure-UBI and news-brief items
      (registry rows suffice). Candidates parked as future research entries rather than citations:
      PPI land-value-taxes-in-college-towns reports; the NYC 1920s new-building tax exemption
      episode (morehousing post is navigation-tier — needs primary sources).
- [x] [PROBLEM-BUILD/OBJECTION] tier:T1 status:done (Wave 30, 2026-07-15, verified 2026-07-18)
      — **objections/ubi-targeting-efficiency gap** closed: objections/universal-transfers-
      are-inefficient.md exists, steelmanned from the BC panel's 1,640 simulations exactly as
      asked, with both Woo's fixed-budget-framing critique and Forget's response wired in.
- [x] [VERIFY] tier:T2 status:done (resolved 2026-07-17, verified 2026-07-18) — the 8.5%
      hospitalization figure is independently corroborated via two non-BC-panel channels
      (IDEAS/RePEc published abstract + Green 2022's direct pagination-cited quotation of
      Forget 2011) — see research/forget-mincome-town-with-no-poverty.md's own "resolved on
      that basis" note. The utppublishing.com 403 is still up (re-checked), so this is
      resolved by independent corroboration, not primary-text access — flagged as such
      on-page; a first-hand read is still preferable if the paywall ever clears.
- [x] [BULK] tier:T3 status:done (Wave 30, 2026-07-15, verified 2026-07-18) — all 12 dead
      links repaired with verified-200 mirrors (per LOOPLOG's Wave 30 entry); registry.csv
      currently shows **0 dead links** (confirmed against the RESUME HERE block's own
      "registry 1,098 rows, 0 dead links" state).

**Skipped (with reasons, machine-readable in the triage JSON):** 13 already-ingested mirrors
(Jones-Marinescu WP, Goodhart-stimulus ×2, Schwerhoff ×2, Haughwout, DØRS, OECD WP620, England AJES,
Capitalism 3.0, Paine, Ricardo, Goldsmith ×2, Guettabi, Flomenhoft Vermont, Noah Smith) · 9 truncated
Slack-ellipsis URLs · 5 archive wrappers · 7 homepages/portals · 6 in-list dupes · ephemeral
attachments (Trello/Mailchimp) · petitions · 1 sci-hub link (EDITORIAL free/legal rule) · social/profile pages.

---

## Reconciliation pass, 2026-07-18 (T2 worker, BACKLOG.md-only — closes out the file-rot problem)

Audited every `[ ]`/`[~]` item in NOW, NEXT, and GATED/PARKED (plus the addendum logs strung
below them, which carry just as many stale checkboxes) against the actual repo: lint output,
LOOPLOG.md, sources/registry.csv, sources/verification-queue.md, sources/public-domain-texts.md,
sources/wanted-books.md, sources/hermes-workorder.md, and direct file/grep checks for the
artifact each item implied.

**Counts:** ~34 open items audited · **24 marked done** (file/registry/LOOPLOG evidence found)
· 5 left genuinely open (refreshed with current details) · 2 marked partial · 1 line judged
unverifiable-as-written (too vague to check against an artifact) · 1 line left untouched as
another session's active claim (Slack TIER-2 wave, udw74p).

**What's genuinely still open — the real next-wave menu:**
1. **DEEPEN-SCAN Progress & Poverty** to Heavy scan depth (full text is in, systematic mining
   into new argument pages is not) — NEXT section.
2. **Provenance attestations** for books/economic-theory-in-retrospect and books/rethinking-
   economics-land-housing — blocked on Floyd confirming a legitimately owned/licensed copy;
   not scoutable.
3. **wanted-books.md tier-1/2/3 wishlist** (~20 titles) — Floyd-gated book supply, not scoutable.
4. **Institutional-access channel** — Foldvary RAE 27(4) full reply text, Cunningham JUE
   regression tables, Light JUH 2010 (status unclear, possibly never started) — Floyd-gated.
5. **Duggan Michigan governor race** (Nov 2026, hasn't happened) and other 2026 year-end
   calendar-gated markers.
6. Everything already flagged GATED/PARKED by Floyd (learning-paths, Phase 3 split docs,
   registry Sheet import, gameofrent.com/P&P Substack scans) — unchanged, still correctly gated.

**Surprising finding:** the rot runs both directions. Most stale items were quietly finished
(problems/benefits Phase 2, both WS-TECH-RENTS/WS-GEOISM sweeps, the Doucet de-referencing
cluster, the UBI-targeting-efficiency objection page, the dead-link mirror hunt) but never
checked off — but a few *counts* were stale in the other direction too: the GATED/PARKED
section's needs-book-copy and needs-unblocked-web marker counts (8 and 23) were each roughly
an order of magnitude too high; the real current counts are 1 and 1. The Hermes lane's "31
items" is now 2. None of this reflects badly on prior sessions — the queue-regeneration scripts
(`verification_queue.py`) run fresh each time and the file was simply never re-synced against
their output.
