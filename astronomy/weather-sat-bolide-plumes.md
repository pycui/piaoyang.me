---
layout: default
title: "Finding Hidden Bolide Plumes in Weather-Satellite Archives"
permalink: /astronomy/weather-sat-bolide-plumes/
---

# Finding Hidden Bolide Plumes in Weather-Satellite Archives

*Piaoyang Cui — December 2026*  
[← Back to Home](/)

---

A few days ago I saw a [post on X by @nitarshan](https://x.com/nitarshan/status/2135440252584055211) where a researcher used AI to spot a 1968 underground nuclear test (*Schooner*) accidentally sitting inside an Apollo-8 photograph. Everyone already knew the test had happened; nobody realized an Apollo astronaut had photographed it from orbit.

That got me wondering what else might already exist as a dry row of numbers in a public catalog while quietly waiting to be seen in archival space imagery. NASA's [CNEOS Fireball Database](https://cneos.jpl.nasa.gov/fireballs/) is full of candidates: hundreds of multi-kiloton meteor airbursts detected over the last few decades by U.S. Government sensors, most of them far out over open ocean or empty desert, with nothing public besides a timestamp, coordinates, altitude, and energy.

If you open a regular daytime weather-satellite picture at one of those timestamps, though, you usually just see clouds. Bright marine stratus and sunlit land easily bury the modest dust puff left by a `1–4 kt` bolide. The trick that made everything click was switching to a single quirky wavelength on NOAA's GOES satellites: ABI Band 4 at `1.37 µm`. Water vapor in the lower atmosphere absorbs virtually all sunlight at `1.37 µm`, turning the ocean, terrain, and low weather clouds pitch black. Anything floating `25–45 km` up in the dry stratosphere sits above that water-vapor curtain, catches clean sunlight, and pops out like a white bead on black velvet.

One quick clarification before looking at the image sequences below, because a compact cloud at `2 km/px` looks deceptively like a glowing rock: a fireball itself only burns for a few seconds (`4.4 seconds` for our lead event). The bright dot drifting across five-minute satellite frames is not the meteor surviving in midair — it is the lingering cloud of vaporized, re-condensed meteorite dust left hanging in the stratosphere, carried sideways by high-altitude winds for twenty minutes to an hour. (With one neat exception right before detonation on our very first find.)

Cross-matching the CNEOS catalog against open NOAA GOES and JMA Himawari archives turned up four major bolides (`2018–2025`, `1.1–3.8 kt`) that, as far as I can tell, haven't had weather-satellite images pulled out before — led by a North Pacific airburst that gave us cross-ocean 3D stereo and a bonus mid-flight cameo.

---

## #1: A Compact-Car Airburst Over the North Pacific (`2021-07-05`)

On `2021-07-05` at `03:46:22 UTC`, more than `1,000 km` from major land in the North Pacific (`44.3° N, 164.2° W`), a meteoroid about the size of a compact car (`~3.3–3.9 m` across, weighing roughly `61 metric tons`) skimmed into the atmosphere from the east at `15.7 km/s` on a shallow `14.3°` path and broke apart `43.4 km` up with `1.8 kt` of energy. Detonating that high (`~0.6 MPa` aerodynamic ram pressure) points to a fairly fragile stony or carbonaceous body rather than iron, which normally holds together down below `25 km`.

Until now, the entire public footprint of that explosion was a single row of numbers in NASA CNEOS and an automated GOES-17 lightning-mapper record (`60ecdecf7c25034d707f3534`) showing sensor charts — as far as I could find, no actual satellite image of it had been pulled out before.

[![2021-07-05 North Pacific Bolide in GOES-17 1.37 µm and Himawari-8 500 m Stereo](/assets/images/astronomy/bolide_20210705_goes17_himawari8.png)](/assets/images/astronomy/bolide_20210705_goes17_himawari8.png)  
*Figure 1 (click to enlarge): Top — GOES-17 `1.37 µm` sequence every 5 minutes showing the `03:46 UTC` entry-track transient (cyan) and 25 minutes of stratospheric plume drift (red reticle marks predicted `43.4 km` parallax; green marks the ground footprint). Bottom — Japan's Himawari-8 (`0.64 µm`, `500 m`) catching the same plume from the opposite side of the Pacific as a dark smoke/shadow streak shearing across marine stratus.*

Three different things jump out of this sequence:

- **Twenty-five minutes of clean stratospheric drift:** From `03:51` to `04:11 UTC`, NOAA's GOES-17 (`137.2° W`, 5-minute PACUS cadence) watches the bright white ablation puff appear right on the `43.4 km` parallax ring (red circle) — far offset from the ground coordinates (green circle) — and cruise smoothly west-northwest at `27.6 ± 0.8 m/s` (`~100 km/h`) in the July upper-stratospheric easterlies.
- **Cross-Pacific 3D stereo with Japan's Himawari-8:** To verify the altitude independently (and rule out any ordinary high cloud), I checked Japan's Himawari-8 weather satellite parked `82.1°` of longitude away on the other side of the Pacific (`140.7° E`). In Himawari's sharp `500 m` visible red channel (`0.64 µm`) at `03:50 UTC`, the exact same cloud appears as a dark smoke/shadow ribbon (`−157 DN` dip) against the smooth white marine stratus below, then shears into twin filaments by `04:00 UTC`. Intersecting the two 3D orbital sightlines from `36,000 km` out yields `44.27° N, 164.32° W` at `42.8 km` altitude with a ray miss distance of just `250 meters` — within `0.6 km` of CNEOS's `43.4 km` peak-brightness height and nearly four times higher than tropospheric weather clouds.
- **A lucky mid-flight cameo at `03:46 UTC`:** Look at the second panel in the top row (`03:46 UTC`). There is nothing at the red detonation circle yet — instead, an isolated bright pixel pops up `~52 km` to the east (cyan circle) and is completely gone five minutes later. Why? GOES-17 doesn't shoot an instant global snapshot; its scan mirror sweeps west-to-east across the North Pacific. Its `03:46:17.7 UTC` swath swept past the detonation point a few seconds before the meteoroid arrived (seeing `0.00` signal), then roughly `50 milliseconds` later crossed `~52 km` east right along the incoming `15.7 km/s` trajectory — catching a bright transient at `~58 km` altitude, roughly `3.8 seconds` before peak brightness. The exact same pixel also spiked in GOES-17's `0.86 µm` near-infrared channel (Band 3), carried a clean data-quality flag (`DQF = 0`), was absent five minutes before, five minutes after, and `24 hours` later, and stood out as the sole anomalous spike across `720,000 km²` of dark sky. Unlike the drifting smoke cloud in the following frames, that single-scan dot appears to be a rare in-flight glimpse of the entering fireball itself.

---

## Three More From the Same Sweep

The `1.37 µm` screen didn't stop at one event. Three more CNEOS superbolides popped right out of the GOES archives, each showing off a slightly different piece of atmospheric physics.

[![Additional Stratospheric Bolide Plumes in GOES ABI Band 4 (2023, 2025, and 2018)](/assets/images/astronomy/bolide_plumes_stereo_and_sahara.png)](/assets/images/astronomy/bolide_plumes_stereo_and_sahara.png)  
*Figure 2 (click to enlarge): Top — `2023-08-05` NE Pacific (`3.8 kt`) in GOES-18 and GOES-16 stereo, sheared westward at `~60 m/s`. Middle — `2025-03-27` Eastern Pacific (`2.4 kt`) showing opposite-direction parallax between GOES-16 and GOES-18. Bottom — `2018-11-20` Western Sahara (`1.1 kt`) caught by GOES-16 at Earth's limb glowing at `27 km` after sunset on the ground.*

### #2: A 3.8-Kiloton Plume Stretched by a 218 km/h Jet (`2023-08-05`, NE Pacific)

The heaviest hitter of the batch detonated on `2023-08-05` at `19:54:49 UTC` over the northeastern Pacific (`19.9° N, 131.7° W`) at `21.8 km/s` and `44.0 km` peak altitude. Ninety seconds later (`19:56 UTC`), its ablation cloud flared up as a `42σ` beacon in GOES-18's `1.37 µm` scan.

Over the next ten minutes, you can watch the summer stratopause easterly jet grab the cloud and stretch it due west like taffy at `~60 m/s` (`~218 km/h`). Meanwhile, GOES-16 (`75.2° W`) picked up the same cloud from across the Americas; intersecting the GOES-18 and GOES-16 sightlines puts it at `40.6 km` altitude (`0.34 km` miss distance).

### #3: Opposite-Direction Parallax — and a Buoyant Rise (`2025-03-27`, Eastern Pacific)

If you ever want a visual textbook diagram of orbital parallax, the `2025-03-27` Eastern Pacific bolide (`16:05:23 UTC`, `14.3° N, 111.5° W`, `2.4 kt`, `21.3 km/s`, CNEOS peak `38.1 km`) is hard to beat. Because it exploded roughly halfway between GOES-16 (`75.2° W`) and GOES-18 (`137.0° W`), its height pushes the cloud in opposite directions from the ground circle (green): to the west in GOES-16's view (`8.1σ`) and to the east in GOES-18's view (`6.1σ`).

Even better, both satellites captured clean pairs ten minutes apart (`16:10` and `16:20 UTC`). Triangulating each timestamp separately resolves both its `11.1 m/s` WNW drift and a gentle buoyant climb from `33.4 km` (`0.22 km` ray miss) up to `34.2 km` (`+0.8 km`, `0.39 km` miss) as the heated dust parcel settled into equilibrium.

### #4: Sunlit After Sunset at Earth's Limb (`2018-11-20`, Western Sahara / Morocco)

The fourth event (`2018-11-20 17:30:27 UTC`, `25.3° N, 6.7° W`, `1.1 kt`, `17.4 km/s`, CNEOS peak `27.4 km`) is the curveball of the group. Unlike the three Pacific bolides, Western Sahara sits outside the field of view of GOES's lightning mapper, so this event isn't in NASA's GLM bolide catalog at all.

GOES-16's full-disk imager, however, sees all the way out to Earth's eastern limb (`68.5°` viewing angle). Three minutes after the airburst (`17:30 UTC`), an `11σ` multi-pixel cloud lights up right on the predicted `27.4 km` limb parallax offset in `1.37 µm` — with a matching compact core in GOES-16's `2.25 µm` Band 6. Fifteen minutes later (`17:45 UTC`), sunset had already swept over the Sahara floor below, leaving the desert pitch dark while the bolide cloud `27 km` higher up stayed illuminated by grazing sunlight like a miniature noctilucent beacon over a darkened continent.

---

## Summary & What Didn't Work

| # | Event (UTC) & Location | CNEOS Yield / Peak Alt / Speed | Satellites & Bands | Stereo / Plume Notes |
|---:|---|---|---|---|
| 1 | `2021-07-05 03:46:22`<br>North Pacific (`44.3° N, 164.2° W`) | `1.8 kt` / `43.4 km` / `15.7 km/s` | GOES-17 (`1.37`, `0.86 µm`) + Himawari-8 (`0.64 µm`, `500 m`) | Stereo `42.8 km` (`0.25 km` miss); drift `27.6 m/s` WNW; `03:46 UTC` entry transient (`~58 km`) |
| 2 | `2023-08-05 19:54:49`<br>NE Pacific (`19.9° N, 131.7° W`) | `3.8 kt` / `44.0 km` / `21.8 km/s` | GOES-18 (`1.37 µm`, `42σ`) + GOES-16 (`1.37 µm`) | Stereo `40.6 km` (`0.34 km` miss); sheared W at `60.4 m/s` |
| 3 | `2025-03-27 16:05:23`<br>Eastern Pacific (`14.3° N, 111.5° W`) | `2.4 kt` / `38.1 km` / `21.3 km/s` | GOES-16 (`1.37 µm`, `8.1σ`) + GOES-18 (`1.37 µm`, `6.1σ`) | Opposite-parallax stereo `33.4 → 34.2 km` (`0.22 km` miss); drift `11.1 m/s` WNW |
| 4 | `2018-11-20 17:30:27`<br>Western Sahara (`25.3° N, 6.7° W`) | `1.1 kt` / `27.4 km` / `17.4 km/s` | GOES-16 (`1.37 µm` `11σ`, `2.25 µm`, `68.5°` limb) | Outside GLM FOV; stays sunlit at `27 km` (`+18 min`) after ground sunset |

To sanity-check that the `1.37 µm` pipeline was behaving properly (and not hallucinating noise), I ran it blindly across all `888` NASA CNEOS fireballs (`1988–2026`). It immediately popped out the well-known reference plumes — Viñales, Cuba (`2019-02-01`, `11.5σ`), asteroid `2019 MO` south of Puerto Rico (`2019-06-22`, `13.2σ`), and even the faint GOES-19 plume from the ground-witnessed Ceará, Brazil bolide (`2025-09-09`, `0.44 kt`).

For balance, plenty of other archives we checked came up empty-handed:

- **Sentinel-2 (`10 m`) and Landsat (`15–30 m`):** Across `428` daytime CNEOS bolides, orbital swaths kept missing by tens of kilometers or hitting overcast decks. The closest timing of all (`2026-05-21`, Sentinel-2B within `−0.4 min`) had its swath edge stop `~35 km` west under `98%` clouds.
- **VIIRS Nighttime Day/Night Band:** Across `272` nighttime CNEOS events (`2012–2026`), eleven fell inside a 6-minute granule, with zero direct scanline intersections during the few-second flash.
- **Broadband visible MODIS/VIIRS (`250–375 m`) and Himawari RGB:** Checking `22` big `0.4–33 kt` overpasses (including `2009-10-08` Indonesia `33 kt` and `2010-12-25` Pacific `9.7 kt`) mostly ran straight into low cloud clutter.

That contrast is what makes GOES Band 4 so much fun. Once `1.37 µm` blacks out the troposphere, geostationary weather satellites staring continuously at half the planet every 5–10 minutes turn into an accidental stratospheric bolide archive.

---

## Receipts & Open Data Links

All four bolides were already logged as sensor records in NASA's [CNEOS Fireball Database](https://cneos.jpl.nasa.gov/fireballs/), and the three Pacific events have automated `777.4 nm` lightning-mapper chart pages on NASA's [GOES GLM Bolide Portal](https://neo-bolide.ndc.nasa.gov/) (`60ecdecf7c25034d707f3534`, `64dbf527c417dd067aaa23ab`, and `67e6cebb82bd0b3dc9464c4d`). Every image above comes straight from public NOAA Open Data AWS buckets (`noaa-goes16`, `noaa-goes17`, `noaa-goes18`, and `noaa-himawari8`). Happy to be corrected if any of these four were already pulled out and posted somewhere else.

You can download the plain-text event table (CNEOS parameters, GLM record IDs, stereo metrics, and exact NOAA GOES / JMA Himawari source filenames) here:  
[Download `goes_bolide_plumes_summary.txt`](/assets/astronomy/goes_bolide_plumes_summary.txt)

<details>
<summary>Show event parameters, stereo metrics, and raw NOAA/JMA filenames</summary>
<pre><code>STRATOSPHERIC BOLIDE PLUMES RECOVERED IN GOES ABI 1.37 UM &amp; HIMAWARI-8 IMAGERY (2018-2025)
==========================================================================================

Event #1: 2021-07-05 03:46:22 UTC | North Pacific (44.3 N, 164.2 W)
  CNEOS    : 1.8 kt | peak alt 43.4 km | v = 15.7 km/s (W, ~14.3 deg entry) | est. ~3.3-3.9 m (~61 t)
  GLM-17   : record 60ecdecf7c25034d707f3534 (777.4 nm flash 03:46:20.6-03:46:25.0 UTC, peak 03:46:23.58)
  Stereo   : GOES-17 (137.2 W, C04) + Himawari-8 (140.7 E, B03 500 m), 82.1 deg baseline
             triangulated 44.27 N, 164.32 W, alt 42.76 km (0.25 km 3D ray miss); drift 27.6 +/- 0.8 m/s WNW
  Transient: 03:46 UTC RadC Swath 1 (s03:46:17.7 UTC), +2.20 W/(m^2 sr um) C04 &amp; +19.2 C03, ~52 km E (~58 km alt, t ~ -3.8 s)
  Files    : OR_ABI-L1b-RadC-M6C04_G17_s20211860341177_e20211860343550_c20211860343581.nc
             OR_ABI-L1b-RadC-M6C04_G17_s20211860346177_e20211860348550_c20211860348581.nc
             OR_ABI-L1b-RadC-M6C03_G17_s20211860346177_e20211860348550_c20211860348580.nc
             OR_ABI-L1b-RadC-M6C04_G17_s20211860351177_e20211860353550_c20211860353568.nc
             OR_ABI-L1b-RadC-M6C04_G17_s20211860356177_e20211860358550_c20211860358575.nc
             OR_ABI-L1b-RadC-M6C04_G17_s20211860401177_e20211860403550_c20211860403567.nc
             OR_ABI-L1b-RadC-M6C04_G17_s20211860411177_e20211860413550_c20211860413579.nc
             HS_H08_20210705_0340_B03_FLDK_R05_S0210.DAT.bz2
             HS_H08_20210705_0350_B03_FLDK_R05_S0210.DAT.bz2
             HS_H08_20210705_0400_B03_FLDK_R05_S0210.DAT.bz2

Event #2: 2023-08-05 19:54:49 UTC | NE Pacific (19.9 N, 131.7 W)
  CNEOS    : 3.8 kt | peak alt 44.0 km | v = 21.8 km/s
  GLM      : record 64dbf527c417dd067aaa23ab (GLM-16, GLM-18)
  Stereo   : GOES-18 (RadC C04, +1.27, 42 sigma) + GOES-16 (RadF C04), 62 deg baseline
             triangulated alt 40.59 km (0.34 km ray miss); drift 60.4 m/s W (59.4-61.3 m/s)
  Files    : OR_ABI-L1b-RadC-M6C04_G18_s20232171951170_e20232171953543_c20232171953576.nc
             OR_ABI-L1b-RadC-M6C04_G18_s20232171956170_e20232171958543_c20232171958570.nc
             OR_ABI-L1b-RadC-M6C04_G18_s20232172001170_e20232172003543_c20232172003573.nc
             OR_ABI-L1b-RadC-M6C04_G18_s20232172006170_e20232172008543_c20232172008571.nc
             OR_ABI-L1b-RadF-M6C04_G16_s20232171950202_e20232171959510_c20232171959536.nc
             OR_ABI-L1b-RadF-M6C04_G16_s20232172000202_e20232172009510_c20232172009530.nc

Event #3: 2025-03-27 16:05:23 UTC | Eastern Pacific (14.3 N, 111.5 W)
  CNEOS    : 2.4 kt | peak alt 38.1 km | v = 21.3 km/s
  GLM      : record 67e6cebb82bd0b3dc9464c4d (GLM-16, GLM-18)
  Stereo   : GOES-16 (75.2 W, +0.85, 8.1 sigma) + GOES-18 (137.0 W, +0.64, 6.1 sigma), opposite parallax
             16:10 UTC alt 33.35 km (0.22 km miss) -&gt; 16:20 UTC alt 34.18 km (0.39 km miss); drift 11.1 m/s WNW
  Files    : OR_ABI-L1b-RadF-M6C04_G16_s20250861600208_e20250861609516_c20250861609533.nc
             OR_ABI-L1b-RadF-M6C04_G16_s20250861610208_e20250861619516_c20250861619534.nc
             OR_ABI-L1b-RadF-M6C04_G16_s20250861620208_e20250861629516_c20250861629533.nc
             OR_ABI-L1b-RadF-M6C04_G18_s20250861600219_e20250861609528_c20250861609571.nc
             OR_ABI-L1b-RadF-M6C04_G18_s20250861610219_e20250861619527_c20250861619556.nc
             OR_ABI-L1b-RadF-M6C04_G18_s20250861620219_e20250861629528_c20250861629556.nc

Event #4: 2018-11-20 17:30:27 UTC | Western Sahara / Morocco (25.3 N, 6.7 W)
  CNEOS    : 1.1 kt | peak alt 27.4 km | v = 17.4 km/s | SZA = 86.6 deg
  GLM      : none (outside GOES GLM field of view)
  Limb View: GOES-16 (68.5 deg viewing angle) C04 +0.85 (11 sigma) at 17:30 UTC; still sunlit at 17:45 UTC (0.29 vs 0.00)
             C06 (2.25 um) core 0.18 vs 0.03 at 17:30 UTC
  Files    : OR_ABI-L1b-RadF-M3C04_G16_s20183241715341_e20183241726108_c20183241726139.nc
             OR_ABI-L1b-RadF-M3C04_G16_s20183241730341_e20183241741108_c20183241741141.nc
             OR_ABI-L1b-RadF-M3C04_G16_s20183241745341_e20183241756108_c20183241756141.nc
             OR_ABI-L1b-RadF-M3C06_G16_s20183241715341_e20183241726114_c20183241726149.nc
             OR_ABI-L1b-RadF-M3C06_G16_s20183241730341_e20183241741114_c20183241741144.nc</code></pre>
</details>
