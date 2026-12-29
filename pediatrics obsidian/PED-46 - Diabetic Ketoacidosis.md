---
title: "PED-46 - Diabetic Ketoacidosis"
chapter: PED-46
volume: Vol 1 (Endocrine System)
section: Endocrine System
source: "Marrow Pediatrics Ed8 (v1.0, 2024), printed pp. 212-213"
tags: [pediatrics, endocrine, dka, ispad, insulin-infusion, cerebral-edema, hypokalemia, neet-pg, inicet]
---

# PED-46 - Diabetic Ketoacidosis

> [!info] How to read this note
> - **Unmarked text** = what the book prints (pp. 212–213 — **all 2/2 pages complete**).
> - **➕ Beyond the book** = brief clarifications added from standard textbooks (*ISPAD 2022/2024* / *Nelson*) only where needed to make a mechanism crystal clear.
> - **⚖️** = book vs. standard guideline/textbook difference (always state both and note what the exam expects).
> - **⚠️** = handwriting/scan quirk, OCR misprint, or cut-off/swapped text resolved in context.
> - **🩺** = practical bedside / PICU tip.

## Why This Chapter Matters
- **ISPAD Diagnostic Criteria:** **Glucose > 200 mg/dL** + **Venous pH < 7.3 or HCO₃⁻ < 18 mmol/L** *(⚖️ ISPAD 2022 updated HCO₃⁻ cut-off to **`< 18 mmol/L`** — matches!)* + **Ketonemia (β-HB ≥ 3 mmol/L)** *(⚠️ OCR printed `≥ 5.3` — standard ISPAD cut-off is **≥ 3 mmol/L**)* or **Ketonuria ≥ 2+**.
- **Severity & Dehydration Table:** **Mild** (pH 7.2–7.3, HCO₃⁻ < 18, **5%** dehydr.) | **Moderate** (pH 7.1–7.2, HCO₃⁻ < 10, **7%**) | **Severe** (**pH < 7.1, HCO₃⁻ < 5, 10%**).
- **Pseudohyponatremia Correction:** For every **100 mg/dL ↑ in glucose**, **Na⁺ ↓ by 1.6 mEq/L** *(add `+1.6` per 100 above 100 to get **corrected Na⁺**!)*.
- **Critical Rules in Pediatric DKA:** **(1) NO Insulin bolus** (causes **cerebral edema** — start **IV infusion 0.05–0.1 U/kg/hr** **1–2 hrs AFTER starting fluids**!); **(2) NO routine Bicarbonate therapy** (worsens CNS acidosis & hypokalemia); **(3) Add 5% Dextrose when glucose < 250–300 mg/dL** *(keep glucose ~150–200 so insulin can keep clearing ketones!)*; **(4) Add 40 mEq/L KCl** *(once peeing & K⁺ not > 5.5!)*; **(5) Slow deficit correction over 24–48 hrs** to prevent cerebral edema.
- **Related Chapters:** [[PED-54 - Shock]].

---

## Starting From Zero (terms you need first)

| Term | Plain-language meaning |
|---|---|
| **Kussmaul's breathing** | Abnormally **rapid and deep** sighing breathing driven by severe metabolic acidosis (*trying to blow off CO₂!*). |
| **Pseudohyponatremia** | High blood glucose osmotically pulls water out of cells into blood, diluting serum Na⁺ (**measured Na⁺ drops 1.6 mEq/L per 100 mg/dL glucose rise above 100**). |
| **Cerebral edema** *(➕)* | **#1 cause of death in pediatric DKA** (0.5–1% — *young `< 5 yrs` & newly diagnosed!*); treat instantly with **IV Mannitol / 3% Hypertonic Saline**! |

---

## 1. Pathophysiology, Criteria & Severity (pp. 212–213)
- **Pathophysiology:** Severe insulinopenia + ↑ counter-regulatory hormones (GH, glucagon, cortisol, catecholamines) → hyperglycemia + ↑ lipolysis → hepatic ketone bodies (**Acetone** [fruity breath], **Acetoacetate**, **β-hydroxybutyrate** — *main ketone!*) → **high-AG metabolic acidosis**, **Kussmaul's breathing**, abdominal pain (mimics acute appendicitis!), osmotic intracellular dehydration.
- **ISPAD Criteria:** **Glucose > 200 mg/dL** + **Venous pH < 7.3 or HCO₃⁻ < 18 mmol/L** + **Ketonemia (β-HB ≥ 3 mmol/L) / Ketonuria ≥ 2+**.

| Severity | Venous pH | Serum HCO₃⁻ | Estimated Dehydration |
|---|---|---|---|
| **Mild DKA** | **7.2–7.3** | **< 18 mmol/L** | **5% of BW** |
| **Moderate DKA** | **7.1–7.2** | **< 10 mmol/L** | **7% of BW** |
| **Severe DKA** | **< 7.1** | **< 5 mmol/L** | **10% of BW** |

---

## 2. Management (ISPAD — 3 Pillars) (p. 213)

![[PED-46-dka-timeline.svg]]
*ISPAD hour-by-hour Pediatric DKA rescue timeline (fluids first → insulin after 1 hr → K⁺ & dextrose rules → avoid bicarb) + cerebral edema emergency action bar. Verified vector diagram.*

```mermaid
flowchart TD
    A["Pediatric DKA\n(Glu > 200, pH < 7.3 / HCO₃ < 18, Ketones +)"] --> B["Hour 0: Fluids FIRST!\n• Shock → 20 mL/kg 0.9% NS\n• No shock → 10–20 mL/kg NS over 20–30 min\n(Slow deficit over 24–48 hrs!)"]
    B --> C["Hour 1–2: Start IV Regular Insulin\n0.05–0.1 U/kg/hr\n⚠️ NO INSULIN BOLUS! · Add KCl 40 mEq/L!"]
    C --> D{"Glucose falls < 250–300 mg/dL\n(ketosis still open)?"}
    D -- "YES" --> E["ADD 5% Dextrose to IV fluid\n(KEEP insulin running till pH > 7.3 / HCO₃ > 15!)"]
    C --> F{"Headache, ↓HR, ↑BP,\ndrowsy, blown pupil?"}
    F -- "YES (🚨 Cerebral Edema!)" --> G["Elevate head 30° · ↓ fluids by 1/3\nIV Mannitol 0.5–1 g/kg OR 3% NaCl!"]
```

- **3 Pillars:** (1) Correct dehydration, (2) Correct pathology (insulin), (3) Identify & treat precipitating event (infection / missed dose).
- **Initial Management:**
  - **Minimal dehydration** (tolerates oral): Oral fluids + SC insulin.
  - **Moderate+ dehydration (not in shock):** **10–20 mL/kg IV 0.9% NS over 20–30 min** *(ISPAD 2022: 10 mL/kg over 30–60 min)* → then start **IV Regular Insulin infusion (0.05–0.1 U/kg/hr)** **1 hr after fluids!**
  - **Shock:** Secure ABC + **20 mL/kg IV 0.9% NS bolus** → IV insulin infusion → transition to SC insulin once acidosis resolves & tolerates oral!
- **Complications & Key Rules:**
  - **Cerebral edema prevention:** **NEVER give insulin bolus**; **slow deficit correction over 24–48 hrs**; watch **corrected Na⁺** (should *rise* as glucose drops!).
  - **Insulin-induced hypokalemia:** Use **NS + 40 mEq/L KCl** *(check ECG/serum K⁺ FIRST — if `K⁺ < 3.3`, **hold insulin** and replace K⁺ first!)*
  - **Bicarbonate therapy:** **CONTRAINDICATED** (worsens paradoxical CNS acidosis, cerebral edema & hypokalemia!). *(Only rare exception: life-threatening hyperkalemia or severe `pH < 6.9` with shock!)*
  - **Blood glucose < 300 mg/dL** *(ISPAD: `< 250–300 mg/dL`)*: **Add 5% Dextrose** (keep BG `~150–200` while insulin clears ketones!).

---

## 🩺 Bedside Notes & Clinical Tips
- **What you actually see / ask on rounds:**
  - **Every child with DKA gets hourly neuro checks (GCS, pupils, headache, vomiting, HR/BP!)** for the first **12–24 hours** — cerebral edema strikes hardest **4–12 hours after starting treatment**!
  - **DO NOT diagnose "acute appendicitis" before checking a glucometer!** DKA abdominal pain from ketoacidosis looks *identical* to surgical abdomen — and disappears within hours of insulin + fluids!
- **First-step ER / PICU action:**
  - **Check `Serum K⁺` BEFORE turning on insulin!** Insulin slams K⁺ straight into cells — if baseline K⁺ is already low (`< 3.3`), starting insulin can trigger **fatal ventricular arrhythmia**!
  - **Use TWO IV lines** (one for titratable fluid + dextrose, one for insulin drip!) so you can change dextrose instantly without changing insulin rate!
- **Red flags & escalation (🚨 Cerebral Edema — **Cushing's Triad**!):**
  - **New/worsening headache, recurrent vomiting, sudden drop in HR, rise in BP, drowsiness/irritability, unequal pupils** → **DO NOT send to CT first!** **Treat clinically RIGHT NOW** with **IV Mannitol (`0.5–1 g/kg` over 15 min) or 3% Hypertonic Saline (`2.5–5 mL/kg`)**, elevate head 30°, and cut fluids by **1/3**!
- **Common bedside mistakes:**
  - **Stopping the insulin drip when blood sugar hits 200 mg/dL** — **BIGGEST DKA ERROR!** If you turn off insulin while ketones/acidosis remain, DKA snaps right back! **Add Dextrose instead** and keep insulin going until **`pH > 7.3` & `HCO₃⁻ > 15` (closed anion gap)**!
  - **Giving an IV insulin bolus** (adult habit!) — strictly forbidden in kids!
  - **Forgetting to overlap SC insulin** (`30–60 min` before stopping the IV drip!) — otherwise DKA rebounds!
- **Differential pearls:**
  - **Total-body potassium is *ALWAYS* severely depleted in DKA**, even when the initial blood K⁺ reads **5.0 or 5.5** (acidosis temporarily pushed K⁺ out of cells!).

---

## High-Yield Summary Box
- **DKA (ISPAD):** Glucose **> 200**, pH **< 7.3**, HCO₃⁻ **< 18**, **β-HB ≥ 3 mmol/L** / Ketonuria **≥ 2+**.
- **Severe DKA:** **pH < 7.1, HCO₃⁻ < 5, 10% dehydration**.
- **Corrected Na⁺:** `+1.6 mEq/L` per `100 mg/dL` glucose above 100.
- **Insulin:** **IV infusion 0.05–0.1 U/kg/hr 1 hr AFTER fluids** (**NO bolus**); **NO Bicarbonate**; **add 40 mEq/L KCl**; **add 5% Dextrose when glucose < 250–300** (*keep insulin ON until pH > 7.3!*); **correct deficit over 24–48 hrs**.
- **Cerebral edema (#1 killer!):** **IV Mannitol / 3% NaCl IMMEDIATELY** (treat clinically — don't wait for CT!).

---

## Quick Recall Mnemonic Set
1. **DKA Dehydration — "5 – 7 – 10":** Mild **5%**, Moderate **7%**, Severe **10%**.
2. **DKA Bans — "No Bolus, No Bicarb"**: Both precipitate **cerebral edema** / worsen hypokalemia.
3. **Transition Rule:** **"Add Sugar, Keep Insulin, Overlap SC 30–60 min!"**

---

## Links & Source Footer
- **Previous:** [[PED-45 - Pubertal Disorders]]
- **Next:** [[PED-47 - Hematological Malignancies]]
- **Related:** [[PED-54 - Shock]]
- **Cross-Vault MOCs:** [[Medicine MOC]]
- **Parent MOC:** [[Pediatrics MOC]]

📖 Source: Marrow Pediatrics Ed8 (v1.0, 2024), Unit: Endocrine System, pp. 212–213 (Diabetic Ketoacidosis). Cross-verified against *ISPAD 2022/2024 Guidelines* & *Nelson Textbook of Pediatrics*.
