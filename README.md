# Perihelion’s Imprint on Eclipses: Sun–Node Reversal Lines and Long-Term Cycles Understood Using Quarton Passages

**Report:** Slavik, M. (2026), Zenodo, [https://doi.org/10.5281/zenodo.24763809](https://doi.org/10.5281/zenodo.24763809)

**Earlier report this one builds on:** Slavik, M. (2026), *An Eclipse Stride Pattern with Off-Stride Eclipses Forming Alternating Cycles and Sharing Intervals over 30,000 Years*, Zenodo, [https://doi.org/10.5281/zenodo.24141851](https://doi.org/10.5281/zenodo.24141851) ([GitHub repository](https://github.com/mslave231/Eclipse-stride-pattern-with-off-stride-eclipses-sharing-intervals-and-forming-lt-cycles)). Its repository holds the full DE441 eclipse catalog, the stride lanes and the scripts that produce them.

The **Quarton** is 23.5 synodic months (about 693.96 days): four eclipse seasons, half of the 47-month Octon, and very close to two eclipse years. The name Quarton comes from the Latin prefix *quart-* (four, as in quartet), for the four eclipse seasons the cycle spans, keeping the theme of the Octon, which is named for its eight eclipse seasons. Stepping from eclipse to eclipse by Quartons links every eclipse from −13198 to +17189 (145,356 eclipses, computed from NASA JPL's DE441 ephemeris) into one of **3,167 passages**. Each passage drifts once across the eclipse zone, from about −15.7° to +15.7° from a lunar node, over about 89 years.

Six **lanes** carry 140,232 eclipses (96.5%). The other 5,124 eclipses, the **Quarton orphans**, sit only at the two ends of passages. They are cut off from the lane by 1 to 7 new or full moons with no eclipse, the 4,949 **Missing Quarton Eclipses**. In time order the orphans form **112 orphan cycles** that alternate between **head orphans** (at the start of a passage) and **tail orphans** (at its end). The 23 passages with orphans at both ends each bridge a break from a head cycle to the next tail cycle.

Neighboring passages bend back (**reverse**) where they pass perihelion, at nearly the same Sun–node distance, so their reversals join into **reversal lines**. Every Metonic cycle (235 synodic months, ten Quarton steps) brings a passage back to perihelion about 7.45° higher, on the next line, so there are 23 reversal lines, about 7.4° apart near the eclipse zone. They slide toward the opening edge at 1.09° to 1.77° per century, ever faster as the ratio of the synodic month to the draconic month slowly falls. **Lunar tetrads** occur when two reversal lines fall within the total lunar eclipse window (±6°) at the same time: all 768 tetrads in the catalog do, with their first two eclipses on the lower line and their last two on the upper line, and none occurs while the window holds only one line. Tetrad eras come and go as the lines slide through the window, one line crossing 0° about every 575 years in the present era (1582–1908 had no tetrads). The same eras show in the orphan cycles: 44% of tetrads fall in head→tail breaks.

## Terms

* **Passage** — a chain of new and full moons one Quarton apart (a step counts when an eclipse lies within ±1.5 days of the target) that crosses the eclipse zone once.
* **Head / tail** — the first / last eclipses of a passage, where it enters / leaves the eclipse window.
* **Lane** — one of six walks that step by the Quarton along a passage and move to the next passage of the lane by an 11-synodic-month step from the passage's last non-orphan eclipse; a 5-synodic-month jump links each lane to the next in the loop 1 → 6 → 4 → 2 → 5 → 3 → 1. (The Jump Tools chart also offers the forward and backward lane series of the earlier stride report, numbered so that each forward lane and its backward partner share a number.)
* **Quarton orphan** — an eclipse no lane reaches. **Head orphans** sit in passage heads, at the opening edge of the eclipse season (negative Sun–node distance), near the end of their Saros series. **Tail orphans** sit in passage tails, at the closing edge (positive), near the start of their series. They are the Direction B and Direction A off-stride eclipses of the earlier report.
* **Missing Quarton Eclipse** — a new or full moon on a passage, between its orphans and its lane, at which no eclipse occurs.
* **Orphan cycle** — a group of orphans of the same kind (head or tail) with no more than 150 years between consecutive members (112 in all, alternating head and tail cycles).
* **Reversal line** — one of the 23 lines traced by the shared reversal positions of neighboring passages, where passage after passage runs flat or reverses before climbing again; set by the Metonic cycle, about 7.4° apart near the eclipse zone, sliding toward the opening edge.
* **Lunar tetrad** — four total lunar eclipses in a row; occurs when two reversal lines fall within the total lunar eclipse window at the same time.

## Interactive charts

Open in a web browser (they may take a few seconds to load):

* [Quarton Passages Sun-Node](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Passages%20Sun-Node.html)
* [Quarton Passages Sun-Node Extended 1500-2500](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Passages%20Sun-Node%20Extended%201500-2500.html)
* [All Passages Sun-Node with Jump Tools](https://mslave231.github.io/Dec26_Quarton_Report/Charts/All%20Passages%20Sun-Node%20with%20Jump%20Tools.html)
* [Quarton Orphan Cycles](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Orphan%20Cycles.html)
* [Half Saros Jump Sun-Node Change](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Half%20Saros%20Jump%20Sun-Node%20Change.html)

## Repository contents

| Path | Contents |
|------|----------|
| `Outputs/Quarton Detail.csv` | Every eclipse (145,356) with its date, time, type, γ, magnitude, Passage #, Lane, Orphan (Head/Tail), true and mirrored Sun–node distance, and DE441 geometry (Moon parallax and distance, Earth–Sun distance, the Moon's and Earth's mean and true anomalies) |
| `Outputs/Quarton Passages Summary.csv` | One row per passage (3,167): lane, first and last eclipse, life, eclipses, Missing Quarton Eclipses and orphans at each end, the orphan cycles they belong to, and Earth's true anomaly at the passage's first and last new or full moon |
| `Outputs/Reversal Line Slope - Whole Stretches.xlsx` | Whole-path measurements of the reversal-line slope behind Tables 1 and 2 and Appendix C of the report: every 1,000-year period, the step mixes for 10 to 1,000 paths and unlimited (chosen by days and by true anomaly), and the slope each gives |
| `Charts/Quarton Passages Sun-Node.html` | Interactive chart of every passage by Sun–node distance (Figures 1, 2 and 6 to 10 of the report). Use **Show** to mark total (●) and annular (○) eclipses, lunar tetrads, and Quarton passages with orphans at their start and end. Dashed lines mark the approximate total solar (±11.8°) and total lunar (±6.0°) windows ([open the chart](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Passages%20Sun-Node.html)) |
| `Charts/Quarton Passages Sun-Node Extended 1500-2500.html` | The Quarton Passages Sun–Node chart from 1500 to 2500 with each passage's line continued past the eclipse window through every new and full moon, on the folded −90° to +90° scale (Figure 3). It shows all 23 reversal lines; a toggle highlights any Metonic series (every 235 synodic months, ten Quarton steps) ([open the chart](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Passages%20Sun-Node%20Extended%201500-2500.html)) |
| `Charts/All Passages Sun-Node with Jump Tools.html` | The passages chart with jump tools (Figure 4 and Section 4.5). Click an eclipse to measure jumps between eclipses, test a jump from the ends of every passage, or draw a repeating pattern of up to eight jumps ([open the chart](https://mslave231.github.io/Dec26_Quarton_Report/Charts/All%20Passages%20Sun-Node%20with%20Jump%20Tools.html)) |
| `Charts/Quarton Orphan Cycles.html` | Every Quarton orphan in time order, grouped into the 112 head and tail orphan cycles (Figure 5) ([open the chart](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Quarton%20Orphan%20Cycles.html)) |
| `Charts/Half Saros Jump Sun-Node Change.html` | The average Sun–node change of the 111.5-synodic-month (half Saros) jump across the catalog, split by where Earth is in its orbit, and the slide of the reversal positions from one passage to the next (Section 6.1) ([open the chart](https://mslave231.github.io/Dec26_Quarton_Report/Charts/Half%20Saros%20Jump%20Sun-Node%20Change.html)) |
| `Report/` | The report (PDF; [doi:10.5281/zenodo.24763809](https://doi.org/10.5281/zenodo.24763809)) |
| `DATA_DICTIONARY.md` | Column definitions for the `Outputs/` files |
| `LICENSE`, `LICENSE-DATA`, `CITATION.cff` | Licenses (MIT for the chart code; CC BY 4.0 for data, report and documentation) and citation metadata |

The charts are single HTML files. Open them online with the links below, or download one and open it in a web browser (an internet connection is needed only for fonts). Drag to zoom, double-click to zoom out, and click a legend entry to hide it.

Not included: the full eclipse catalog, the stride lanes and the scripts that build them, which are in the earlier report's repository (linked above). `Outputs/Quarton Detail.csv` is that repository's `Outputs/Stride Calculation.csv` with the passage, lane and orphan columns of this report added (see `DATA_DICTIONARY.md`).

## Conventions

* Years are astronomical (year 0 = 1 BCE). Dates in the CSV files are written as in NASA catalogs, e.g. `-13198 Jun 06`: Julian calendar before 1582 Oct 15, Gregorian after.
* Times are Terrestrial (Dynamical) Time, TD. ΔT is given for reference only and is not used in any calculation.
* The Sun–node distance used in the report and charts is the mirrored value: folded onto the nearer node, −90° to +90°, negative before the node (opening edge of the eclipse season) and positive after it (closing edge).

## Acknowledgements

JPL DE441 ephemeris (Park et al. 2021), Skyfield, NumPy, openpyxl and Plotly. NASA: Eclipse Predictions by Fred Espenak (NASA's GSFC). Luca Quaglia pointed out that the off-stride eclipses are orphans of the 23.5-synodic-month step.

## License and citation

Code (the JavaScript in `Charts/*.html`): MIT License ([LICENSE](LICENSE)). Data, report and documentation: CC BY 4.0 ([LICENSE-DATA](LICENSE-DATA)). © 2026 Matt Slavik. The charts embed plotly.js, which keeps its own MIT License. If you use these data or charts, please cite the report (see [CITATION.cff](CITATION.cff)), and the earlier report for the catalog it is built on.
