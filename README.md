# VoltQuote: CCTV Storage, PoE Budget & DORI Lens Math for Installers

Practical sizing formulas for CCTV and low-voltage jobs, plus a free browser toolkit that does the math for you:

**Free online tool:** https://voltquote.axiom-studio.workers.dev

- [Storage & Bandwidth Calculator](https://voltquote.axiom-studio.workers.dev/storage): NVR/HDD size, retention days, total Mbps
- [PoE Budget Checker](https://voltquote.axiom-studio.workers.dev/poe): switch budget, 80% headroom, port standard, cable length
- [Lens & DORI Calculator](https://voltquote.axiom-studio.workers.dev/lens): FOV, scene width, detect/observe/recognize/identify distances
- [Quote Builder](https://voltquote.axiom-studio.workers.dev/quote): equipment, cabling and labour quote with PDF export
- [Cable Labels](https://voltquote.axiom-studio.workers.dev/labels) and [Field Forms](https://voltquote.axiom-studio.workers.dev/forms)

No sign-up. Everything runs locally in your browser.

---

## 1. CCTV / NVR storage and bitrate math

### Core formula

```
GB per day (per camera) = bitrate (Mbps) × 3600 × recording hours per day ÷ 8 ÷ 1000
Total TB              = Σ (GB per day × camera count × motion %) × retention days ÷ 1000
```

- Divide by 8 to convert megabits to megabytes; divide by 1000 for GB (decimal, matching drive labels).
- **Motion %** is the share of time the camera actually records. 100% = continuous recording; motion-only recording might be 30–50% depending on the scene.
- Record **hours per day** if you use schedules (for example, 12 h overnight).

### Typical baseline bitrates (25 fps, continuous, medium scene complexity)

| Resolution | H.264 | H.265 | H.265+ (smart codec) |
|---|---|---|---|
| 2 MP (1080p) | 4.0 Mbps | 2.0 Mbps | 1.2 Mbps |
| 4 MP | 6.0 Mbps | 3.0 Mbps | 1.8 Mbps |
| 5 MP | 7.5 Mbps | 3.8 Mbps | 2.2 Mbps |
| 8 MP (4K) | 12.0 Mbps | 6.0 Mbps | 3.6 Mbps |

These are planning baselines, not guarantees. Busy scenes (traffic, trees, rain, low light noise) push bitrates up. If the camera reports its configured bitrate, use that.

**Frame-rate scaling.** Bitrate does not scale perfectly linearly with fps because of the I-frame floor. A reasonable approximation:

```
bitrate(fps) ≈ baseline_25fps × (0.35 + 0.65 × fps / 25)
```

### Worked example

8 × 4 MP cameras, H.265, 25 fps, continuous, 30-day retention:

```
per camera per day = 3.0 × 3600 × 24 / 8 / 1000 = 32.4 GB
8 cameras per day  = 259.2 GB
30 days            = 7,776 GB ≈ 7.78 TB
```

### Picking the drive

Drives lose roughly 10% to formatting and filesystem overhead, so size against usable capacity:

```
required raw TB = required TB / 0.9 = 7.78 / 0.9 ≈ 8.64 TB  →  one 10 TB surveillance drive
```

Also check the NVR's maximum capacity per bay and total bandwidth (here 8 × 3.0 = 24 Mbps incoming). Use surveillance-rated drives for 24/7 writes.

---

## 2. PoE budget with 80% headroom

### Budget check

```
used W            = Σ (quantity × watts per device)
utilization %     = used W / switch PoE budget W × 100
recommended max W = switch PoE budget W × 0.80
headroom OK       = used W ≤ recommended max W
```

Why 80%? IR illuminators and heaters draw more at night and in cold weather, PTZ motors peak while moving, and power supplies derate with heat in closed cabinets. Leaving ~20% spare avoids random night-time dropouts.

### Per-port standard check

| Standard | PSE max output (switch) | PD max input (device) |
|---|---|---|
| 802.3af (PoE) | 15.4 W | 12.95 W |
| 802.3at (PoE+) | 30 W | 25.5 W |
| 802.3bt Type 3 (PoE++) | 60 W | 51 W |
| 802.3bt Type 4 (PoE++) | 90 W | 71.3 W |

- The switch port standard must be **equal or higher** than what the device requires.
- Device wattage must not exceed the port's PSE maximum.
- Copper channel length: **maximum 100 m** (IEEE 802.3), including patch leads.
- Port count: devices ≤ PoE ports available.

### Worked example

A 120 W, 8-port 802.3at switch with 6 × 4 MP IR cameras at 9 W each and 1 PTZ at 25 W:

```
used = 6 × 9 + 25 = 79 W
80% of 120 W = 96 W  → 79 W ≤ 96 W  ✔ headroom OK
ports used = 7 / 8   ✔
PTZ 25 W ≤ 30 W per 802.3at port ✔
```

---

## 3. Lens, field of view and DORI coverage (EN 62676-4)

### Field of view and scene width

```
HFOV (rad)     = 2 × atan(sensor width mm / (2 × focal length mm))
scene width m  = distance m × sensor width mm / focal length mm
scene height m = distance m × sensor height mm / focal length mm
```

Common sensor sizes (approx. active area):

| Sensor | Width × height (mm) |
|---|---|
| 1/4" | 3.6 × 2.7 |
| 1/3" | 4.8 × 3.6 |
| 1/2.8" | 5.37 × 3.02 |
| 1/2" | 6.4 × 4.8 |
| 1/1.8" | 7.18 × 5.32 |
| 1" | 13.2 × 8.8 |

### Pixel density and DORI

```
PPM (pixels per metre) at distance = horizontal resolution px / scene width m
distance for a target PPM          = (horizontal resolution px / PPM) × focal length mm / sensor width mm
```

| DORI level | Minimum pixel density |
|---|---|
| Detect | 25 px/m |
| Observe | 62 px/m |
| Recognize | 125 px/m |
| Identify | 250 px/m |

### Worked example

4 MP camera (2688 px horizontal), 1/2.8" sensor (5.37 mm wide), 4 mm lens, target at 10 m:

```
scene width = 10 × 5.37 / 4 = 13.4 m
PPM         = 2688 / 13.4 ≈ 200 px/m  → "Recognize" level at 10 m
Identify distance  = (2688 / 250) × 4 / 5.37 ≈ 8.0 m
Recognize distance = (2688 / 125) × 4 / 5.37 ≈ 16.0 m
Observe distance   = (2688 / 62)  × 4 / 5.37 ≈ 32.3 m
Detect distance    = (2688 / 25)  × 4 / 5.37 ≈ 80.1 m
```

Use these distances to decide lens choice and camera placement before you quote.

---

## 4. From sizing to a quote

Once storage, PoE and lens coverage are settled, the [Quote Builder](https://voltquote.axiom-studio.workers.dev/quote) turns the equipment list, cabling and labour into a client-facing PDF quote.

## Optional: Offline Installer Job Pack ($15)

If you want ready-made paperwork for the rest of the job, the **VoltQuote CCTV & Low-Voltage Installer Job Pack** is an optional one-time $15 download:

- 12 editable Word / Excel / PDF client forms (quotation & scope of work, site survey, cable run & patch-panel schedule, IP schedule, handover & training sign-off, change order, service report, maintenance agreement, and more)
- 6 field crew SOP checklists (site survey, PoE & Cat6 cabling, NVR commissioning, access control fail-safe vs fail-secure, troubleshooting, closeout)
- Auto-calculating Excel quote workbook with markup and margin tracking

**Get the Job Pack:** https://grokster248.gumroad.com/l/uioofo
Details: https://voltquote.axiom-studio.workers.dev/pack

The free web tools above stay free; the pack is only for installers who want offline Excel/Word templates.

---

## Disclaimer

Results are planning estimates. Always confirm against the camera, NVR, switch and drive datasheets for the specific models you install.

## License

MIT. See [LICENSE](LICENSE).
