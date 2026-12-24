# Hyderabad Electoral Analysis, 1999–2023

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Data: Election Commission](https://img.shields.io/badge/Data-Election%20Commission-blue.svg)](https://eci.gov.in/)

Vote-share trends across five old-city assembly constituencies in Hyderabad district, over six election cycles.

**[Open the interactive report →](https://varnasr.github.io/Hyderabad-Electoral-Analysis/)** · [The data](Data/HYD-DIST-RESULTS.csv) · [Methodology and limits](METHODOLOGY.md)

---

## What this is

A single dataset and a single-page interactive report tracking party vote share in **Bahadurpura, Chandrayangutta, Charminar, Malakpet and Yakutpura** across the assembly elections of **1999, 2004, 2009, 2014, 2018 and 2023**.

Parties tracked: **AIMIM, TDP, MBT, INC, BJP, and TRS/BRS**.

That is the whole scope. It is a descriptive vote-share series — useful for seeing how competition in these seats has changed, and for pointing at a specific number in an argument.

There is also a second dataset and a written analysis: **[ANALYSIS.md](ANALYSIS.md) — sustained representation, sustained poverty**, pairing the electoral record with Census 2011 ward-level amenity and asset data for all 108 GHMC wards in Hyderabad district.

The central comparison: **the old city's deficit is in how its households live, not in what was built for them.** On cooking fuel, banking, internet and vehicle ownership the old city sits far behind the rest of its district, every gap significant at p < 0.0001. On water, drainage and sanitation it is level, and on two measures marginally ahead. The parity matters because it removes the easiest explanation — these are not neglected neighbourhoods that were denied services; they are fully serviced neighbourhoods that stayed poor.

## What this is *not*

**Not a causal analysis.** It shows what vote shares were and what household conditions were, not why either. Nothing here identifies the effect of representation on anything — and it cannot, because there is almost no variation in representation to exploit. AIMIM has led every contest it entered; the only two it did not lead are Malakpet in 1999 (BJP, 53.2%) and 2004 (INC, 52.1%), both cycles in which it fielded no candidate. Two contests in one seat, both before the delimitation, is not an identification strategy. [METHODOLOGY.md](METHODOLOGY.md) sets out exactly what the comparison can and cannot support, and is worth reading before quoting any of it.

**Not an infrastructure-denial argument.** An earlier version of this repository was described as a "voting patterns and public infrastructure analysis," implying under-provision. The service-delivery data added here contradicts that: water, drainage and sanitation coverage in the old city are statistically indistinguishable from the rest of the district. Note that this repository *does* now carry infrastructure and service-delivery data — it is the basis of the central finding, and it points the opposite way from the claim it was gathered to test.

## What the data shows

Read alongside the [limits](METHODOLOGY.md#what-this-cannot-establish).

**AIMIM's dominance is real but has been narrowing.** The party holds all five seats, but its share has fallen in four of them since 2014. The clearest movement is in **Yakutpura**, from 45.8% (2014) to **32.9%** (2023) — its weakest recorded position in the series, on the district's lowest turnout that year (39.6%).

**BJP is now second in Charminar.** It did not contest that seat in 1999, 2004 or 2014, took 4.7% there in 2009 and reached **26.8%** in 2023, while AIMIM went from 73.5% (2004) to 50.1% (2023). The party is not new to the district. It won Malakpet in 1999 with 53.2%, took 19.0% in Yakutpura that year, and stood at 18.0% in Malakpet in 2023.

**The old regional players collapsed.** TDP fielded candidates in most of these seats through 2009 and has essentially vanished from the series by 2023. MBT persists only in pockets — though notably it returned to **32.2% in Yakutpura in 2023**, which is most of the explanation for AIMIM's drop there.

**BRS peaked and receded.** Effectively absent before 2009, it climbed to double digits across the district by 2018, then fell back in 2023 — consistent with the statewide swing that year.

**Malakpet is the outlier throughout.** It is the only seat where AIMIM has never crossed 50%, and the only one with a genuine four-way contest. The 1999 and 2004 rows are unusual and should not be read as trend points — see the data notes below.

**Schooling is modestly behind; work is far behind.** From the same Census's ward-level Primary Census Abstract: literacy 82.1% vs 86.3% (p = 0.001), but work participation among the age-7+ population 37.1% vs 44.3% and women working 17.9% vs 25.3%, both at p < 0.0001 — and the work gap survives adjusting for the old city's younger population. One result runs the other way: the male–female literacy gap is *smaller* in the old city. Data in [`Data/GHMC-WARD-PCA-2011.csv`](Data/GHMC-WARD-PCA-2011.csv).

**The old city is poorer, not less served.** Across 108 GHMC wards in Census 2011, the six old-city mandals fall far behind the rest of Hyderabad district on LPG for cooking (55.9% vs 77.1%), banking (51.4% vs 68.7%), internet (9.1% vs 20.0%) and vehicle ownership (5.9% vs 15.7%), all at p&nbsp;<&nbsp;0.0001 — while matching it on treated tap water (97.1% vs 97.4%), closed drainage (98.4% vs 97.5%) and bathroom access (98.9% vs 99.0%), none of those differences significant. The extremes are wider still: Charminar ward 39 has 100% closed drainage and 2.3% internet; Ameerpet ward 99, in the same district, has 47.5% internet. Full working in [ANALYSIS.md](ANALYSIS.md).

## The data

[`Data/HYD-DIST-RESULTS.csv`](Data/HYD-DIST-RESULTS.csv) — 28 constituency-year rows, one column per party with values as vote-share percentages, and columns for turnout, electors and valid votes. Full dictionary and provenance in [`Data/README.md`](Data/README.md).

Three things to know before using it:

1. **Bahadurpura starts in 2009.** The seat was created in the 2008 delimitation, so it has no row for 1999 or 2004. Its 2009 row was recovered from the TCPD candidates file in August 2026. The runner-up that year was CPI, which has no column here. See [`Data/README.md`](Data/README.md#gaps-closed-in-august-2026).
2. **Rows do not sum to 100%.** There is no "Others"/independents/NOTA column. The residual runs from 0 to 15.9 points with a median of 3.6, and 21 of the 28 rows are under 6. It is real votes, not missing party data.
3. **Blank ≠ zero.** A blank cell means the party did not contest that seat that year.

## Open questions

Things this repository does not answer and could:

- **Service delivery over time.** The ward data here is one point, Census 2011. Ward-level works, school and health-centre provision for 1999–2023 are not published. [ROADMAP.md](ROADMAP.md) lists what would have to be requested, and from whom.
- **2023 electors and valid votes.** Both columns stop at 2018, because the TCPD file does not yet cover 2023. Turnout for 2023 is in the dataset, from Election Commission figures as reported in the press.
- **Delimitation discontinuity.** The 2008 boundary redraw means pre-2009 and post-2009 rows are not strictly the same geographies. Treated properly this needs a caveat on every cross-period comparison.

## After the study period

The series stops at the assembly election of 2023, and no general election to the assembly has been held since. Three later changes matter if you match this data to newer figures.

- **The wards have been redrawn.** Greater Hyderabad was divided into 300 wards in December 2025 and split into three corporations on 11 February 2026: GHMC with 150 wards, Cyberabad with 76 and Malkajgiri with 74. Ward numbers in this repository are those of Census 2011 and do not match the new ones. Sources: [GHMC](https://www.ghmc.gov.in/CorporationHistory.aspx), [The Hindu](https://www.thehindu.com/news/cities/Hyderabad/reorganised-greater-hyderabad-municipal-corporation-split-into-three-civic-bodies/article70618086.ece).
- **The electoral roll is much shorter.** The Special Intensive Revision left Hyderabad district with 29,97,361 electors on the final roll of 22 December 2026, against 47,36,669 before it. A turnout rate on the new roll cannot be compared with the rates here. Sources: [Siasat](https://www.siasat.com/sir-final-list-hyderabad-voters-down-17-39-lakh-jubilee-hills-worst-hit-3606253), [The Hindu](https://www.thehindu.com/news/national/telangana/telangana-sir-final-voter-list-published/article71845087.ece).
- **Jubilee Hills changed hands.** Congress won the by-election there in November 2025. It is not one of the five seats studied here. Source: [The Hindu](https://www.thehindu.com/news/cities/Hyderabad/jubilee-hills-byelection-vote-counting/article70278284.ece).

## Using the report

`index.html` is self-contained apart from one library, Chart.js, loaded from a CDN at runtime, so it needs a network connection on first load.

```bash
git clone https://github.com/Varnasr/Hyderabad-Electoral-Analysis.git
cd Hyderabad-Electoral-Analysis
open index.html          # or: python3 -m http.server 8000
```

Every section is deep-linkable — `index.html#constituency-analysis`, `#statistical-analysis`, `#interpretation` and so on — so a specific finding can be sent to someone directly.

Charts export to PNG individually; tables export to CSV; the whole report prints to PDF.

## Sources

- Election Commission of India — constituency-level results, [eci.gov.in](https://eci.gov.in/)
- [`Docs/`](Docs/) — the compiled analysis PDF
- Cross-checks against Wikipedia constituency pages and IndiaVotes are recorded in [`Data/README.md`](Data/README.md)

## Contributing

Corrections to the data are the most valuable contribution — particularly electors and valid votes for 2023, sourced to an ECI record. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Citation

See [CITATION.cff](CITATION.cff).

## License

MIT — see [LICENSE](LICENSE).

---

**Note:** An independent analysis using official Election Commission results. Interpretations are the author's. Where a claim rests on a single secondary source rather than an ECI record, the data documentation says so.
