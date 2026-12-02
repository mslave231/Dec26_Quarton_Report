# Data Dictionary — files in `Outputs/`

The files were built from the earlier report's catalog and stride lanes (`Outputs/Stride Calculation.csv` and
`Outputs/Missing Half Octon Eclipses.csv` in the [earlier repository](https://github.com/mslave231/Eclipse-stride-pattern-with-off-stride-eclipses-sharing-intervals-and-forming-lt-cycles);
those file names predate the Quarton naming).

## `Quarton Detail.csv` — every eclipse (145,356)

The earlier repository's Stride Calculation file with the Saros number and lane columns removed, four columns added
(Passage #, Lane, Orphan (Head/Tail), True Sun-Node Distance), the Sun–node column renamed "Mirrored", and the Sun
true anomaly column renamed Earth True Anomaly (Earth's heliocentric true anomaly and the Sun's geocentric true anomaly
are the same angle from perihelion).

| Column | Meaning |
|---|---|
| Date, TD of GE | Date and time (Terrestrial Time) of greatest eclipse. |
| Cum. Seconds from -15000 Jan 01 00:00:00 TD | Master time axis (Julian calendar before 1582 Oct 15, Gregorian after). Subtract two rows for the exact interval. |
| Delta T (s) | ΔT for reference only; not used in any calculation. |
| Solar or Lunar, Type, Gamma, Magnitude | Eclipse kind, type, γ and magnitude. |
| **Passage #** | The passage the eclipse belongs to (matches the Summary file). |
| **Lane** | The lane (1–6) of that passage. Orphans get their passage's lane even though the lane does not reach them. |
| **Orphan (Head/Tail)** | `Head` or `Tail` for Quarton orphans; blank for eclipses on a lane. |
| **True Sun-Node Distance** (deg, −180 to +180 from ascending node) | The Sun's ecliptic longitude minus the longitude of the Moon's ascending node (osculating node, ecliptic of date). Values near 0° are at the ascending node, values near ±180° at the descending node. For a lunar eclipse this is still the Sun's position, so it lies about 180° from the node the Moon is at. |
| Mirrored Sun-Node Distance (deg, −90 to +90 from nearer node) | The true value folded onto whichever node is nearer: (true + 90) mod 180 − 90. This puts eclipses at both nodes, solar and lunar, on one scale: negative = the Sun has not yet reached the node (opening edge of the eclipse season), positive = past it (closing edge). Range −17.47° to +17.51°. This is the Sun–node distance used in the charts and the report. |
| Moon Horizontal Parallax ('), Earth-Moon Distance (km) | asin(6378.1366 km ÷ Earth–Moon distance), and the Moon's geocentric distance, at greatest eclipse. |
| Earth-Sun Distance (AU) | Distance from Earth to the Sun, 1 AU = 149,597,870.7 km. |
| Moon Mean Anomaly (deg), Earth Mean Anomaly (deg) | Mean positions in the Moon's distance cycle (0 = mean perigee) and in Earth's orbit (0 = mean perihelion), 0–360. |
| Earth True Anomaly (deg, 0-360 from perihelion) | Earth's actual position in its orbit: the angle, seen from the Sun, from perihelion to the Earth–Moon barycentre (0 = perihelion, 180 = aphelion). |
| Moon True Anomaly (deg, 0-360 from perigee) | The Moon's actual position in its orbit: the angle, seen from Earth's centre, from perigee to the Moon (0 = perigee, 180 = apogee). |

The geometry columns are described in full in the earlier repository's `DATA_DICTIONARY.md`.

## `Quarton Passages Summary.csv` — one row per passage (3,167)

| Column | Meaning |
|---|---|
| Passage # | Passage number, in order of each passage's first new or full moon. |
| Lane | Lane (1–6) that rides the passage; blank for the 3 passages at the end of the catalog that no lane reaches. |
| Birth: first eclipse date / TD / Sun-node (deg) | The passage's first eclipse. |
| Death: last eclipse date / TD / Sun-node (deg) | The passage's last eclipse. |
| Birth year | Year of the first eclipse. |
| Life (years, first to last eclipse) | In years of 365.2425 days. |
| New/full moons in passage | Eclipses plus Missing Quarton Eclipses on the passage. |
| Eclipses in passage | Eclipses on the passage, orphans included. |
| Head: Missing Quarton Eclipses / Head: orphans | Missing Quarton Eclipses and head orphans before the lane boards. |
| Tail: Missing Quarton Eclipses / Tail: orphans | Missing Quarton Eclipses and tail orphans after the lane leaves. |
| Missing Quarton Eclipses, both ends / Orphans, both ends | Head plus tail. |
| Orphan ends | `head only`, `tail only`, `both` or `neither`. |
| Head orphan cycle(s) / Tail orphan cycle(s) | Orphan cycle number(s) of the orphans at each end. |
| Earth true anomaly at first item / last item | Earth's true anomaly (degrees from perihelion, 0–360) at the passage's first and last new or full moon. |

Passages near the start (before about −13100) and end (after about +17100) of the catalog are cut off by the catalog's edges.

## `Reversal Line Slope - Whole Stretches.xlsx` — reversal-line slope by 1,000-year period

Each path is one jump to another passage (5, 11 or 17 synodic months) followed by the Quarton steps that bring Earth
back to the same point in its orbit; only paths whose start, landing point and end are all eclipses are kept, and each
is measured as a whole from DE441 values.

| Sheet | Contents |
|---|---|
| Read Me | How each stretch is measured. |
| Slopes | Reversal-line slope (° of Sun–node distance per century) for every period and jump, with the step mix chosen by days and by true anomaly; Unlimited (exact mix) and 1,000 paths. |
| Stretches | Per period, jump and step count: the average Sun–node change of the jump and of the steps, the path length, and how far the path ends from the starting point in Earth's orbit (in days and in degrees of true anomaly). |
| Step Mixes | For every period, jump and method, the mix of the two step counts for 10, 50, 100, 500 and 1,000 paths and unlimited, the miss of the whole chain, and the slope it gives (Table 1 and Appendix C of the report). |
