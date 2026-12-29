# Crucible Micrometer — Game Design Document

## 1. Concept
**Crucible Micrometer** is a precision 2D timing-and-calibration game set inside an active industrial foundry. You operate a heavy mechanical micrometer rig suspended over molten metal channels to measure, compensate for heat, and lock in forged parts within razor-thin tolerance windows before heat, vibration, or slag ruin the batch.

## 2. Gameplay Objectives
- **Primary Objective:** Clamp and lock each incoming forged part so its **heat-compensated reading** falls within the target tolerance band before the cooling/dispatch timer runs out.
- **Batch Quota:** Certify **10 parts** per shift without hitting **3 Scrap** strikes.
- **High-Score Objectives:**
  - **Perfect (Golden Tolerance):** Hit the dead-center target for a streak multiplier and slight rig cooling.
  - **Low Thermal Drift:** Re-zero the micrometer on the reference gauge block (`R`) to prevent offset errors.

## 3. Controls
- **Coarse Move:** `A` / `D` or `Left` / `Right` arrows (or drag mouse) to move the micrometer spindle.
- **Fine Ratchet:** Hold `Shift` while moving for micro-increments (`0.005 mm`).
- **Clear Slag:** Press `B` or click **Brush Slag** when crust is present on the part.
- **Re-Zero Rig:** Press `R` or click **Re-Zero** to reset accumulated thermal drift.
- **Lock Reading:** Press `Space` / `Enter` or click **Lock Measurement**.

## 4. Core Rules
1. **Thermal Expansion:** Hot parts expand above their true cold dimension. You must compensate using the current heat offset shown on the temperature gauge.
2. **Slag Residue:** Some parts arrive with slag crust that adds a false positive thickness offset. Brush it off before locking.
3. **Thermal Drift:** Every measurement adds slight drift to the micrometer frame. Re-zero between parts to stay accurate.
4. **Over-Clamp Risk:** Closing the spindle too far past the part's surface risks crushing soft hot metal (Scrap).
5. **Quota vs. Scrap:**
   - **Pass:** Within tolerance band → advances quota.
   - **Perfect:** Within inner golden band → builds combo & cools rig.
   - **Scrap:** Out of tolerance, crushed, or timer expired → +1 Scrap (3 Scrap = Shift Failed).

## 5. Challenges & Alloys
- **Floor Tremors:** Periodic stamping presses shake the dial and reading needle.
- **Alloys:**
  - **Cast Iron:** Forgiving tolerance, heavy slag chance.
  - **Copper:** Fast thermal expansion, soft (tighter over-clamp margin).
  - **Tool Steel:** Narrow tolerance band, faster rig drift.
- **Steam Vents:** Brief visual haze across the crucible bay in later parts of a shift.

## 6. Core Loop
`Part Arrives` → `Brush Slag (if needed)` → `Check Temp & Drift` → `Coarse Clamp → Fine Ratchet` → `Time Lock Between Tremors` → `Pass / Perfect / Scrap` → `Re-Zero` → `Next Part`
