---
layout: default
title: "Hunting Hidden Meteors in Archival ISS Night Photos"
permalink: /astronomy/iss-undocumented-bolides/
---

# Hunting Hidden Meteors in Archival ISS Night Photos

*Piaoyang Cui — December 2026*  
[← Back to Home](/)

---

If you watch NASA's nighttime time-lapses shot from the International Space Station, everything feels serene: the Milky Way wheels overhead, a neon-green ribbon of airglow hugs the curved horizon, and thunderstorms pop softly in the clouds below. Behind each of those clips is a full-frame Nikon DSLR sitting in the Cupola window with a wide-open `28 mm f/1.4` lens, clicking off `1` to `1.6 second` exposures all night long at `ISO 3,200–32,000`.

Hundreds of thousands of those individual frames sit publicly on NASA's [Gateway to Astronaut Photography of Earth](https://eol.jsc.nasa.gov/), almost all of them uncaptioned (`Image Caption: none`). And here is the fun part: a wide-angle `f/1.4` camera `400 km` above Earth watches roughly a million square kilometers of upper atmosphere at once. When a pebble-sized meteoroid slams into the mesosphere and flashes for a single second, it can paint a dramatic streak across one frame — and vanish completely by the next. In a 30-fps time-lapse video, that entire explosion lasts one-thirtieth of a second, faster than a blink. Almost nobody ever notices it.

I wondered what was hiding in those unannotated night passes if you let a small script do the squinting instead. So I scanned NASA's archival nighttime sequences across major meteor showers and dark-limb Milky Way passes (`~7,300+` frames in total), looking for razor-thin streaks that appear in one single exposure and disappear immediately before and after.

Out of all the noise, lightning, and glinting hardware, three previously undocumented captures jumped right off the screen — led by a textbook green-to-white Perseid fireball over the Central African rainforest.

---

## #1: A Peak-Night Perseid Over Central Africa (`ISS044-E-47992`)

The flagship find was hiding in plain sight inside Expedition 44's `milkyway_iss_20150812` sequence (`392` frames), shot on the peak night of the 2015 Perseid meteor shower with a Nikon D4 (`28 mm f/1.4`, `1.6 s`, `ISO 12,800`).

In frame `ISS044-E-47992` (`2015-08-12 23:20:03.6–05.2 UTC`), right below the curved green airglow limb and above a purple thunderstorm popping over Africa, sits a `259 px` (`3.9°`) streak that looks almost too colorful to be real: a long, glowing emerald-green needle on the right that snaps abruptly into a blazing white-pink flare on the left. Check the frame taken `3.6 seconds` earlier (`ISS044-E-47991`) and the one taken `3.7 seconds` later (`ISS044-E-47993`): completely gone.

[![ISS044-E-47992 Undocumented Perseid Bolide Over Central Africa](/assets/images/astronomy/iss_bolide_iss044_47992.png)](/assets/images/astronomy/iss_bolide_iss044_47992.png)  
*Figure 1 (click to enlarge): Top left — the full `4928 × 3280 px` frame with Antares, Saturn, and Alpha Centauri anchoring the star-field compass. Top right — native-resolution triplet showing the streak appearing for a single 1.6 s frame. Bottom — the RGB color jump along the trail and the side-view limb geometry.*

The best part of this photo is how much physics you can read straight out of a single JPEG:

- **A built-in star compass points straight to Comet Swift-Tuttle.** Antares, Saturn, and Alpha Centauri are all sitting cleanly in the same frame. Solving the camera orientation from those three anchors (to `0.28°` RMS) and tracing the meteor backward across the sky lands just `2.85°` from the Perseid radiant — moving away from it on peak night (`v ≈ 59 km/s`).
- **Why it starts out neon green.** For the first `127 px`, the streak is almost pure green (`G/R = 4.2`, with practically zero blue). That is the classic calling card of a very fast meteoroid plowing through the upper mesosphere (`~100–110 km`): the shock wave excites atomic oxygen into its forbidden `557.7 nm` aurora-green transition. Even better, you can watch that green glow fade behind the meteoroid over `~30 px` of linearized e-folding length — which translates to a decay time of `τ ≈ 0.48 s`, right in line with oxygen's `0.74 s` unquenched radiative lifetime shortened slightly by air collisions near `95–100 km`.
- **The sudden snap into a flare.** Then, across a razor-sharp `~8 px` (`~0.12 s`) boundary, red and blue light erupt all at once as the fragile cometary grain hits denser air and disintegrates into a `72 px` (`1.08°`) white-magenta terminal flare (glowing nitrogen bands and hot continuum). At `59 km/s` from `~1,070 km` away, that flare takes `~1.14 s` — tucking neatly inside the camera's `1.6 s` shutter.
- **Where it happened.** At the moment of the photo, the ISS was cruising `402 km` over `6.6° N, 24.2° E`. Looking `20.8°` below horizontal (just under the `17.4°` tangent to the `92 km` airglow layer) puts the meteor `~1,050–1,115 km` away above `~1.6° N, 16.4° E` — deep over the Sangha rainforest along the northern Republic of the Congo / southeastern Cameroon border.

Unsurprisingly, nobody on the ground reported a 1-second midnight flash over the Congo basin, GOES-GLM did not launch until later, NASA's CNEOS catalog only catches much bigger airbursts, and the NASA photo page simply says `Image Caption: none`.

---

## #2: A Double-Pop Fireball Beneath SpaceX Dragon (`ISS059-E-60253`)

The second capture popped out of Expedition 59's `Earth Glow and Stars` sequence (`620` frames), shot in May 2019 on a Nikon D5 (`28 mm f/1.4`, `1.0 s`, `ISO 3,200`).

In `ISS059-E-60253` (`2019-05-10 07:14:04.1–05.1 UTC`), framed right underneath the docked SpaceX CRS-17 Dragon capsule and Canadarm2, a bright `142 px` (`1.87°`) streak plunges steeply toward the dark Central Equatorial Pacific (`~5.1° N, 142.8° W`). Again, it is absent `2.2 seconds` earlier (`ISS059-E-60252`) and `2.9 seconds` later (`ISS059-E-60254`). Look closely at the native crop and the RGB curve and you can see two distinct pops along the fall: a blue-violet flare halfway down, a brief dip, and then a sharp white terminal burst right at the bottom tip.

[![Two Additional Undocumented ISS Night-Limb Captures: ISS059-E-60253 and ISS060-E-22378](/assets/images/astronomy/iss_bolides_iss059_iss060.png)](/assets/images/astronomy/iss_bolides_iss059_iss060.png)  
*Figure 2 (click to enlarge): Top row — `ISS059-E-60253` plunging beneath the docked CRS-17 Dragon over the Central Pacific. Bottom row — `ISS060-E-22378` slicing steeply beneath the airglow limb over the Coral Sea at local midnight.*

Whenever you spot a bright single-frame streak over an ocean, two boring explanations have to be ruled out immediately: a glinting satellite, or a weird lightning bolt. Both fall apart cleanly here:

- **No sunlit satellites allowed:** At `5.1° N, 142.8° W`, the Sun was `50.0°` below the horizon. Earth's shadow cone towered `3,546 km` straight up into space, leaving every low-Earth satellite in complete pitch black. Meanwhile, projecting the `1.87°` trail to the `~598 km` slant distance gives `~19.6 km` covered in `≤ 1.0 s` — a sideways speed of at least `20 km/s`, far faster than any orbiting spacecraft.
- **No storms within 1,800 km:** Geostationary GOES-17 (`137.2° W`) happened to be staring almost straight down at this patch of Pacific. Checking raw GOES-17 lightning-mapper (GLM) telemetry across a giant `30° × 35°` box for 80 seconds around the photo returned exactly `0` lightning groups. (Fun coincidence: the fireball also fell `+63.5 hours` into a `199.1-hour` May 2019 outage of NASA's public GLM bolide portal — though as the brightness calibration showed, it was too faint to trigger GLM anyway.)

And here is the plot twist: even though the three streaks look roughly the same brightness in the raw JPEGs, this one was shot at `ISO 3,200` — `4×` less sensitive than the Perseid and `10×` less sensitive than #3. Once you account for ISO, this quiet Pacific plunge turns out to be the heavyweight of the three, peaking brighter than Venus (M<sub>v</sub> ≈ `−5.7`).

---

## #3: A Midnight Plunger Over the Coral Sea (`ISS060-E-22378`)

The third find showed up in Expedition 60's `The Milky Way` sequence (`225` frames, Nikon D5, `28 mm f/1.4`, `1.0 s`, `ISO 32,000`), flying over the Coral Sea north of Australia and New Zealand (`~15° S, 155° E`).

In `ISS060-E-22378` (`2019-08-04 14:11:06.9–07.9 UTC`), a crisp blue-white streak dives at a steep `61.5°` angle directly below the green airglow limb — absent `2.2 s` before (`22377`) and `3.1 s` after (`22379`). At `~942 km` slant distance, the `122–141 px` (`1.6–1.9°`) line covers `~27–31 km` in under a second (v<sub>⊥</sub> ≥ `27–31 km/s`), cutting roughly `8×` longer than and nearly perpendicular to the slight horizontal motion blur on faint surface lights in the same crop. Because it was essentially local midnight (`Sun = −83.5°`), Earth's shadow stretched `50,081 km` out past geostationary orbit — no sunlit satellite could possibly be up there.

The twist here flips #2 on its head. Because the astronaut had pushed the Nikon D5 all the way to `ISO 32,000`, a streak that looks every bit as dramatic on screen actually came from a tiny pebble. Once calibrated, its peak absolute magnitude lands near M<sub>v</sub> ≈ `−3.5` — just shy of the classical M<sub>v</sub> = `−4` fireball threshold. So to keep myself honest, #3 is really a bright meteor / borderline fireball rather than a full-blown bolide, and a great demonstration of how absurdly sensitive modern full-frame sensors are from orbit.

---

## Weighing a Space Pebble From 1,000 km Away

How big were the rocks that made these streaks? At first glance, trying to do photometry on 8-bit NASA JPEGs sounds sketchy — especially when bright stars saturate straight to `255`.

Turns out you can calibrate them surprisingly well using two completely independent yardsticks on `ISS044-E-47992`:

1. **The star-halo trick:** Even though bright stars clip at their dead centers at `ISO 12,800`, their soft outer halos ("wings") do not. After measuring the camera's true point-spread width from `315` faint unsaturated field stars (`σ = 1.03 px`), I fit the unsaturated wings of `8` cataloged stars in Scorpius and Ophiuchus (`V = 3.41–4.79`) shining right through the same ISS window. Their median zero point came out to `ZP = 8.67 mag` (`2,946` linearized pixel-units for a `V = 0` star in `1.6 s`).
2. **Pure camera physics:** Ignoring the stars completely and just calculating how many photons a `20 mm` entrance pupil (`28 mm f/1.4`) puts onto a Nikon D4 sensor at `ISO 12,800` gives `ZP = 8.83 mag` (`3,400` pixel-units) — `0.16 mag` brighter than the in-frame stars, which is almost exactly the `~10–15%` transmission loss you expect from shooting through multi-pane ISS Cupola glass.

Splitting the difference (`ZP = 8.75 mag`) and scaling across exposure times, ISOs, and the D4-to-D5 pixel-count bump (`1.277×`) lets us turn linearized streak brightness straight into radiated light, kinetic yield, mass, and size:

[![Star-Calibrated Photometry and Physical Energy Scale Across All Three ISS Captures](/assets/images/astronomy/iss_bolides_photometry_scale.png)](/assets/images/astronomy/iss_bolides_photometry_scale.png)  
*Figure 3 (click to enlarge): Left — the two independent zero-point calibrations on `ISS044-E-47992` agreeing within `0.16 mag`. Right — where all three captures land in kinetic yield, peak M<sub>v</sub>, and physical size.*

| # | NASA Photo ID | Date & UTC | Location | ISO / Exp | Slant Range | Peak M<sub>v</sub> | Kinetic Yield | Est. Mass | Est. Size |
|---:|---|---|---|---|---:|---:|---|---|---|
| **1** | **`ISS044-E-47992`** | `2015-08-12 23:20:03.6` | Congo / Cameroon | `12,800` / `1.6 s` | `1,070 km` | `−4.9` | `~0.50 kg TNT`<br>*(0.24–1.6 kg)* | `~1.2 g`<br>*(0.5–4 g)* | `~1.5 cm` (marble–cherry)<br>*(1.0–2.5 cm)* |
| **2** | **`ISS059-E-60253`** | `2019-05-10 07:14:04.1` | Central Pacific | `3,200` / `1.0 s` | `598 km` | `−5.7` | `~1.2 kg TNT`\*<br>*(0.33–4.3 kg)* | `~8 g`<br>*(1.4–58 g)* | `~1.9 cm` (grape–golf ball)<br>*(1.0–4.2 cm)* |
| **3** | **`ISS060-E-22378`** | `2019-08-04 14:11:06.9` | Coral Sea | `32,000` / `1.0 s` | `942 km` | `−3.5`† | `~0.14 kg TNT`<br>*(0.05–0.45 kg)* | `~0.6–1 g`<br>*(0.1–3 g)* | `~0.9–1.0 cm` (pea–marble)<br>*(0.5–2.0 cm)* |

*\*With `63` clipped pixels across its two flares, #2 could plausibly top out around `~5–10 kg TNT` (`~3–5 cm`, M<sub>v</sub> ≈ `−6.5` to `−7`) if the brief spikes peaked much brighter than `DN = 255` — still far below GOES-17 GLM's M<sub>v</sub> ≈ `−12` to `−15` trigger threshold.*  
*†Just below the classical M<sub>v</sub> = `−4` fireball cutoff (bright meteor / borderline fireball).*

A few honest caveats before getting carried away: single-frame JPEG photometry carries roughly a factor of `3–5` uncertainty in kinetic energy (unknown exact entry speeds for #2 and #3, luminous efficiency `τ`, green-line bias on #1, and flare clipping on #2), though taking a cube root for diameter (D ∝ m<sup>1/3</sup>) shrinks that to `~40–60%`.

What really makes me smile is the sheer scale contrast. You do not need a Chelyabinsk-style asteroid to light up an astronaut's camera from orbit — a one-gram crumb of Comet Swift-Tuttle the size of a cherry, hitting the atmosphere at `59 km/s`, packs half a kilogram of TNT and paints a `4°` emerald-and-white streak across Central Africa. By comparison, the meter-wide CNEOS superbolides that show up on weather and defense satellites are roughly a million times more energetic (`10¹²–10¹³ J` vs. `10⁶–10⁷ J`).

---

## How the Hunt Worked (and All the Things That Fooled My Script)

If you try to run a naive frame-difference detector on ISS night sequences, everything triggers it: stars and city grids shift `2–4 px` every frame, aurora curtains shimmer across the horizon, and thunderstorms flash underneath.

The trick that made scanning thousands of frames fast was dead simple: pull the lightweight preview JPEGs from NASA EOL, take the `9×9` to `15×15` spatial max-dilation of the neighboring frames (`t − 1` and `t + 1`) to wipe out drifting stars and cities, threshold what is left (`> 22–28 DN`), and run weighted PCA to keep only razor-thin straight lines. Every top hit went onto a `[t − 1 | t | t + 1 | context]` contact sheet for human eyeballs, and only real survivors got pulled at full 16–20 megapixel resolution.

Along the way, I audited `105` unannotated nighttime ISS sequences and ran the detector over `10` more meteor-shower passes (`~6,900` additional frames across the `2011` Orionids, `2011` Geminids, `2012` Quadrantids, `2018` Draconids outburst, `2018` Northern Taurids, `2019` Eta Aquariids, `2019` Southern Taurids, `2019` Quadrantids, `2019` Leonids, and `2024` Leonids on `ISS072`'s Nikon Z9). Plenty of candidates looked exciting at thumbnail size before collapsing immediately at full resolution:

- **Tropospheric lightning pretending to be meteors:** `ISS072-E-359987` and `ISS060-E-22428` turned out to be sharp cloud flashes.
- **Station-hardware trickery:** `ISS057-E-35231` and `ISS057-E-35200` produced crisp, thin linear streaks — until full-res inspection revealed thunderstorm flashes reflecting straight off the ISS solar-panel struts.
- **Geography in disguise:** `ISS061-E-28676` through `28680` lit up the streak score five frames in a row with the illuminated coastline of Baja California drifting cleanly across the bottom of the frame.

---

## Receipts & Raw NASA Photo Links

Before writing this up, I checked NASA's CNEOS fireball database, NASA's GOES GLM Bolide Portal (plus raw GOES-17 telemetry for `ISS059-E-60253`), AMS/IMO fireball logs, NASA EOL captions and video descriptions, and web search indexes for all three photo IDs:

- [`ISS044-E-47992`](https://eol.jsc.nasa.gov/SearchPhotos/photo.pl?mission=ISS044&roll=E&frame=47992) (2015-08-12 Perseid, Congo / Cameroon)
- [`ISS059-E-60253`](https://eol.jsc.nasa.gov/SearchPhotos/photo.pl?mission=ISS059&roll=E&frame=60253) (2019-05-10 double-flare, Central Pacific)
- [`ISS060-E-22378`](https://eol.jsc.nasa.gov/SearchPhotos/photo.pl?mission=ISS060&roll=E&frame=22378) (2019-08-04 steep midnight meteor, Coral Sea)

None appear to have been previously captioned or documented, and every full-resolution JPEG is sitting publicly on NASA EOL if you want to pull them down and look for yourself.

You can download the complete plain-text summary (direct NASA EOL URLs, exact EXIF timestamps for all three triplets, geometry, the 8-star zero-point calibration list, and photometry bounds) here:  
[Download `iss_bolide_catalog_and_photometry.txt`](/assets/astronomy/iss_bolide_catalog_and_photometry.txt)

<details>
<summary>Show archival photo IDs, EXIF triplets, and photometry summary</summary>
<pre><code>UNDOCUMENTED BOLIDES &amp; BRIGHT METEORS IN ARCHIVAL ISS PHOTOGRAPHY (2015–2019)
================================================================================
Event #1: ISS044-E-47992 | 2015-08-12 23:20:03.60–05.20 UTC | Nikon D4, 28mm f/1.4, 1.6s, ISO 12800
  Triplet  : ISS044-E-47991 (23:20:00.00, Absent) | 47992 (Bolide) | 47993 (23:20:07.30, Absent)
  Geometry : ISS 6.6 N, 24.2 E (402 km); footprint ~1.6 N, 16.4 E; dip -20.8 deg; d ~ 1,070 km
  Radiant  : 2.85 deg from 109P/Swift-Tuttle Perseids radiant (3-anchor RMS 0.28 deg)
  Pixels   : (3333.7, 1708.0) -&gt; (3069.4, 1678.3), 259 px (3.9 deg); 127 px O I 557.7 nm + 72 px flare
  Physics  : flux_lin=697.6 (8 sat px) | E_rad ~7.3e4 J | Peak M_v ~ -4.9 | ~0.50 kg TNT (0.24–1.6) | ~1.2 g | ~1.5 cm

Event #2: ISS059-E-60253 | 2019-05-10 07:14:04.10–05.10 UTC | Nikon D5, 28mm f/1.4, 1.0s, ISO 3200
  Triplet  : ISS059-E-60252 (07:14:01.90, Absent) | 60253 (Bolide) | 60254 (07:14:07.03, Absent)
  Geometry : Footprint ~5.1 N, 142.8 W; dip -35.0 deg; d ~ 598 km; Sun -50.0 deg (umbra 3,546 km)
  Pixels   : (1927.6, 3003.4) -&gt; (1890.4, 3140.4), 142 px (1.87 deg, ~19.6 km, v_perp &gt;= 20 km/s)
  GOES-17  : 0 GLM lightning groups in 30x35 deg box (10 S–20 N, 160 W–125 W) over 07:13:00–07:14:20 UTC
  Physics  : flux_lin=656.0 (63 sat px) | E_rad ~1.0e5 J | Peak M_v ~ -5.7 | ~1.2 kg TNT (0.33–4.3)* | ~8 g | ~1.9 cm

Event #3: ISS060-E-22378 | 2019-08-04 14:11:06.90–07.90 UTC | Nikon D5, 28mm f/1.4, 1.0s, ISO 32000
  Triplet  : ISS060-E-22377 (14:11:04.70, Absent) | 22378 (Meteor) | 22379 (14:11:10.03, Absent)
  Geometry : Coral Sea (~15 S, 155 E); dip -23.8 deg; d ~ 942 km; Sun -83.5 deg (umbra 50,081 km)
  Pixels   : Centered near (3148, 3522), 122–141 px (1.6–1.9 deg, ~27–31 km, v_perp &gt;= 27–31 km/s; 61.5 deg plunge)
  Physics  : flux_lin=539.4 (30 sat px) | E_rad ~1.6e4 J | Peak M_v ~ -3.5 | ~0.14 kg TNT (0.05–0.45) | ~0.6–1 g | ~0.9–1.0 cm

Zero-Point Cross-Check (ISS044-E-47992, Nikon D4, 28mm f/1.4, 1.6s, ISO 12800):
  Method A (8 Scorpius/Ophiuchus star wing-fits, V=3.41–4.79) : ZP = 8.67 mag (F_V0 = 2,946 lin-px)
  Method B (First-principles Nikon D4 QE/pupil/full-well)     : ZP = 8.83 mag (F_V0 = 3,400 lin-px)
  Adopted geometric mean                                       : ZP = 8.75 mag (F_V0 = 3,165 lin-px)</code></pre>
</details>
