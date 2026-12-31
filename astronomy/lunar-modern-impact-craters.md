---
layout: default
title: "Hunting Brand-New Impact Craters on the Moon (and Tracing Two Back to Their Live Flashes)"
permalink: /astronomy/lunar-modern-impact-craters/
---

# Hunting Brand-New Impact Craters on the Moon (and Tracing Two Back to Their Live Flashes)

*Piaoyang Cui — December 2026*  
[← Back to Home](/)

---

After pulling bolide dust plumes out of [weather-satellite archives](/astronomy/weather-sat-bolide-plumes/) and spotting undocumented meteors in [archival ISS night photos](/astronomy/iss-undocumented-bolides/), a natural follow-up question popped into my head: could you find **brand-new impact craters** directly from public orbital imagery—completely self-verified from the archive alone, without needing a field expedition?

On Earth, that turns out to be brutally hard. Our atmosphere shreds almost anything smaller than a house, and whatever does leave a small hole quickly vanishes under clouds, crops, rain, or bulldozers.

The Moon is the exact opposite. There is no air, no weather, and no construction crew—just a frozen natural witness plate that NASA's **Lunar Reconnaissance Orbiter (LRO)** has been photographing at `0.5–1.3 m/px` with its Narrow Angle Camera (**LROC NAC**) continuously since July 2009. When even a softball-sized meteoroid slams into the dark lunar maria at `17–60 km/s`, it blasts out a fresh `3–12 m` crater surrounded by an optically immature bright starburst or disturbed dark-regolith apron `5–20×` wider than the rim. Compare an illumination-matched before/after pair separated by a decade, and a brand-new scar pops out like paint splattered on asphalt.

That kicked off a two-part archival hunt through NASA's LROC NAC archive and ESA's **NELIOTA** lunar impact flash database:

1. **Part 1 (Blind Dark-Mare Sweep):** Scanning `267` illumination-matched NAC pairs (`21,900 km²`, `2009–2026`) turned up **23 new modern impact sites (`LMC-01`–`LMC-23`)**, every single one verified visually (`14` independently confirmed across `2–7` post-impact LRO orbits).
2. **Part 2 (Tracing Live Flashes Back to Craters):** After an initial flash search came up empty, digging into the raw NELIOTA finderchart PNGs revealed systematic **`20–130 km` catalog pointing offsets**. Re-solving the camera geometry from the faint earthshine-lit Moon snapped **two ESA NELIOTA optical flashes right onto fresh `3–6 m` craters**—including the **#2 brightest validated NELIOTA flash ever recorded**, which also uncovered a surprising astrometric twist in a recent 2025 *Astronomy & Astrophysics* paper.

---

## Part 1: Blind-Mining 23 New Modern Lunar Craters

If you simply divide an old LROC NAC strip by a new one, the image explodes with false alarms. Slight solar-angle shifts stretch shadows, push-broom jitter offsets pixels by `2–10 px`, and nonlinear brightness curves between the NAC Left and Right cameras make pre-existing bright craters glow in ratio images.

Three simple guardrails took the false-positive rate all the way to zero across more than `27,900` aligned tiles:

- **Strict sun matching on flat dark maria:** Only pair frames taken `8.5–15.7 years` apart with matching solar azimuth (`Δaz ≤ 12°`), incidence (`Δinc ≤ 3.8°`, `inc ≤ 48°`), and near-nadir pointing (`em ≤ 6°`) over smooth mare plains where fresh ejecta contrasts sharply.
- **101-point CDF quantile matching with linear tail extrapolation:** Matching brightness histograms eliminates camera gamma differences, and extrapolating the upper/lower tails linearly instead of clamping them stops old bright `255 DN` craters from turning into fake dark blobs.
- **Two-stage zoom-in:** Scan fast at `~3.4 m/px` over ASU's LROC Zoomify pyramids, then automatically stream native full-resolution (`0.49–1.35 m/px`) tiles around every candidate, re-register from scratch with SIFT + ECC, and gate on connected ejecta area, contrast, and local structural change (`ΔNCC`).

Before mining fresh ground, I ran the pipeline blindly on three published craters spanning an order of magnitude in size—the famous `34 m` MIDAS crater (`2013-09-11`), Speyerer #4 (`11 m`), and Speyerer #5 (`6 m`)—plus two control strips. All three came back **Rank #1** with zero false positives.

Unleashing it across `28` nearside lunar mare regions (`206,664 km²·yr` of blind mare exposure) returned **23 detections**, and manual inspection of every full-resolution chip confirmed **23 out of 23 as genuine post-2009 impacts** (`6` bright-rayed starbursts and `17` dark-halo craters/splotches). All 23 sit `132–563 km` away from every publicly cataloged crater in Sokołowska et al. (2025) / Speyerer et al. (2016), and `13` formed strictly after March 2015 (`11` strictly post-2016).

[![Flagship Showcase of Eight Newly Discovered Modern Lunar Impact Craters](/assets/images/astronomy/lunar_blind_top8_craters.png)](/assets/images/astronomy/lunar_blind_top8_craters.png)  
*Figure 1 (click to enlarge): Eight morphologically diverse blind discoveries at native full resolution (`0.49–1.19 m/px`), from symmetric bright-core/dark-ring bullseyes (`LMC-01`) and `75–100 m` oblique bright-ray fans (`LMC-14`, `LMC-07`) to dark-halo craters with distal secondary splotches (`LMC-04`) and half-meter butterfly rays (`LMC-13`).*

A few favorites from the blind batch:

- **`LMC-01` (Mare Serenitatis Bullseye, `+30.447° N, +19.698° E`):** A blazing `+218%` white core sitting dead-center inside an `80 m` dark ring. Pulling every overlapping orbit narrowed its birthday to a tight **`9.8-month` window (`2012-04-03 → 2013-01-28`)**, and it shows up cleanly across **7 independent post-impact LRO passes** through 2023.
- **`LMC-09` (Mare Vaporum, `+13.213° N, +4.335° E`):** The tightest date bracket of the blind sweep—just **`6.7 months` (`2017-02-09 → 2017-09-01`)**, confirmed across 2 post-impact passes.
- **`LMC-14` (Mare Nubium, `−18.507° N, −16.022° E`):** The biggest bright starburst of the whole run (`~8–14 m` estimated rim, `420 m²` high-contrast core, `75 m` oblique ray fan), formed after July 2018.
- **`LMC-13` (Mare Imbrium, `+30.377° N, −14.645° E`):** Imaged at `0.51 m/px`, showing a crisp bilateral butterfly of dark rays with a pinpoint bright central pit (formed between `2017-08-06` and `2021-04-27`).
- **`LMC-04` & `LMC-12`:** Primary dark-halo craters accompanied by tiny distal secondary impact splotches `75 m` and `108 m` away where excavated blocks struck the mare.

To make sure none of these were one-frame glitches or weird lighting tricks, I pulled **every overlapping 2009–2026 LROC NAC frame** covering each site. **14 of the 23 blind finds** (including `LMC-19` after a follow-up check of its east-sun passes) are independently confirmed across **2 to 7 post-impact LRO orbits**—showing a clean step-function jump from zero signal before impact (`median r = 0.00`) to permanent persistence afterward (`median r = +0.83`), even under oblique and opposite-sun illumination.

[![Multi-Epoch Chronological Proof Plate and Quantitative Step-Function Persistence](/assets/images/astronomy/lunar_multiepoch_proof.png)](/assets/images/astronomy/lunar_multiepoch_proof.png)  
*Figure 2 (click to enlarge): Chronological LROC NAC sequences for four Tier-1 blind discoveries alongside the ratio-correlation step function across `69` co-registered pre- and post-impact frames.*

As a fun sanity check on impact rates: our `6` bright starburst craters (`D ≥ 6 m`) across `206,664 km²·yr` give `0.29 ± 0.12 × 10⁻⁴ craters km⁻² yr⁻¹`, overlapping nicely with Speyerer et al. (2016)'s benchmark rate (`0.44 × 10⁻⁴ km⁻² yr⁻¹`), while including smaller disturbed dark-halo craters bumps the total rate to `1.11 ± 0.23 × 10⁻⁴ sites km⁻² yr⁻¹`. Scaled up to the Moon's `37.9 million km²` surface over LRO's `16.5+` years in orbit, roughly **`40,000–70,000`** fresh meter-scale craters (`~15,000–25,000` bright starbursts) have probably formed since 2009—the vast majority still sitting undiscovered in NASA's public archive.

---

## Part 2: Chasing Live Telescope Flashes Back to Their Craters

Finding fresh craters blindly is fun, but there is an even cooler prize: **matching a specific crater to the exact second it formed** by linking it to an optical flash caught from Earth.

Ground-based monitoring projects—most notably ESA's **NELIOTA** survey at the 1.2 m Kryoneri Telescope in Greece—watch the dark (earthshine-lit) portion of the Moon with simultaneous red (`R`) and near-infrared (`I`) cameras, logging hundreds of brief impact flashes since 2017. Yet out of **more than 650 recorded flashes** across all global surveys over the past two decades, **fewer than a dozen (`~9`)** had ever been linked to confirmed craters in peer-reviewed literature (`3` through 2024, expanded to `9` by Sheward et al. in *Astronomy & Astrophysics* in July 2025).

My very first attempt to match NELIOTA flashes was a complete bust: searching `32` clean LROC NAC pairs right over NELIOTA's published catalog coordinates for the `12` brightest flashes yielded **zero craters**.

### The Detective Twist: Ghost Maria Hidden Under the Glare

What broke the case open was looking at the actual full-field NELIOTA I-band finderchart PNGs (archived on the public `AK51/moon_flash` Hugging Face mirror while NOA's server was offline). At first glance, a finderchart looks like a smooth gray gradient of sunlit glare with a crisp white flash sitting inside a tiny red square.

Subtract a smooth 2D degree-4 polynomial glare surface inside the lunar disk, though, and the entire **earthshine-lit Moon** pops right out of the noise—Mare Crisium, Mare Tranquillitatis, bright Proclus, and the curved lunar limb. Projecting NASA's 4K LROC WAC global albedo mosaic into Kryoneri's exact **JPL Horizons topocentric libration** uncovered a rock-solid 7-year equatorial camera calibration across `28` of the `30` brightest pre-2025 validated flashes:

- Fixed horizontal mirror reflection (`flip_x = −1`, from the R/I dichroic beamsplitter)
- Camera rotation locked to `rot = (89.88° − NP.ang) mod 360° ± 0.16°`
- Plate scale `0.7875 ± 0.0012″/px` (`limb RMS = 0.6–1.1 px`)

And here was the bombshell: **NELIOTA's published catalog positions were systematically off by `20–130 km`!** Our first targeted sweep had literally been scanning the wrong patch of the Moon.

### Two Bullseye Matches Right Inside 1 Telescope Pixel

After auditing LROC NAC pre/post coverage over the `28` re-astrometered bullseyes, `16` flashes had clean overlapping pairs (`68` pairs total). Running an ultra-sensitive `2.0 m/px` → native full-resolution hunt across all `16` error circles (`±8.5 km`) turned up **two genuine brand-new bright craters sitting dead-on the re-astrometered flashes** (`1.23 km` and `2.13 km` after local earthshine anchoring—roughly `0.6–1.0` Kryoneri camera pixels!), while the **`7.5×` larger outer ring** (`3.05–8.5 km`, `10,094 km²·yr`) produced **zero** craters.

[![Two ESA NELIOTA Optical Impact Flashes Matched to Brand-New LROC NAC Craters via Earthshine Re-Astrometry](/assets/images/astronomy/lunar_neliota_flash_matches.png)](/assets/images/astronomy/lunar_neliota_flash_matches.png)  
*Figure 3 (click to enlarge): Left — LROC WAC maps with official NELIOTA R/I cutouts showing the `27.4 km` (`EV-136`) and `63.9 km` (`EV-150`) corrections from catalog coordinates (yellow diamond) to our earthshine fix (red cross) and newly found craters (green star). Right — native before/after LROC NAC imagery, calibrated ratios, and full-res zooms.*

#### Match #1: NELIOTA `EV-136` (`2018-08-06 02:38:14 UTC`) → `+29.6366° N, +67.1119° E`
- **The flash:** `R = 9.16`, `I = 7.73`, `0.099 s` (`3` I-frames, `2` R-frames), 2-camera validated.
- **The shift:** Published catalog (`+28.8° N, +67.2° E`) was **`27.4 km` too far south**. Local earthshine anchoring locks the flash just **`2.13 km` (`~1.0 px`)** from a crisp `~3–5 m` oblique bright-rayed crater northeast of Mare Crisium (`+178%` peak ratio jump, `161 m²` bright ejecta).
- **Ironclad multi-orbit proof:** Absent in `2009-09-01` and `2017-07-04` (`M1253790810LC`), then unmistakably present across **4 independent post-impact LRO orbits** starting just **106 days after the flash** (`2018-11-20 M1297322640RC`, `2022-09-06`, `2025-05-10`, `2025-06-06`)—a tight `16.5-month` bracket (`~1 in 1,219` single-flash chance coincidence).
- **Estimated yield:** Both crater scaling and R-band flash photometry converge on **`~10–35 kg TNT`** (`~0.2–1 kg`, baseball-to-softball-sized rocky meteoroid at `17 km/s`—or, intriguingly, since `2018-08-06` sits inside the Perseid shower ramp-up and the crater has crisp N–S oblique rays, a `~59 km/s` Perseid grain of just `~100 g`!).

#### Match #2: NELIOTA `EV-150` (`2018-09-05 01:51:37 UTC`, #2 Brightest Ever!) → `+9.2117° N, +54.1207° E`
- **The flash:** `R = 7.84`, `I = 6.60`, glowing across **`0.396 s` (`12` I-frames, `4` R-frames)**—the **#2 brightest validated NELIOTA flash ever recorded**.
- **The shift:** Published catalog (`+9.5° N, +52.1° E`, bright highland) was off by **`63.9 km`**! Shifting east onto the basin floor near Mare Fecunditatis/Crisium and anchoring locally lands just **`1.23 km` (`0.6` camera pixels!)** from a razor-sharp **`~4–6 m` circular bright-rimmed bowl crater** (`+115%`, `130 m²`, matching the flash-predicted `D ~ 3.7–5.5 m` 1:1).
- **Verification & follow-up:** Absent in **3 pre-impact orbits** (`2012-10-22`, `2013-09-14`, `2017-02-05`) and crisp in `2025-01-08 M1490992730LC` (`inc = 18.0°`). Because the only other post-2018 NAC frames (`2022-12-11` and `2026-01-22`) are at extreme `71°–87°` grazing sun, I submitted a high-sun target suggestion for `+9.2117° N, +54.1207° E` through the official [LROC Public Target Request Tool](https://target.lroc.im-ldi.com/output/lroc/lroc_page.html) to help confirm it in a second orbit.
- **Estimated yield:** **`~40–150 kg TNT`** (`~0.8–3 kg`, softball-to-grapefruit-sized meteoroid)—roughly a small conventional aerial bomb, and ~35–100× smaller than NASA's famous `~5-ton TNT` `2013-03-17` (`18 m`) lunar flash crater.

---

## The Literature Double-Check Plot Twist (`Sheward et al. 2025`)

Right before hitting send on a note to the NELIOTA team, I pulled the open-access PDF of **Sheward et al. (2025, *Astronomy & Astrophysics* 699, L3)** from CNRS HAL (`hal-05130813`) to double-check every row of their 9-crater table—and got a genuine jaw-drop moment.

- **`EV-136` (`2018-08-06`) was 100% absent**—they filtered out all flashes shorter than `0.2 s`, so `EV-136` (`0.099 s`) was never searched.
- **But `EV-150` (`2018-09-05`) WAS in their table**—the **only** NELIOTA event in their entire 9-crater calibration! Except they had searched around NELIOTA's catalog coordinate (`+9.5° N, +52.1° E`) and linked `EV-150` to a completely different `3.4 m` crater at **`+8.7° N, +52.5° E` (`C180905N08.7E052.5`)**.

To make sure *I* wasn't the one with a projection bug, I projected **nine named lunar craters** around Mare Crisium and Mare Fecunditatis—**Proclus, Picard, Peirce, Yerkes, Lick, Firmicus, Apollonius, Taruntius, and Secchi**—straight onto NELIOTA's raw glare-subtracted `event-150-main.png` finderchart alongside the JPL Horizons LROC WAC render:

[![Astrometric Landmark Verification on NELIOTA EV-150 vs Sheward et al. 2025](/assets/images/astronomy/lunar_ev150_landmark_proof.png)](/assets/images/astronomy/lunar_ev150_landmark_proof.png)  
*Figure 4 (click to enlarge): Nine named lunar craters projected directly onto NELIOTA's glare-subtracted `event-150-main.png` pixels (left) and the matching LROC WAC projection (right). Every landmark locks to `< 1 px`, putting our `+9.21° N, +54.12° E` bowl dead inside the red flash box (`1.3 px` global / `0.6 px` local) while `C180905N08.7E052.5` sits `23.2 px` (`54.0 km`) away.*

Every single named crater locks to `< 1 pixel`—Proclus's blazing white pinpoint, dark-floored Firmicus, Picard and Peirce inside Mare Crisium, Taruntius, Secchi. In that exact frame, our `+9.2117° N, +54.1207° E` crater sits dead-center on the observed flash (`1.3 px` global / `0.6 px` local), while NELIOTA's catalog position sits `26.2 px` (`63.9 km`) away and Sheward et al.'s `C180905N08.7E052.5` sits **`23.2 px` (`54.0 km`) away**.

It looks strongly like searching around the offset catalog coordinate picked up an unrelated `3.4 m` background crater `54 km` west-southwest of the real impact—especially since `EV-150`'s aligned post-impact NAC image (`M1490992730LC`) wasn't even acquired until January 2025, right before Sheward et al. submitted their Letter. I've shared both discoveries and this landmark check with the NELIOTA team at the National Observatory of Athens.

---

## Honest Caveats & Things That Fooled My Script

A few ground-truth caveats worth flagging up front:

- **Single vs. multi-orbit confirmation:** `EV-136` (`4` post-impact orbits, starting `106` days post-flash) and `14` of the `23` blind finds (`2–7` post-impact orbits) are solidly multi-orbit confirmed. `EV-150` and the remaining `9` blind sites (`LMC-14`–`LMC-18`, `LMC-20`–`LMC-23`, most formed recently in `2016–2025`) currently rest on a single matching-illumination post-impact NAC frame—unmistakable craters in native imagery, awaiting one more matching-sun LRO pass for multi-orbit promotion.
- **Public-catalog novelty scope:** All `23` blind sites are `132–563 km` away from every public crater in Sokołowska et al. (2025) / Speyerer et al. (2016), though LROC's internal working lists may independently contain unpublished post-2016 discoveries.
- **False alarms caught along the way:** One relaxed Stage-2 hit during the flash hunt (`EV-101`) turned out to be a push-broom strip-edge artifact, and our manual multi-epoch visual audit caught three automated bracketing glitches (opposite-sun noise and a clipped strip edge) while also uncovering `5` east-sun post-impact orbits for `LMC-19` (`2018-03-23 → 2021-12-12`)—and confirming that `LMC-19` was *not* NELIOTA Event 262 (`2021-08-02`), which earthshine astrometry placed `28 km` further south.

---

## Receipts, Credits & Open Data Links

None of this would be possible without open planetary science archives. Huge thanks to the teams behind every dataset used here:

- **NASA / GSFC / Arizona State University (LRO LROC NAC & WAC)** — orbital imagery via ASU's LROC Zoomify archive and the 4K LROC WAC albedo map via NASA Goddard Scientific Visualization Studio.
- **NASA PDS Geosciences Node** (Washington University in St. Louis) — Orbital Data Explorer (`ODE v2`) metadata catalog.
- **NASA / JPL** — JPL Horizons ephemeris system for exact topocentric lunar libration.
- **European Space Agency (ESA) & National Observatory of Athens (NOA / IAASARS)** — the **NELIOTA** lunar impact flash survey (1.2 m Kryoneri Telescope, Greece), plus the public `AK51/moon_flash` Hugging Face mirror that kept official findercharts accessible while NOA's server was offline.
- **Sokołowska et al. (2025)** (Zenodo `15755155`) and **Sheward et al. (2025, *A&A* 699, L3)** (CNRS HAL `hal-05130813`) for the published reference catalogs.

You can download the complete plain-text catalog covering all **25 newly identified modern lunar craters** (`2` ESA NELIOTA flash matches + `23` blind mare sites, with exact coordinates, formation brackets, and NASA LROC NAC frame IDs) here:  
[Download `lunar_modern_craters_summary.txt`](/assets/astronomy/lunar_modern_craters_summary.txt)

<details>
<summary>Show flash-match receipts and flagship blind crater coordinates / LROC NAC IDs</summary>
<pre><code>ESA NELIOTA FLASH-TO-CRATER MATCHES (EARTHSHINE RE-ASTROMETRY)
==============================================================
Match #1: EV-136 (20180806_023814) | 2018-08-06 02:38:14.303 UTC | R=9.16, I=7.73, 0.099 s (3 fr)
  Catalog -&gt; Re-astrom : +28.80 N, +67.20 E -&gt; +29.697 N, +67.152 E (shift 27.4 km N)
  Matched Crater       : +29.63656 N, +67.11193 E (2.13 km local / 2.90 km global; ~3-5 m oblique bright-rayed)
  Est. Yield           : ~10-35 kg TNT (~0.2-1 kg rocky at 17 km/s, or ~100 g at 59 km/s Perseid)
  LROC NAC Bracket     : 2017-07-04 -&gt; 2018-11-20 (16.5 mo; 2 PRE -&gt; 4 independent POST orbits)
  Aligned NAC Frames   : PRE  M106432325LC (2009-09-01), M1253790810LC (2017-07-04)
                         POST M1297322640RC (2018-11-20, +106 d), M1417101339RC (2022-09-06),
                              M1501476717RC (2025-05-10), M1503818106RC (2025-06-06)

Match #2: EV-150 (20180905_015137) | 2018-09-05 01:51:37.400 UTC | R=7.84, I=6.60, 0.396 s (12 fr, #2 brightest ever)
  Catalog -&gt; Re-astrom : +9.50 N, +52.10 E -&gt; +9.181 N, +54.148 E (shift 63.9 km E)
  Matched Crater       : +9.21174 N, +54.12074 E (1.23 km local / 3.04 km global; ~4-6 m circular bright-rimmed bowl)
  Est. Yield           : ~40-150 kg TNT (~0.8-3 kg rocky meteoroid)
  LROC NAC Bracket     : 2017-02-05 -&gt; 2025-01-08 (3 PRE -&gt; 1 matching-sun POST; target request submitted)
  Aligned NAC Frames   : PRE  M1105566973LC (2012-10-22), M1133840411RC (2013-09-14), M1240959518LC (2017-02-05)
                         POST M1490992730LC (2025-01-08, inc=18.0 deg)
  Sheward et al. 2025  : C180905N08.7E052.5 (+8.7 N, +52.5 E, 3.4 m) lies 23.2 px (54.0 km) from the flash in event-150-main.png

SELECTED TIER-1 BLIND DISCOVERIES (FULL 23-CRATER TABLE IN DOWNLOADABLE TXT)
============================================================================
LMC-01  +30.44740 N, +19.69791 E | Mare Serenitatis N  | 7-12 m bullseye   | 2012-04-03 -&gt; 2013-01-28 (2 -&gt; 7 orbits)
LMC-02  +30.30857 N, -14.59853 E | Mare Imbrium C      | 3-6 m dark halo   | 2014-09-09 -&gt; 2017-02-11 (2 -&gt; 5 orbits)
LMC-03  +24.60940 N, -53.62862 E | Oceanus Proc. NW    | 7-12 m starburst  | 2012-03-13 -&gt; 2018-11-01 (1 -&gt; 4 orbits)
LMC-04  +14.02985 N, -51.40274 E | Oceanus Proc. N     | 7-11 m + 2ndary   | 2012-08-09 -&gt; 2016-06-27 (2 -&gt; 3 orbits)
LMC-09  +13.21320 N,  +4.33462 E | Mare Vaporum        | 5-9 m dark halo   | 2017-02-09 -&gt; 2017-09-01 (3 -&gt; 2 orbits, 6.7 mo!)
LMC-13  +30.37701 N, -14.64521 E | Mare Imbrium C      | 4-7 m butterfly   | 2017-08-06 -&gt; 2021-04-27 (5 -&gt; 2 orbits, 0.51 m/px)
LMC-14  -18.50656 N, -16.02202 E | Mare Nubium C       | 8-14 m ray fan    | 2018-07-26 -&gt; 2024-07-21 (2 -&gt; 1 orbit, frScore 6.48)
LMC-19  +28.56291 N, +17.14876 E | Mare Serenitatis N  | 5-8 m dark rays   | 2018-03-23 -&gt; 2021-12-12 (3 -&gt; 5 east-sun orbits)</code></pre>
</details>
