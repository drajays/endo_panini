# Endo-Panini · Electrolyte & Renal Tubular Engine

A deterministic, "glassbox" clinical decision-support web app for electrolyte and
renal-tubulopathy evaluation. Enter the patient's labs **once**; the engine routes
them through every relevant formula, flags abnormalities across all electrolyte axes
simultaneously, and intercepts physiologically misleading values with a built-in
**Conflict Resolution Matrix**.

> Single self-contained file — no build, no dependencies. Open `index.html` in any browser.

## Phase 1 — what's implemented

### Global state
One panel collects demographics (weight, age, sex), serum/blood chemistry, urine spot
chemistry, blood gas, and clinical toggles (diuretic use, hypovolemia). Everything
recomputes live. **Each module computes independently — missing values never block
unrelated calculations.**

### Sodium & water axis
- Corrected sodium for hyperglycemia (Katz 1.6 / Hillier 2.4 above glucose 400)
- Serum osmolality + osmolar gap
- Adrogué–Madias predicted ΔNa per litre (selectable infusate; TBW-based)
- Free water deficit (hypernatremia)
- FE_Na, FE_Urea, FE_Uric Acid (SIADH vs renal salt wasting)

### Potassium & acid-base
- Transtubular potassium gradient (TTKG) with prerequisite checks
- FE_K, urine K/creatinine ratio
- Anion gap + albumin correction
- Delta ratio, Winter's formula (mixed-disorder detection)
- Urine anion gap, urine osmolar gap (ammonium surrogates)

### Calcium & bone mineral
- Corrected calcium for hypoalbuminemia
- Calcium/creatinine clearance ratio (CCCR) — FHH vs primary hyperparathyroidism
- FE_Ca, urine Ca/Cr ratio

### Magnesium & phosphate
- FE_Mg (0.7 ultrafiltrable factor)
- FE_PO4, TRP, TmP/GFR (Walton–Bijvoet)

### Tubulopathy
- FE_Cl (chloride-responsive alkalosis)
- eGFR (CKD-EPI 2021, race-free)
- Bartter vs Gitelman snapshot, nephron segment map

## Phase 2 — treatment planners, RTA classifier, export

### Treatment Planner tab
- **Hyponatremia correction** — Adrogué–Madias-driven litre/rate to hit a target rise,
  with a ≤ 8 mEq/L/24 h ODS safety check (selectable 3% / NS / LR).
- **Hypernatremia correction** — free-water deficit + ongoing losses → D5W rate, with a
  ≤ 10–12 mEq/L/24 h fall check.
- **Potassium deficit estimate** — whole-body deficit range with Mg/shift caveats.
- **Sodium deficit to target** — total mEq to a chosen target Na.

### RTA Type Classifier
Combines serum K, HCO₃, anion gap, urine anion gap, and urine pH to call
Type 1 (distal) / Type 2 (proximal) / Type 4 (hyperkalemic) RTA, or prompt for the
missing discriminator. Requires a normal-anion-gap acidosis to engage.

### Printable case summary
**Export / print** opens a clean, PDF-ready report of demographics, every computed
index with its interpretation, and all triggered conflict-matrix overrides.

## Phase 3 — units, toxic alcohols, FE_HCO₃, saved cases

### SI ↔ Conventional unit toggle
A global **Unit system** selector switches every analyte between conventional
(mg/dL) and SI (mmol/L, µmol/L). Conversion happens at the input layer — all formulas
run in conventional units internally, so fractional excretions stay unit-independent
and nothing else changes. Labels and placeholders update automatically.

### Toxic-alcohol osmolar-gap estimator
Ethanol-corrected serum osmolar gap with upper-bound methanol / ethylene-glycol level
estimates, flagged against a high-anion-gap acidosis. New serum **ethanol** input.

### FE_HCO₃ (proximal RTA)
Fractional excretion of bicarbonate (>15% → Type 2/proximal, <5% → distal pattern),
complementing the RTA classifier. New urine **bicarbonate** input.

### Saved cases (localStorage)
Save the full input state under a name/MRN, reload or delete it later — persisted in
the browser. Snapshots capture units, toggles, and planner settings too.

### Conflict Resolution Matrix (automated overrides)
Background logic that flags physiological paradoxes and elevates the correct derived
parameter to the top of the dashboard:

1. **Translocational hyponatremia** — glucose-driven dilution → show corrected Na.
2. **Bicarbonaturia override** — metabolic alkalosis inflates FE_Na → rely on FE_Cl.
3. **Diuretic bypass** — FE_Na/FE_Cl uninterpretable → route to FE_Urea.
4. **CKD baseline shift** — advanced CKD invalidates the <1% FE_Na threshold.
5. **Hypokalemic NAGMA** — triggers RTA workup via urine anion gap.

## Usage

```
open index.html        # macOS
# or just double-click the file
```

Click **Load example** to populate a worked hyponatremia/alkalosis case.

## Disclaimer

For educational and clinical decision-support purposes only. Not a substitute for
professional medical judgment. Always confirm against the full clinical picture.
