# Foundry Environment & Architecture Design

## 1. Overall Foundry Layout
The foundry is layered vertically and horizontally to contrast **extreme industrial heat** against **cool precision stone**:

- **Lower Basin (Molten Channel):** Deep slag trenches glowing orange-red (`#c2410c` → `#f97316`), casting upward rim light, rising embers, and heat shimmer.
- **Mid Tier (Active Work Deck):** Suspended iron catwalks, narrow bridges, stamping presses, and the **Crucible Micrometer** gantry rail.
- **Upper Tier (Exhaust & Steam Hoods):** Heavy riveted ducts, chain hoists, and steam vents that periodically release vision-obscuring plumes.
- **Lighting Contrast:**
  - *Hot zones:* Warm amber/crimson glow, moving ember particles, dark soot silhouettes.
  - *Precision zones:* Cool ivory/slate-blue overhead task lamps over marble paths and calibration stations.

---

## 2. Molten-Slag Micrometer Mechanisms
The micrometer is not just a passive tool—it is anchored to the foundry's molten systems:

- **Crucible Gantry Rail:** An overhead I-beam lets the micrometer rig slide between inspection bays directly above the slag trench.
- **Anvil Heat Shield & Slag Scraper:** Built-in brass wiper blades clear molten crust (`B`) before clamping; if skipped, slag hardens on the jaws and forces a false high reading.
- **Thermal Expansion Jacket:** As radiant heat rises from the trench below, the C-frame expands slowly, introducing **Thermal Drift**. A coolant bleed or re-zero block (`R`) contracts the frame back to spec.
- **Ratchet Tension Clutch:** Turning the drum with `Shift` engages a spring-loaded slip clutch that prevents crushing soft, red-hot alloys (e.g., Copper).
- **Slag Overflow Valve:** When a part is scrapped, the jaws release it straight down the drop chute into the molten basin, triggering a slag splash and brief heat spike.

---

## 3. Narrow Bridges
Narrow riveted steel bridges span the molten trenches between the **Furnace Gate**, **Inspection Bay**, and **Calibration Shrine**:

- **Visual Profile:** Thin iron grating with low side rails, glowing gaps showing the lava beneath, and slight vertical flex when crossed.
- **Gameplay Role & Risk:**
  - **Shortcut vs. Safety:** Crossing a narrow bridge lets you move quickly to clear slag, fetch a fresh gauge block, or reach the dispatch lever—at the cost of **floor tremor sway**.
  - **Tremor Timing:** When stamping presses fire, bridges vibrate violently. Pausing on the bridge causes slight spindle/balance drift; crossing between pulses keeps stability high.
  - **Steam Hazards:** Vents positioned alongside bridge midpoints briefly mask the grating edges, requiring players to read the painted amber guide lines.
- **Bridge States:**
  - *Stable:* Dull iron gray, steady hum.
  - *Heating / Warning:* Faint orange underside glow before a heat wave.
  - *Tremor:* Visible shaking, rattling rivets, dust particles falling into the basin.

---

## 4. Marble Paths
In sharp contrast to the iron bridges and soot, **polished marble paths** run through the foundry's protected **Metrology Wing**:

- **Visual Identity:** Pale veined ivory/slate-gray flagstones framed with inlaid brass trim. Because marble has low thermal expansion, it visually signals **safe, stable, precision ground**.
- **Functional Gameplay Role:**
  - **Zero-Drift Zones:** Standing or calibrating on a marble path halts thermal drift accumulation and gives a crisp, clear sightline free of floor glare.
  - **Reference Gauge Pedestals:** Placed directly on marble landings so players can **Re-Zero** the micrometer accurately between hot batches.
  - **Cooling Benches:** Hot ingots resting briefly on marble slabs cool faster without picking up slag scale.
- **Storytelling Contrast:** The marble is chipped at the edges and lightly dusted with soot where it meets the iron bridges—showing the constant battle between delicate metrology and brutal foundry heat.

---

## 5. Spatial Flow (Single-Screen / Side-Scroll Readability)
```text
[Furnace Gate] ===(Narrow Bridge)===> [Inspection Bay: Micrometer Rig] ===(Marble Path)===> [Calibration Pedestal & Dispatch]
                             |                    |                              |
                     [Slag Trench]        [Molten Drop Chute]             [Cool Stone Wing]
```

- **Left (Red/Hot):** Raw ingots exit the furnace with maximum heat and slag.
- **Center (Amber/Risk):** Narrow bridge and active micrometer rig suspended over the molten basin.
- **Right (Ivory/Cool):** Marble metrology path for re-zeroing, cooling, and certifying final specs.
