---
layout: default
title: "C/2009 N1 (SOHO-1683) and the C/2000 V4 / C/2001 T5 / SOHO-2291 Sunskirting Comet Group"
permalink: /astronomy/c2009-n1-sunskirting-group/
---

# C/2009 N1 (SOHO-1683) and the C/2000 V4 / C/2001 T5 / SOHO-2291 Sunskirting Comet Group

*Piaoyang Cui — December 2026*  
[← Back to Home](/)

---

## Background

Most comets discovered in SOHO/LASCO coronagraph imagery belong to one of five recognized families: the **Kreutz** sungrazers and the **Meyer**, **Marsden**, **Kracht**, and **Kracht II** sunskirting groups. The remaining ~150+ well-observed SOHO comets are catalogued as **non-group** comets — objects whose published orbits do not match any established family.

Recently I ran a systematic orbital clustering and global astrometric re-fitting search across near-Sun non-group comets (`q ≤ 0.20 AU`), looking for hidden groups or misassigned orbits. Because single-apparition SOHO comets are typically observed over short 5–24 hour arcs from a single vantage point (SOHO at L1), parabolic orbit fits frequently suffer from **prograde/retrograde mirror degeneracies** — and an orbit locked onto the wrong branch can completely hide a real family member.

During that search, I independently recovered the tight sunskirting trio **`C/2000 V4`**, **`C/2001 T5`**, and **`SOHO-2291`** (`q ≈ 0.050 AU`, `i ≈ 55°–57°`, `ω ≈ 174°–180°`, `Ω ≈ 325°–332°`), originally linked by [Rainer Kracht](https://www.rkracht.de/soho/2001-t5.htm) and Brian Marsden ([MPEC 2005-G93](https://www.minorplanetcenter.net/mpec/K05/K05G93.html)). More surprisingly, when I blindly re-fit all catalogued SOHO non-group comets from raw MPC astrometry across the whole sky (both prograde and retrograde branches), **`C/2009 N1 (SOHO-1683)`** flipped from its published MPC retrograde orbit onto a **prograde sunskirting orbit** that landed right next to `C/2000 V4`, `C/2001 T5`, and `SOHO-2291`.

---

## Rescuing the True Prograde Orbit of C/2009 N1 (SOHO-1683)

`C/2009 N1 (SOHO-1683)` was observed across LASCO C3 and C2 on **2009 July 2–3** (`~17 hr` arc). The Minor Planet Center published it on a retrograde parabolic orbit (`q = 0.0611 AU`, `ω = 150.5°`, `Ω = 68.4°`, `i = 116.7°`), placing its perihelion direction at L<sub>π</sub> = 262.7°, B<sub>π</sub> = +26.1° — far from any known group.

Re-fitting the 2009 MPC observations with proper C2/C3 pixel-scale weighting (`11.9″/px` in C2 vs. `56.0″/px` in C3) immediately revealed two things:

1. **The prograde solution beats every retrograde solution** — not only MPC's published `i ≈ 116°` branch, but also a deeper global retrograde minimum near `i ≈ 134°` (`q ≈ 0.039 AU`).
2. **Observation #17 in the 2009 MPC file (`2009-07-03 03:54 UTC`) showed a large `−66″` Declination outlier** that pulled the original retrograde fit off track.

To test this directly against the spacecraft imagery rather than relying on the 2009 measurements alone, I downloaded the raw NASA Level-0.5 LASCO C3 and C2 FITS frames (`2009 Jul 2–3`) and independently re-measured `C/2009 N1` across **23 visually verified frames** (13 C3 + 10 C2, `17.2 hr` arc), calibrating every frame's plate solution directly against **Gaia DR3** background stars (plate RMS `0.21 px / 11.7″` in C3 and `0.22 px / 2.6″` in C2).

[![Gaia-DR3 Star-Calibrated Re-Measurement of C/2009 N1 from Raw NASA LASCO FITS](/assets/images/astronomy/c2009n1_raw_fits_gaia.png)](/assets/images/astronomy/c2009n1_raw_fits_gaia.png)  
*Figure 1 (click to enlarge): Top — 12 of the 23 raw median-subtracted LASCO C3 & C2 cutouts of `C/2009 N1`, including frame `22308484.fts` (`03:54 UTC`, MPC obs #17) cleanly centered on the comet nucleus. Bottom left — per-frame residuals comparing prograde vs. both retrograde solutions. Bottom right — C2/C3 pixel-weighted `χ²(ω)` profile showing the flat prograde valley passing directly through the `C/2000 V4 / C/2001 T5 / SOHO-2291` ω range.*

The raw FITS re-measurement confirmed the prograde rescue cleanly:

- **Obs #17 pixel error directly verified:** On raw C2 frame `22308484.fts` (`2009-07-03 03:54:38 UTC`), the 2009 MPC position was indeed off by `−66″` in Declination; my Gaia-DR3 centroid (`2009 07 03.16294` mid-exposure UTC) sits squarely on the nucleus with a `0.26 px` residual.
- **Prograde wins decisively over every retrograde branch:** On all 23 Gaia-DR3 observations, the unconstrained prograde parabolic orbit (`q = 0.0511 AU`, `ω = 167.94°`, `Ω = 327.23°`, `i = 60.91°`) yields **`χ² = 19.42`** (`C2 RMS = 7.7″`, `C3 = 36.3″`, reduced `χ² = 0.47`), versus **`χ² = 67.23`** (`C2 = 16.4″`, `C3 = 59.5″`) at the true global retrograde minimum (`i = 133.9°`) — an improvement of **`Δχ² = +47.81`** (`3.46×` lower `χ²`; and `5.32×` lower than the `χ² = 103.22` fit on MPC's `i ≈ 116°` branch).
- **Zero confirmation bias:** As a sanity check, I also ran a completely separate raw-FITS extraction seeded *only* from the retrograde track with zero prograde prior (`n = 19` frames); prograde still beat the global retrograde minimum by **`Δχ² = +30.79`** (`χ² = 30.98` vs. `61.77`).

---

## Orbital Comparison: A 4-Member Sunskirting Group

Because `C/2009 N1` was observed over a 17-hour single-vantage arc, its prograde fit forms a narrow, shallow `χ²(ω)` valley stretching from `ω ≈ 166°` to `176°`. Along that flat valley (`ω = 175.0°`, `Δχ² = +5.1` above the unconstrained minimum; or `ω = 174.0°`, `Δχ² = +3.5`), `C/2009 N1`'s orbital plane and perihelion direction pass within **`1.23°`** of the `C/2000 V4 + C/2001 T5` joint orbit and **`2.15°`** of `SOHO-2291` at virtually identical perihelion distance (`q ≈ 0.048–0.051 AU`).

| Comet / Solution | T<sub>p</sub> (UTC) | q (AU) | ω (°) | Ω (°) | i (°) | L<sub>π</sub> (°) | B<sub>π</sub> (°) |
|---|---|---:|---:|---:|---:|---:|---:|
| **C/2000 V4** (Kracht / Battams 2021) | 2000 Nov 11.45 | 0.0498 | 179.74 | 326.67 | 54.53 | 146.5 | +0.2 |
| **C/2001 T5** (Kracht / Battams 2021) | 2001 Oct 15.75 | 0.0498 | 176.28 | 329.77 | 57.21 | 147.8 | +3.1 |
| *V4 + T5 joint parabolic fit (MPC obs)* | — | 0.0509 | 174.20 | 331.36 | 57.40 | 148.2 | +4.9 |
| **SOHO-2291** (Kracht 2024) | 2012 Apr 24.08 | 0.0504 | 173.73 | 332.34 | 56.81 | 148.9 | +5.2 |
| **C/2009 N1** *(MPC published retro — wrong)* | 2009 Jul 03.11 | 0.0611 | 150.53 | 68.42 | 116.71 | 262.7 | +26.1 |
| **C/2009 N1** *(Gaia-DR3 free prograde)* | 2009 Jul 03.34 | 0.0511 | 167.94 | 327.23 | 60.91 | 141.3 | +10.5 |
| **C/2009 N1** *(prograde valley, ω = 175°)* | 2009 Jul 03.40 | 0.0482 | 175.00 | 330.67 | 58.39 | 148.0 | +4.3 |

[![Apsidal Sky Map and Orbital Alignment of the C/2000 V4 / T5 / N1 / SOHO-2291 Group](/assets/images/astronomy/c2009n1_group_orbits.png)](/assets/images/astronomy/c2009n1_group_orbits.png)  
*Figure 2 (click to enlarge): Left — perihelion sky directions (L<sub>π</sub>, B<sub>π</sub>) for all 140 near-Sun non-group comets (`q ≤ 0.20 AU`), showing `C/2009 N1` jumping from its misassigned MPC retrograde orbit straight onto the `C/2000 V4 / C/2001 T5 / SOHO-2291` cluster. Right — zoomed `(ω, i)` view of `C/2009 N1`'s color-coded Gaia-DR3 `Δχ²` valley passing within `1.23°` of the `V4+T5` joint orbit.*

In conditional Monte Carlo background tests preserving the empirical `(q, i)`, `ω`, and `Ω` distributions of near-Sun non-group comets — and penalizing every single-apparition space comet by 4 independent branches — the chance of a random non-group comet landing this close to the `V4 / T5 / SOHO-2291` core is **`p ≈ 1.1 × 10⁻³` (~3.3σ)**.

---

## Why This Matters: At Least 3 Distinct Physical Members

On his [analysis page for `C/2000 V4`, `C/2001 T5`, and `SOHO-2291`](https://www.rkracht.de/soho/2001-t5.htm), Rainer Kracht showed that while `C/2000 V4` (Nov 2000) and `C/2001 T5` (Oct 2001) are separated by only 0.93 years and must be two distinct comets, **`SOHO-2291` (Apr 2012)** could potentially be a periodic return of either `C/2000 V4` (`P ≈ 5.74 yr`) or `C/2001 T5` (`P ≈ 5.28 yr`). That left an open question: did the trio represent a **pair** (2 physical comets, one seen twice) or a true **3+ body group**?

Adding `C/2009 N1` resolves that question in favor of **at least 3 distinct physical comets**:

- **Shared-orientation joint fits (`V4 + T5 + N1`)** disfavor an identical orbit by `Δχ² ≈ +25` (3 marginal dof), reflecting a genuine few-degree dispersion between `C/2009 N1` and `V4+T5` (typical of separate fragments in the Marsden and Kracht groups).
- **Exact 8-planet `IAS15` integrations** across all `k = 1–4` integer-revolution return hypotheses (`P ≈ 2.2–8.6 yr`) confirm that neither `C/2000 V4` nor `C/2001 T5` came closer than **`2.93 AU` to Jupiter** between 2000 and 2009, perturbing their orbital angles by at most `|Δω| ≤ 0.03°`, `|ΔΩ| ≤ 0.04°`, and `|Δi| ≤ 0.25°`.

Barring unusually large nongravitational forces, `C/2009 N1` cannot be a returning apparition of `C/2000 V4` or `C/2001 T5` — meaning this sunskirting family concretely contains **at least 3 distinct physical members** (and 4 if `SOHO-2291` is also a separate fragment).

---

## Searching for a 5th Member and Periodic Returns

After identifying `C/2009 N1`, I searched every remaining public archive through December 2026 to see if a 5th member or a returning apparition was hiding anywhere else:

- **Other catalogs & spacecraft:** Live JPL SBDB (`q ≤ 0.25 AU`, `35° ≤ i ≤ 80°`, 163 comets and NEAs), all 222 post-2010 SOHO non-group web-report comets (1,407 fitted branches), all 6 STEREO non-group comets, 78 CCOR-1/CCOR-2 non-group and unclassified tracks (2025–2026), and 9 geometrically viable uncovered archival SOHO non-group dates (1999–2021) checked directly on raw LASCO FITS.
- **Potential misclassifications:** All 254 C3 Kreutz reports in the two narrow seasonal windows where Group 1's outbound track overlaps Kreutz (`Jan 10–28` and `Jul 04–24`, 1996–2026), plus 1,478 Meyer, Marsden, Kracht, Kracht II, and blank-group Sungrazer reports, and mirror orbits of all catalogued pre-2011 comets.
- **Targeted raw LASCO shift-and-stack on predicted periodic returns:** Using exact 8-planet `IAS15` shooting integrations hitting both anchor dates to `< 1 min`, I ran a velocity-matched shift-and-stack (calibrated blindly on `C/2009 N1`, recovering it at `SNR = 11.6` in C3 using only the canonical `V4+T5` orbit) across **all 10 `k = 1, 2, 3` return windows** of `V4 = SOHO-2291` and `T5 = SOHO-2291` (`2006 Aug 08`, `2007 Jan 25`, `2016 Feb 27`, `2017 Aug 05`, `2018 Jan 22`, `2022 Nov 14`, `2022 Dec 07`, `2023 Oct 11`, `2023 Nov 16`, and `2026 May 20` — including the `158°–159°` forward-scattering windows in Jan 2007, Feb 2016, and Jan 2018).

Every one of those checks came back clean (no confirmed 5th member or periodic return; every marginal `5.1–5.8σ` stack peak failed held-out frame cross-validation or visual inspection). Notably, the clean non-detections even during the favorable `158°–159°` forward-scattering windows lean mildly against an active 5.3–5.7 yr periodic return — suggesting `SOHO-2291` may itself be a 4th distinct fragment, or that any returning body faded below the stacked LASCO threshold. *(One faint 36-minute 4-frame C3 non-group comet, `SOHO-2142` on `2011 Sep 21`, aligned within `1.3 px` of the Group 1 track but yielded an inconclusive `3.25σ` stack non-detection and remains unconfirmed.)*

---

## Re-Measured Gaia-DR3 Astrometry (`OBS80`)

Download the complete 23-observation IAU MPC `OBS80` file for `Find_Orb`:  
[Download `C2009_N1_gaia_remeasured.obs80`](/assets/astronomy/C2009_N1_gaia_remeasured.obs80)

*Formatting notes: Observatory code `249` (SOHO), column 14 camera flag (`3` = C3, `2` = C2), column 72 catalog code `W` (Gaia DR3), and **mid-exposure UTC timestamps** (`DATE-OBS + 0.5 × EXPTIME`, which are `+9.55 s` in C3 and `+12.55 s` in C2 relative to the exposure-start times in the 2009 MPC file). Observation `2009 07 03.16294` is the corrected measurement of MPC obs #17.*

<details>
<summary>Show all 46 OBS80 lines (23 observations)</summary>
<pre><code>    CK09N010 3S2009 07 02.57098 06 42 21.0  +26 45 34                  W     249
    CK09N010 3s2009 07 02.57098 2 -0.00598105 +0.00858957 +0.00327648        249
    CK09N010 3S2009 07 02.59598 06 42 49.5  +26 40 36                  W     249
    CK09N010 3s2009 07 02.59598 2 -0.00598355 +0.00858887 +0.00327554        249
    CK09N010 3S2009 07 02.63778 06 43 37.7  +26 32 29                  W     249
    CK09N010 3s2009 07 02.63778 2 -0.00598773 +0.00858769 +0.00327399        249
    CK09N010 3S2009 07 02.65432 06 43 57.1  +26 30 18                  W     249
    CK09N010 3s2009 07 02.65432 2 -0.00598938 +0.00858723 +0.00327337        249
    CK09N010 3S2009 07 02.69236 06 44 40.6  +26 20 21                  W     249
    CK09N010 3s2009 07 02.69236 2 -0.00599318 +0.00858616 +0.00327195        249
    CK09N010 3S2009 07 02.70230 06 44 54.9  +26 18 01                  W     249
    CK09N010 3s2009 07 02.70230 2 -0.00599417 +0.00858588 +0.00327158        249
    CK09N010 3S2009 07 02.83328 06 47 28.0  +25 48 45                  W     249
    CK09N010 3s2009 07 02.83328 2 -0.00600725 +0.00858221 +0.00326671        249
    CK09N010 3S2009 07 02.85524 06 47 54.3  +25 43 00                  W     249
    CK09N010 3s2009 07 02.85524 2 -0.00600945 +0.00858159 +0.00326589        249
    CK09N010 3S2009 07 02.88673 06 48 29.6  +25 35 09                  W     249
    CK09N010 3s2009 07 02.88673 2 -0.00601259 +0.00858071 +0.00326471        249
    CK09N010 3S2009 07 02.90432 06 48 50.1  +25 31 15                  W     249
    CK09N010 3s2009 07 02.90432 2 -0.00601435 +0.00858021 +0.00326406        249
    CK09N010 3S2009 07 02.92932 06 49 19.8  +25 23 14                  W     249
    CK09N010 3s2009 07 02.92932 2 -0.00601685 +0.00857951 +0.00326313        249
    CK09N010 3S2009 07 02.97108 06 50 09.2  +25 13 28                  W     249
    CK09N010 3s2009 07 02.97108 2 -0.00602102 +0.00857834 +0.00326157        249
    CK09N010 3S2009 07 02.98765 06 50 22.8  +25 07 39                  W     249
    CK09N010 3s2009 07 02.98765 2 -0.00602267 +0.00857788 +0.00326095        249
    CK09N010 2S2009 07 03.10435 06 52 34.7  +24 36 13                  W     249
    CK09N010 2s2009 07 03.10435 2 -0.00603433 +0.00857460 +0.00325661        249
    CK09N010 2S2009 07 03.13072 06 53 02.1  +24 28 29                  W     249
    CK09N010 2s2009 07 03.13072 2 -0.00603696 +0.00857386 +0.00325563        249
    CK09N010 2S2009 07 03.16294 06 53 35.3  +24 19 05                  W     249
    CK09N010 2s2009 07 03.16294 2 -0.00604018 +0.00857296 +0.00325442        249
    CK09N010 2S2009 07 03.17102 06 53 43.0  +24 16 45                  W     249
    CK09N010 2s2009 07 03.17102 2 -0.00604099 +0.00857273 +0.00325412        249
    CK09N010 2S2009 07 03.20437 06 54 17.1  +24 06 39                  W     249
    CK09N010 2s2009 07 03.20437 2 -0.00604432 +0.00857179 +0.00325288        249
    CK09N010 2S2009 07 03.21269 06 54 26.5  +24 03 36                  W     249
    CK09N010 2s2009 07 03.21269 2 -0.00604515 +0.00857156 +0.00325257        249
    CK09N010 2S2009 07 03.24602 06 54 57.9  +23 53 29                  W     249
    CK09N010 2s2009 07 03.24602 2 -0.00604848 +0.00857062 +0.00325133        249
    CK09N010 2S2009 07 03.25436 06 55 05.9  +23 51 04                  W     249
    CK09N010 2s2009 07 03.25436 2 -0.00604931 +0.00857039 +0.00325102        249
    CK09N010 2S2009 07 03.27102 06 55 21.7  +23 45 42                  W     249
    CK09N010 2s2009 07 03.27102 2 -0.00605098 +0.00856992 +0.00325040        249
    CK09N010 2S2009 07 03.28796 06 55 37.4  +23 40 17                  W     249
    CK09N010 2s2009 07 03.28796 2 -0.00605267 +0.00856945 +0.00324977        249</code></pre>
</details>

---

## Follow-Up Note

Upon emailing Rainer Kracht with these results and my re-measured `OBS80` astrometry, I learned that he agreed with the conclusion and had already calculated the corrected orbit of `C/2009 N1` and submitted it to Karl Battams.
