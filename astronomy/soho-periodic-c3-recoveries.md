---
layout: default
title: "Recovering 8 Unreported Periodic SOHO Comet Returns in Archival LASCO C3 Data (1997–2021)"
permalink: /astronomy/soho-periodic-c3-recoveries/
---

# Recovering 8 Unreported Periodic SOHO Comet Returns in Archival LASCO C3 Data (1997–2021)

*Piaoyang Cui — December 2026*  
[← Back to Home](/)

---

## Background

Most visual comet hunting in SOHO imagery focuses on **LASCO C2** (`2.2–6.0` R<sub>☉</sub>, `11.9″/px`), where faint near-Sun comets stand out best against the inner corona. When a periodic SOHO comet's seasonal viewing geometry carries it **outside the C2 field of view**—or behind the C2 occulter—it routinely goes unreported, even though it may remain inside the wider **LASCO C3** coronagraph (`4–30` R<sub>☉</sub>, `56″/px`) for `12–40+ hours` at `3–7σ` per frame.

While looking for missed historical apparitions of known periodic SOHO comets, I came across [Rainer Kracht's periodic SOHO comet catalog (`periodic.htm`)](https://www.rkracht.de/soho/periodic.htm) and systematically searched the raw NASA/NRL 16-bit archival **LASCO C3** FITS archive across returns explicitly noted as *"outside the C2 FOV"* or *"not found"*. Across 21 targeted return windows, **8 previously unreported archival apparitions** stood out cleanly across **3 periodic SOHO comets**:

1. **`SOHO-2378` (`#15`, `P ≈ 2.97 yr`):** All **five** pre-2012 cycles (`1997`, `2000`, `2003`, `2006`, and `2009`) recovered in LASCO C3 (`6.2–8.9σ`), potentially making it a **10-consecutive-apparition** periodic SOHO comet (`1997–2024`).
2. **`SOHO-3794` (`#19`, `= C/2014 K3 = SOHO-3819 = 2024/12/05`, `P ≈ 5.28 yr`):** The missing **`2003-10-21`** return recovered at **`11.6σ`** across 21 clean frames.
3. **`SOHO-2068` (`#21`, `= SOHO-3157 = 2026/08/31`, `P ≈ 5.10 yr`):** Both the missed **`2021-07-23`** return (`7.7σ`, 17 clean frames) and an earlier **`2001-03-11`** pre-discovery return (`8.5σ`, 8 clean frames; independently confirmed on 10 blind out-of-sample frames).

---

## Method: Ephemeris Propagation, Local High-Pass Stacking, and Anti-Artifact Gates

Recovering faint periodic comets in archival LASCO C3 requires overcoming three main obstacles: bright coronal streamers, crowded star fields moving through the wide C3 frame, and parabolic projection drift at larger elongations. My pipeline addressed these in three stages:

1. **8-Planet `REBOUND IAS15` Propagation & Elliptical Projection:** Starting from the multi-apparition osculating elements and Marsden nongravitational A<sub>2</sub> terms listed in `periodic.htm`, I integrated each comet backward and forward with all 8 planets (`IAS15`) and projected each return using exact elliptical Keplerian motion (`e = 0.976–0.989`, avoiding the `10–40 px` parabolic drift in outer C3). `LASCO C3` pixel alignment (`CRPIX`) was calibrated directly against `SOHO-2378`'s known `2012-10-13` discovery apparition as a positive control (`5.4σ` clipped stack, ΔT<sub>p</sub> = `+0.07 h`).
2. **Streamer- and Star-Immune Local High-Pass Filtering:** For each raw 16-bit Level-0.5 C3 `.fts` frame, I subtracted the local temporal median of neighboring frames (excluding a central window around the target frame so the comet does not self-subtract), applied a `7×7` spatial median high-pass filter to remove coronal streamers and CME gradients, and masked persistent bright stars (`> 8σ` in `≥ 2` local frames).
3. **Strict Anti-Artifact Verification Protocol:** Because shift-and-stack searches over wide ΔT<sub>p</sub> windows can easily produce convincing-looking false positives from cosmic rays or residual stars, every candidate had to pass **four independent gates**:
   - **Robustness to single-frame spikes:** Both pixel-clipped (`clip4`) and top-frame-dropped (`drop1`) stack SNR `≥ 5.5σ`.
   - **Temporal split-half coherence:** Both the first half (`H1`) and second half (`H2`) of the frame sequence independently showing `≥ 3.4σ` at the same offset.
   - **Empirical blank-sky nulls:** **`0/100`** (`p ≈ 0.01`) false matches across ~100 random blank-sky offsets on both `clip4` and `min(H1, H2)`.
   - **Visual & single-frame verification:** A compact multi-pixel PSF in the 2D stack, clean individual moving-comet detections along the predicted Keplerian track (cosmic rays `> 12σ` excluded), plus blind out-of-sample interleaved frame verification on `SOHO-2378 (2009)` and `SOHO-2068 (2001)`.

---

## Master Summary of the 8 Archival Recoveries

| # | Periodic Comet | Recovered Return | Est. T<sub>p</sub> (UTC) | ΔT<sub>p</sub> vs REBOUND | `clip4` / `drop1` SNR | `H1` / `H2` Split | Blank-Sky Nulls | Clean C3 Frames | Prior Status (`periodic.htm`) |
|---:|---|---|---|---:|---:|---:|---:|---:|---|
| **1** | **`SOHO-2378`** | **`1997-12-07`** | `1997-12-07 17:05Z` | `-1.51 h` | **`6.34σ` / `5.94σ`** | `4.79 / 3.42` | `0/96` | **9** | *"outside the C2 FOV"* |
| **2** | **`SOHO-2378`** | **`2000-11-26`** | `2000-11-26 04:01Z` | `-1.37 h` | **`6.63σ` / `5.99σ`** | `5.22 / 4.11` | `0/97` | **10** | *"outside the C2 FOV"* |
| **3** | **`SOHO-2378`** | **`2003-11-16`** | `2003-11-16 11:11Z` | `-0.82 h` | **`6.16σ` / `5.92σ`** | `8.23 / 5.96` | `0/98` | **14** | *"outside the C2 FOV"* |
| **4** | **`SOHO-2378`** | **`2006-11-05`** | `2006-11-05 17:44Z` | `-0.26 h` | **`8.90σ` / `8.75σ`** | `6.71 / 5.26` | `0/96` | **13** | *"outside the C2 FOV"* |
| **5** | **`SOHO-2378`** | **`2009-10-25`** | `2009-10-25 11:06Z` | `-0.29 h` | **`7.80σ` / `8.46σ`** | `9.49 / 6.16` | `0/99` | **17** | *"outside the C2 FOV"* |
| *Ctrl* | *`SOHO-2378`* | *`2012-10-13` (Known)* | *`2012-10-13 18:40Z`* | *`+0.07 h`* | *`5.42σ` / `5.66σ`* | *`6.92 / 4.32`* | *`0/98`* | *16* | *Known discovery (H. Tan)* |
| **6** | **`SOHO-3794`** | **`2003-10-21`** | `2003-10-21 07:48Z` | `+0.68 d`* | **`11.64σ` / `11.57σ`** | `6.01 / 12.59` | `0/100` | **21** | *"outside the C2 FOV"* |
| **7** | **`SOHO-2068`** | **`2021-07-23`** | `2021-07-23 01:48Z` | `+0.60 h` | **`7.68σ` / `7.66σ`** | `6.70 / 4.85` | `0/100` | **17** | *"not found"* |
| **8** | **`SOHO-2068`** | **`2001-03-11`** | `2001-03-11 06:11Z` | `+6.19 h` | **`8.52σ` / `7.65σ`** | `5.64 / 5.82` | `0/100` | **8** | Unreported (25.5 yr arc) |

*\*For `SOHO-3794`, the un-tuned REBOUND backward integration from rounded 2024 elements had a `-0.70 d` offset on the known `2009-02-06` apparition; removing that calibration offset places `2003-10-21 07:48Z` within `~36 minutes` of prediction, matching the exact date (`2003 October 21`) noted on `periodic.htm`. "Clean C3 Frames" lists cosmic-ray-cleaned individual detections included in the downloadable position table below (`109` total).*

[![Archival LASCO C3 Shift-and-Stack Detections for SOHO-2378, SOHO-3794, and SOHO-2068](/assets/images/astronomy/soho_periodic_c3_stacked_psfs.png)](/assets/images/astronomy/soho_periodic_c3_stacked_psfs.png)  
*Figure 1 (click to enlarge): 2D shift-and-stack LASCO C3 cutouts (`33×33 px`, centered on the predicted elliptical track) for all 8 archival recoveries. Every return shows a compact multi-pixel PSF passing both `clip4`/`drop1` and split-half (`H1`/`H2`) verification gates with `0/96–0/100` empirical blank-sky nulls.*

[![Individual 16-bit LASCO C3 Single-Frame Cutouts Along Predicted Orbits](/assets/images/astronomy/soho_periodic_c3_single_frames.png)](/assets/images/astronomy/soho_periodic_c3_single_frames.png)  
*Figure 2 (click to enlarge): Sample individual 16-bit Level-0.5 LASCO C3 frames (local-median + `7×7` high-pass filtered, cyan circles mark predicted positions) showing the physical point source moving smoothly across hundreds of pixels across `SOHO-2378` (`2009`, `2006`), `SOHO-3794` (`2003`), and `SOHO-2068` (`2021`, `2001`).*

---

## Comet-by-Comet Notes

### 1. `SOHO-2378` (`#15`): All 5 Pre-2012 Cycles Recovered — 10 Consecutive Apparitions (`1997–2024`)

`SOHO-2378` (`= SOHO-3014 = SOHO-3604 = SOHO-4276 = 2024/08/30`, `P ≈ 2.97 yr`) was previously observed across five returns from `2012` through `2024`, with its five earlier perihelia from `1997 Dec 07` to `2009 Oct 25` lying outside the LASCO C2 field of view.

Every single one of those five earlier cycles shows up cleanly in LASCO C3 (`6.16σ` to `8.90σ`, all stronger than the `5.42σ` `2012` positive control). Even more compellingly, the recovered perihelion times across all six cycles from `1997` to `2012` fall along a single smooth drift curve (`~0.33 h/rev`, reflecting a slight adjustment to the rounded A<sub>2</sub> = `+0.0002` catalog value) with an RMS timing scatter of just **`0.13 hours` (`7.8 minutes`)**. If confirmed, combining these five archival returns with `2012–2024` brings `SOHO-2378` to **10 consecutive observed apparitions (`1997–2024`)** — surpassing `321P/SOHO`'s 8-apparition record.

### 2. `SOHO-3794` (`#19`): An `11.6σ` Recovery of the Missing `2003-10-21` Return

`SOHO-3794` (`= C/2014 K3 = SOHO-3819 = 2024/12/05`, `P ≈ 5.28 yr`) had four observed returns (`2009`, `2014`, `2019`, `2024`); its `1998 July 01` pass fell during the SOHO loss-of-contact gap, and its `2003 October 21` pass lay outside C2. In LASCO C3, `2003-10-21` produced the strongest recovery of the entire campaign: **`11.64σ`** (`drop1 = 11.57σ`, `H1 / H2 = 6.01σ / 12.59σ`, `0/100` nulls) across `21` clean frames spanning `18.4 hours`. (The only confirmed SOHO comet on `2003-10-21` is `C/2003 U6`, a `q = 0.0050 AU` Kreutz sungrazer on a completely different trajectory.)

### 3. `SOHO-2068` (`#21`): Closing the "Lost" `2021` Gap and Adding a `2001` Pre-Discovery

`SOHO-2068` (`= SOHO-3157`, `P ≈ 5.10 yr`) was observed in LASCO C2 in `2011` and `2016`, missed during its unfavorable `2021-07-23` return, and only recently rescued when Eryk Banach found its `2026-08-31` return in CCOR-2/CCOR-1 imagery (linked by Kracht). Searching LASCO C3 recovered two additional apparitions:

- **`2021-07-23 01:48 UTC` (`7.68σ`, `17` clean frames):** Lands just **`+36 minutes`** from the `2016↔2026` REBOUND interpolation, passes all `0/100` nulls, shows a faint extended anti-solar plume in the 2D stack, and sits `> 400 px` away on the opposite side of the Sun from the C2 comet `SOHO-4243` observed on the same day.
- **`2001-03-11 06:11 UTC` (`8.52σ`, `8` clean frames):** A post-perihelion track 25.5 years prior to the 2026 CCOR recovery (`0` catalogued SOHO comets during `2001 Mar 10–19`). To guard against over-fitting the 20-year extrapolation (ΔT<sub>p</sub> = `+6.19 h`), I ran a strict **blind out-of-sample test** on `10` never-touched interleaved C3 frames (`24 min` offset cadence) at the exact fixed `2001-03-11 06:11Z` ephemeris: the held-out frames independently recovered the comet at **`5.27σ` clipped (`H1 / H2 = 4.20σ / 3.22σ`, `0/100` nulls)**.

[![SOHO-2378 Timing Consistency and Anti-Artifact Verification Across All 8 Recoveries](/assets/images/astronomy/soho_periodic_c3_diagnostics.png)](/assets/images/astronomy/soho_periodic_c3_diagnostics.png)  
*Figure 3 (click to enlarge): Left — `SOHO-2378` timing residuals (`Recovered − REBOUND`) across all 6 cycles from `1997` to `2012`, following a smooth `~0.33 h/rev` drift to `0.13 h` (`7.8 min`) RMS. Right — verification gates (`clip4`, `drop1`, `min(H1, H2)`, and empirical blank-sky null counts) across all 8 archival recoveries alongside the known `2012-10-13` positive control.*

---

## Other Searched Windows (Clean Nulls)

For completeness, **13 other missing-return windows** were scanned with the same pipeline and returned clean nulls or sub-threshold stacks (`p_split > 0.10` or no compact multi-pixel PSF):

- **2-apparition periodic candidates (period / A<sub>2</sub> still uncertain):** `C/2007 S11 = SOHO-4813` (`2018-05-09`, `2013-01-17`), `SOHO-2295` (`2001-01-02`, `2023-10-08`), and `C/2000 V4 = SOHO-2291` (`2018-01-22`).
- **Other multi-apparition periodic comets (fainter than C3 limit, unfavorable phase angle, or data gaps):** `342P/SOHO` (`2021-10-18`), `SOHO-2068` (`2006-04-11`, lower phase angle `α ≈ 121°`), `P/1996 V2` (`2008-11-10`, SOHO keyhole data gap), `P/1996 X3` (`2014-04-15`, `2025-11-05`), and `C/2002 R1` (`2018-09-29`, `1997-04-13` data gap).

---

## Extracted Archival Positions (Level-0.5 LASCO C3)

Download the complete 109-observation plain-text table (exact NRL Level-0.5 `.fts` filenames, UTC timestamps, `1024×1024` Solar-North-Up, top-down PNG, and raw FITS pixel positions, plus rough Level-0.5 WCS J2000 RA/Dec estimates):  
[Download `soho_periodic_c3_archival_positions.txt`](/assets/astronomy/soho_periodic_c3_archival_positions.txt)

*Note: The RA/Dec columns are approximate J2000 estimates directly from the Level-0.5 FITS WCS headers (not star-plate refined with `Astrometrica` / Gaia DR3), intended as finding positions for independent inspection and measurement on the raw FITS files.*

<details>
<summary>Show all 109 Level-0.5 LASCO C3 positions across the 8 recoveries</summary>
<pre><code>ARCHIVAL LASCO C3 CANDIDATE RECOVERIES — SAMPLE FRAME POSITIONS
================================================================
Notes on coordinates (all in 1024x1024 LASCO C3 Level-0.5 pixels, 0-indexed):
  - (X_nu, Y_nu)   : Solar-North-Up frame (origin bottom-left; matches 180-deg-de-rotated C3)
  - (X_nu, Y_top)  : Solar-North-Up frame (origin top-left; matches 1024x1024 PNG quicklooks)
  - (X_raw, Y_raw) : Raw NRL Level-0.5 FITS pixel (origin bottom-left; differs from North-Up only when CROTA2~180 deg)
  - RA / Dec       : Approximate J2000 from Level-0.5 WCS (not star-plate refined)
  - SNR            : Single-frame local-median + 7x7 high-pass peak SNR (cosmic rays &gt;12s excluded)

--------------------------------------------------------------------------------------------------------------
SOHO-2378  |  Apparition: 1997-12-07  |  Est. Tp: 1997-12-07 17:05 UTC  |  Stack: 6.34s (N=15, H1/H2=4.8/3.4s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
1997-12-07T09:38:05Z 32022065.fts   647.8  546.9  476.1  647.8  546.9  252.0341  -21.8910   4.3
1997-12-07T10:38:05Z 32022066.fts   652.0  535.1  487.9  652.0  535.1  251.9628  -22.0576   6.2
1997-12-07T12:38:05Z 32022068.fts   660.5  510.9  512.1  660.5  510.9  251.8143  -22.3996   3.5
1997-12-07T13:38:05Z 32022069.fts   664.0  498.9  524.1  664.0  498.9  251.7523  -22.5717   4.1
1997-12-07T14:38:05Z 32022070.fts   667.2  488.0  535.0  667.2  488.0  251.6994  -22.7293   3.3
1997-12-07T15:38:05Z 32022071.fts   668.0  475.6  547.4  668.0  475.6  251.6803  -22.9172   3.7
1997-12-07T16:40:05Z 32022072.fts   669.9  464.0  559.0  669.9  464.0  251.6480  -23.0908   3.7
1997-12-07T17:38:05Z 32022073.fts   670.3  454.0  569.0  670.3  454.0  251.6433  -23.2445   5.8
1997-12-07T18:38:05Z 32022074.fts   670.2  444.1  578.9  670.2  444.1  251.6494  -23.3991   4.5

--------------------------------------------------------------------------------------------------------------
SOHO-2378  |  Apparition: 2000-11-26  |  Est. Tp: 2000-11-26 04:01 UTC  |  Stack: 6.63s (N=25, H1/H2=5.2/4.1s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2000-11-25T20:42:05Z 32061615.fts   678.7  542.0  481.0  678.7  542.0  239.4030  -19.9579   4.8
2000-11-25T21:18:41Z 32061616.fts   680.8  534.1  488.9  680.8  534.1  239.3558  -20.0689   4.0
2000-11-25T23:18:14Z 32061623.fts   683.3  510.0  513.0  683.3  510.0  239.2750  -20.4282   7.5
2000-11-26T00:18:05Z 32061625.fts   683.2  498.0  525.0  683.2  498.0  239.2563  -20.6134   3.4
2000-11-26T00:42:05Z 32061626.fts   683.8  493.9  529.1  683.8  493.9  239.2437  -20.6744   4.4
2000-11-26T01:42:24Z 32061627.fts   683.9  483.0  540.0  683.9  483.0  239.2272  -20.8430   4.4
2000-11-26T03:18:05Z 32061630.fts   682.1  465.8  557.2  682.1  465.8  239.2342  -21.1185   6.3
2000-11-26T03:42:05Z 32061631.fts   681.2  462.1  560.9  681.2  462.1  239.2458  -21.1807   7.6
2000-11-26T04:18:05Z 32061632.fts   679.9  455.6  567.4  679.9  455.6  239.2587  -21.2873   5.6
2000-11-26T06:18:05Z 32061639.fts   673.9  437.0  586.0  673.9  437.0  239.3405  -21.6082   5.5

--------------------------------------------------------------------------------------------------------------
SOHO-2378  |  Apparition: 2003-11-16  |  Est. Tp: 2003-11-16 11:11 UTC  |  Stack: 6.16s (N=28, H1/H2=8.2/6.0s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2003-11-16T04:18:05Z 32114839.fts   695.9  532.4  490.6  695.9  532.4  228.2319  -17.5700   3.0
2003-11-16T05:18:12Z 32114844.fts   696.1  522.1  500.9  696.1  522.1  228.2089  -17.7274   4.6
2003-11-16T05:42:05Z 32114845.fts   695.8  517.7  505.3  695.8  517.7  228.2021  -17.7974   5.1
2003-11-16T06:18:05Z 32114846.fts   695.0  510.7  512.3  695.0  510.7  228.1975  -17.9102   3.1
2003-11-16T06:42:05Z 32114847.fts   694.9  506.6  516.4  694.9  506.6  228.1906  -17.9729   5.2
2003-11-16T07:42:06Z 32114848.fts   693.0  496.3  526.7  693.0  496.3  228.1988  -18.1444   4.0
2003-11-16T08:18:05Z 32114849.fts   692.1  489.1  533.9  692.1  489.1  228.1930  -18.2596   5.3
2003-11-16T08:42:05Z 32114850.fts   691.1  484.9  538.1  691.1  484.9  228.1999  -18.3304   7.4
2003-11-16T09:42:05Z 32114852.fts   688.4  474.7  548.3  688.4  474.7  228.2214  -18.5040   3.1
2003-11-16T11:18:05Z 32114856.fts   681.5  459.3  563.7  681.5  459.3  228.2988  -18.7835   4.1
2003-11-16T12:42:05Z 32114859.fts   675.2  445.3  577.7  675.2  445.3  228.3688  -19.0371   4.4
2003-11-16T14:18:05Z 32114861.fts   665.0  431.4  591.6  665.0  431.4  228.5057  -19.3143   3.2
2003-11-16T14:42:05Z 32114862.fts   662.8  428.2  594.8  662.8  428.2  228.5367  -19.3773   4.7
2003-11-16T17:18:05Z 32114867.fts   642.9  405.7  617.3  642.9  405.7  228.8154  -19.8458   3.1

--------------------------------------------------------------------------------------------------------------
SOHO-2378  |  Apparition: 2006-11-05  |  Est. Tp: 2006-11-05 17:44 UTC  |  Stack: 8.90s (N=18, H1/H2=6.7/5.3s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2006-11-05T11:18:12Z 32166563.fts   708.1  528.9  494.1  708.1  528.9  217.5352  -14.5070   5.3
2006-11-05T11:42:04Z 32166564.fts   706.9  524.9  498.1  706.9  524.9  217.5422  -14.5766   3.5
2006-11-05T12:18:04Z 32166565.fts   706.2  518.1  504.9  706.2  518.1  217.5319  -14.6850   8.7
2006-11-05T12:42:04Z 32166566.fts   705.1  514.1  508.9  705.1  514.1  217.5363  -14.7546   5.6
2006-11-05T14:18:05Z 32166568.fts   698.9  497.0  526.0  698.9  497.0  217.5801  -15.0567   6.3
2006-11-05T14:42:04Z 32166569.fts   696.7  493.2  529.8  696.7  493.2  217.6031  -15.1296   5.0
2006-11-05T15:42:04Z 32166571.fts   691.9  482.9  540.1  691.9  482.9  217.6451  -15.3189   3.8
2006-11-05T16:18:04Z 32166572.fts   688.7  476.8  546.2  688.7  476.8  217.6765  -15.4334   4.6
2006-11-05T17:18:12Z 32166577.fts   683.3  466.8  556.2  683.3  466.8  217.7304  -15.6229   7.9
2006-11-05T17:42:04Z 32166578.fts   681.2  462.9  560.1  681.2  462.9  217.7514  -15.6965   5.1
2006-11-05T18:42:04Z 32166580.fts   673.9  454.1  568.9  673.9  454.1  217.8401  -15.8818   6.3
2006-11-05T19:42:28Z 32166581.fts   667.1  445.0  578.0  667.1  445.0  217.9217  -16.0672   4.9
2006-11-05T20:47:21Z 32166588.fts   657.9  436.2  586.8  657.9  436.2  218.0419  -16.2650   3.7

--------------------------------------------------------------------------------------------------------------
SOHO-2378  |  Apparition: 2009-10-25  |  Est. Tp: 2009-10-25 11:06 UTC  |  Stack: 7.80s (N=28, H1/H2=9.5/6.2s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2009-10-25T03:18:03Z 32216332.fts   715.0  548.3  474.7  715.0  548.3  206.8437  -10.4996   4.9
2009-10-25T04:18:03Z 32216334.fts   712.2  536.9  486.1  712.2  536.9  206.8437  -10.6914   6.4
2009-10-25T05:18:11Z 32216339.fts   707.1  526.8  496.2  707.1  526.8  206.8863  -10.8828   3.9
2009-10-25T05:42:03Z 32216340.fts   706.0  522.0  501.0  706.0  522.0  206.8833  -10.9629   6.0
2009-10-25T06:18:05Z 32216341.fts   702.8  516.0  507.0  702.8  516.0  206.9116  -11.0776   4.8
2009-10-25T06:42:04Z 32216342.fts   700.3  511.9  511.1  700.3  511.9  206.9354  -11.1577   3.4
2009-10-25T07:42:03Z 32216343.fts   694.9  501.0  522.0  694.9  501.0  206.9756  -11.3601   5.8
2009-10-25T08:18:03Z 32216344.fts   691.1  495.0  528.0  691.1  495.0  207.0121  -11.4784   6.7
2009-10-25T08:42:05Z 32216345.fts   688.3  491.2  531.8  688.3  491.2  207.0416  -11.5579   6.5
2009-10-25T09:18:17Z 32216346.fts   683.9  485.0  538.0  683.9  485.0  207.0851  -11.6822   6.6
2009-10-25T09:42:03Z 32216347.fts   681.0  481.2  541.8  681.0  481.2  207.1164  -11.7606   6.3
2009-10-25T10:23:34Z 32216350.fts   675.8  474.8  548.2  675.8  474.8  207.1721  -11.8951   5.5
2009-10-25T11:18:12Z 32216354.fts   668.2  466.0  557.0  668.2  466.0  207.2564  -12.0833   7.3
2009-10-25T11:42:03Z 32216355.fts   664.9  462.8  560.2  664.9  462.8  207.2968  -12.1562   5.7
2009-10-25T12:18:05Z 32216356.fts   659.2  457.0  566.0  659.2  457.0  207.3618  -12.2843   5.3
2009-10-25T12:40:16Z 32216357.fts   655.9  453.9  569.1  655.9  453.9  207.4021  -12.3570   4.8
2009-10-25T18:42:03Z 32216368.fts   589.3  408.8  614.2  589.3  408.8  208.2839  -13.5257   3.5

--------------------------------------------------------------------------------------------------------------
SOHO-3794  |  Apparition: 2003-10-21  |  Est. Tp: 2003-10-21 07:48 UTC  |  Stack: 11.64s (N=39, H1/H2=6.0/12.6s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2003-10-21T00:18:05Z 32113592.fts   712.4  607.1  415.9  712.4  607.1  202.9511   -8.0659   3.3
2003-10-21T05:42:05Z 32113602.fts   744.1  579.9  443.1  744.1  579.9  202.5272   -8.3083   3.7
2003-10-21T06:42:05Z 32113604.fts   748.3  575.3  447.7  748.3  575.3  202.4752   -8.3581   4.6
2003-10-21T07:42:07Z 32113605.fts   752.1  569.9  453.1  752.1  569.9  202.4239   -8.4226   3.0
2003-10-21T08:42:05Z 32113607.fts   755.8  564.9  458.1  755.8  564.9  202.3758   -8.4813   5.6
2003-10-21T09:42:05Z 32113609.fts   759.3  559.7  463.3  759.3  559.7  202.3299   -8.5449   3.7
2003-10-21T10:20:02Z 32113611.fts   761.1  556.0  467.0  761.1  556.0  202.3021   -8.5937   5.9
2003-10-21T10:42:05Z 32113612.fts   761.8  554.0  469.0  761.8  554.0  202.2937   -8.6211   3.8
2003-10-21T11:18:05Z 32113613.fts   763.0  551.0  472.0  763.0  551.0  202.2793   -8.6641   3.9
2003-10-21T12:18:05Z 32113615.fts   765.8  546.0  477.0  765.8  546.0  202.2446   -8.7297   4.4
2003-10-21T12:42:05Z 32113616.fts   766.2  543.7  479.3  766.2  543.7  202.2376   -8.7645   6.1
2003-10-21T13:42:30Z 32113617.fts   767.1  537.9  485.1  767.1  537.9  202.2245   -8.8549   4.1
2003-10-21T14:18:05Z 32113618.fts   768.1  535.2  487.8  768.1  535.2  202.2137   -8.8941   3.7
2003-10-21T14:42:05Z 32113619.fts   769.0  533.2  489.8  769.0  533.2  202.2032   -8.9212   3.8
2003-10-21T15:18:05Z 32113620.fts   769.3  529.9  493.1  769.3  529.9  202.1993   -8.9735   5.5
2003-10-21T15:42:06Z 32113621.fts   770.2  528.1  494.9  770.2  528.1  202.1906   -8.9991   4.6
2003-10-21T16:18:05Z 32113622.fts   770.0  525.1  497.9  770.0  525.1  202.1953   -9.0506   4.2
2003-10-21T16:42:05Z 32113623.fts   770.0  523.0  500.0  770.0  523.0  202.1958   -9.0863   3.5
2003-10-21T17:18:05Z 32113624.fts   770.4  519.9  503.1  770.4  519.9  202.1925   -9.1354   5.0
2003-10-21T17:42:05Z 32113625.fts   769.9  518.0  505.0  769.9  518.0  202.2020   -9.1721   5.8
2003-10-21T18:42:05Z 32113627.fts   769.7  513.1  509.9  769.7  513.1  202.2087   -9.2561   4.5

--------------------------------------------------------------------------------------------------------------
SOHO-2068  |  Apparition: 2001-03-11  |  Est. Tp: 2001-03-11 06:11 UTC  |  Stack: 8.52s (N=24, H1/H2=5.6/5.8s)  |  CROTA2=0.0 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2001-03-11T08:18:05Z 32066405.fts   299.1  452.9  570.1  299.1  452.9  355.1447   -3.3644   3.0
2001-03-11T08:42:05Z 32066406.fts   296.7  452.7  570.3  296.7  452.7  355.1952   -3.3446   3.9
2001-03-11T09:18:06Z 32066407.fts   293.2  453.7  569.3  293.2  453.7  355.2613   -3.2976   3.9
2001-03-11T10:42:09Z 32066411.fts   286.4  454.1  568.9  286.4  454.1  355.4092   -3.2254   3.1
2001-03-11T11:42:06Z 32066413.fts   281.9  455.2  567.8  281.9  455.2  355.5039   -3.1655   5.5
2001-03-11T12:18:05Z 32066414.fts   279.8  455.7  567.3  279.8  455.7  355.5535   -3.1342   3.2
2001-03-11T15:42:06Z 32066420.fts   267.1  459.9  563.1  267.1  459.9  355.8365   -2.9368   3.6
2001-03-11T17:42:06Z 32066424.fts   261.8  462.4  560.6  261.8  462.4  355.9717   -2.8344   3.5

--------------------------------------------------------------------------------------------------------------
SOHO-2068  |  Apparition: 2021-07-23  |  Est. Tp: 2021-07-23 01:48 UTC  |  Stack: 7.68s (N=94, H1/H2=6.7/4.8s)  |  CROTA2=185.1 deg
--------------------------------------------------------------------------------------------------------------
UTC Timestamp        FITS File       X_nu   Y_nu  Y_top  X_raw  Y_raw   RA(deg)  Dec(deg)   SNR
2021-07-22T19:18:07Z 32669227.fts   741.9  409.2  613.8  281.1  613.8  117.9746   19.6496   3.4
2021-07-22T19:42:06Z 32669229.fts   739.0  410.7  612.3  284.0  612.3  118.0430   19.6612   3.5
2021-07-22T20:06:05Z 32669231.fts   738.6  409.2  613.8  284.4  613.8  118.0615   19.6347   4.0
2021-07-22T23:30:06Z 32669247.fts   716.4  412.1  610.9  306.6  610.9  118.5698   19.5903   3.0
2021-07-23T01:54:05Z 32669257.fts   701.4  415.4  607.6  321.6  607.6  118.9214   19.5776   3.0
2021-07-23T03:06:05Z 32669261.fts   693.9  417.1  605.9  329.1  605.9  119.0982   19.5715   4.2
2021-07-23T04:22:26Z 32669268.fts   685.0  419.0  604.0  338.0  604.0  119.3011   19.5654   3.4
2021-07-23T04:43:34Z 32669270.fts   682.5  419.5  603.5  340.5  603.5  119.3565   19.5633   3.3
2021-07-23T05:18:06Z 32669273.fts   677.8  421.2  601.8  345.2  601.8  119.4617   19.5702   3.3
2021-07-23T09:06:05Z 32669288.fts   648.3  428.2  594.8  374.7  594.8  120.1187   19.5569   3.2
2021-07-23T09:30:05Z 32669290.fts   644.7  429.3  593.7  378.3  593.7  120.1973   19.5594   3.4
2021-07-23T10:06:06Z 32669293.fts   639.9  429.7  593.3  383.1  593.3  120.3009   19.5465   3.1
2021-07-23T10:42:05Z 32669296.fts   635.3  431.1  591.9  387.7  591.9  120.4040   19.5495   3.3
2021-07-23T11:42:06Z 32669301.fts   625.3  434.9  588.1  397.7  588.1  120.6194   19.5681   3.4
2021-07-23T12:30:05Z 32669305.fts   618.0  435.1  587.9  405.0  587.9  120.7717   19.5420   3.6
2021-07-23T15:30:05Z 32669317.fts   594.0  444.0  579.0  429.0  579.0  121.3126   19.5775   3.2
2021-07-23T15:42:05Z 32669318.fts   590.0  441.8  581.2  433.0  581.2  121.3783   19.5299   3.6</code></pre>
</details>

---

## Status Note

Prior to posting, I checked `periodic.htm` (last updated Nov 2026) along with the Sungrazer Project's 1996–2026 confirmation tables and `1,385` archival/real-time `Non-Group C3` plain-text reports to verify that none of these 8 returns are already listed. I have shared the cutouts and Level-0.5 positions with Rainer Kracht for review and independent verification before deciding on formal submission to the Sungrazer Project.
