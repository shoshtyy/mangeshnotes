---
title: "PED-54 - Shock"
chapter: PED-54
volume: Vol 1 (Miscellaneous)
section: Miscellaneous
source: "Marrow Pediatrics Ed8 (v1.0, 2024), printed pp. 255-258"
tags: [pediatrics, shock, compensated-shock, septic-shock, cold-shock, warm-shock, rules-of-60, vasoactive-drugs, milrinone, ecmo, neet-pg, inicet]
---

# PED-54 - Shock

> [!info] How to read this note
> - **Unmarked text** = what the book prints (pp. 255–258 — **all 4/4 pages complete**).
> - **➕ Beyond the book** = brief clarifications added from standard textbooks (*Surviving Sepsis Pediatric* / *PALS* / *Nelson*) only where needed to make a mechanism crystal clear.
> - **⚖️** = book vs. standard guideline/textbook difference (always state both and note what the exam expects).
> - **⚠️** = handwriting/scan quirk, OCR misprint, or cut-off/swapped text resolved in context.
> - **🩺** = practical bedside / PICU & ER tip.

## Why This Chapter Matters
- **#1 Paediatric Shock Trap:** **Hypotension is a *LATE* sign!** In **Compensated shock**, **BP is NORMAL** (maintained by sympathetic ↑ SVR & ↑ HR!) — **look at CRT (`> 3 s`), tachycardia, & agitation/confusion!**
- **Rules of 60 (Guaranteed Exam One-Liner!):**
  1. **IO access** if IV unavailable in **60 sec** (*proximal tibia > distal femur*).
  2. Fluid boluses up to **`60 mL/kg`** in the **first 60 min** (*crystalloids `0.9% NS` / `RL` >> colloids*).
  3. Start **vasoactive drugs 60 min** after starting fluid therapy (*fluid-refractory shock!*).
- **Cold Shock vs. Warm Shock (Drug Choice!):**
  - **Cold shock** (`CRT > 3 s`, feeble pulses, cold extremities) → **Epinephrine** (preferred!) or Dopamine `5–9 µg/kg/min`.
  - **Warm shock** (`CRT flash < 1 s`, bounding pulses, warm extremities) → **Norepinephrine** (preferred!) or Dopamine `≥ 10 µg/kg/min`.
- **4 Therapeutic End-Points:** **(1) Normal HR/BP**, **(2) Urine output `> 1 mL/kg/hr`**, **(3) CRT `< 2 sec`**, **(4) Normal mentation**.
- **Related Chapters:** [[PED-46 - Diabetic Ketoacidosis]], [[PED-53 - Paediatric Resuscitation]], [[SURG-07 - Shock Part 1]], [[SURG-08 - Shock Part 2]].

---

## Starting From Zero (terms you need first)

| Term | Plain-language meaning |
|---|---|
| **Shock** | Circulatory dysfunction → **↓ O₂ delivery & ↓ cellular perfusion** insufficient for metabolic demands (*NOT just "low blood pressure"!*). |
| **Capillary Refill Time (CRT)** | Press/blanch skin of **thumb (or sternum)** → time to turn pink again: **Normal `≤ 2 sec`**; **Shock `> 3 sec`**; **Flash (`< 1 sec`)** = warm distributive shock! |
| **Milrinone / Levosimendan** | **Inodilators** used in **catecholamine-resistant shock**: **Milrinone** = PDE-III inhibitor; **Levosimendan** = myocardial Ca²⁺ sensitizer. |
| **ECMO** | **Extracorporeal Membrane Oxygenation** — heart-lung bypass machine outside the body for refractory shock. |

---

## 1. Types & Stages of Shock (pp. 255–256)
- **4 Types of Shock:**
  - **Hypovolemic (m/c!):** ↓ volume (hemorrhage, dehydration).
  - **Cardiogenic:** Congenital heart disease, myocarditis, cardiomyopathy.
  - **Distributive ("Warm shock"):** Anaphylactic shock, neurogenic shock.
  - **Septic:** **Features of all 3 other types!**

### 1.1 Compensated vs. Decompensated Shock (p. 255)
- **Compensated:** Vital organs (**brain, heart, kidney**) still perfused via sympathetic activation → **↑ SVR + ↑ contractility** → diverts blood away from skin. *(If prolonged → **decompensated** → multiorgan dysfunction!)*

| Feature | Compensated Shock | Decompensated Shock |
|---|---|---|
| **Mental status** | **Agitation or confusion** | **Drowsiness** |
| **Heart rate** | **Increased** | **Markedly increased** |
| **CRT** | **Increased (`> 3 sec`)** | **Increased (`> 5 sec`)** |
| **Urinary output** | **Normal** | **Oliguria / anuria** |
| **Blood pressure (BP)** | **NORMAL** *(trap!)* | **DECREASED (Hypotension)** |
| **Respiratory rate** | **Increased** | **Increased** |

### 1.2 Bedside Hallmarks by Shock Type (p. 256)

![[PED-54-shock-hemodynamics.svg]]
*Hemodynamic arrow grid (`PCWP · CO · SVR · Skin/CRT · 1st-line Rx`) across all 4 shock types + Warm vs. Cold septic shock & Surviving Sepsis 2020 updates. Verified vector diagram.*
| Type | Pathophysiology | Classic Bedside Findings |
|---|---|---|
| **Hypovolemic** | ↓ venous return → ↓ preload → **↓ CVP** | Dry mouth, ↓/absent tears, sunken eyes, oliguria, **↑ Cr, ↑ urea** |
| **Cardiogenic** | Impaired contractility → venous pooling → **↑ CVP** | **↑ JVP, S₃ gallop, congestive hepatomegaly**, murmurs / friction rub (pericarditis) |
| **Distributive** *(Warm shock)* | Vasodilation (**↓ SVR → ↓ afterload**) | **Warm extremities, bounding pulses, flash CRT (`< 1 sec`)** |

#### Septic Shock: Cold vs. Warm Type (p. 256)
| Feature | Cold Type | Warm Type |
|---|---|---|
| **Extremities** | **Cold** | **Warm** |
| **CRT** | **`> 3 sec`** | **Flash (`< 1 sec`)** |
| **Pulses** | **Feeble / decreased** | **Bounding pulses** |

---

## 2. Management Algorithm & Vasoactive Drugs (pp. 257–258)

```mermaid
flowchart TD
    A["Quick Recognition of Shock\nStabilize ABC · High-flow O₂\nIV Access (fails 60 s → IO!)"] --> B["Check & Treat:\n1. Hypoglycemia · 2. Sepsis (3rd-gen Ceph + Vanc!)"]
    B --> C["FLUID THERAPY (Isotonic 0.9% NS / RL)\n10–20 mL/kg over 15–20 min\n(Repeat up to 60 mL/kg in 1st hr!)"]
    C -- "No response × 60 min\n(FLUID-REFRACTORY)" --> D{"Cold vs. Warm Shock?"}
    D -- "COLD Shock" --> E["Epinephrine (0.05→3 µg/kg/min)\nor Dopamine (5–9 µg/kg/min)"]
    D -- "WARM Shock" --> F["Norepinephrine (0.05→3 µg/kg/min)\nor Dopamine (≥ 10 µg/kg/min)"]
    E --> G{"No response?\n(CATECHOLAMINE-RESISTANT)"}
    F --> G
    G --> H["• Hydrocortisone (suspected adrenal insuff.)\n• Cardiac monitor · Transfuse if Hb < 10 g/dL\n• Cold+Nl BP: Nitroprusside/Milrinone/NTG/Levosimendan\n• Cold+↓BP: Max Epi + Norepi (± Milrinone/Levo)\n• Warm+↓BP: Fluids + Vasopressin (± Milrinone/Levo)"]
    H -- "Still refractory" --> I["Rule out Tamponade / Pneumothorax\n→ ECMO"]
```

- **Rules of 60 (p. 258):**
  1. **IO access** if IV unavailable in **60 sec** (*sites: **1. Proximal tibia**, **2. Distal femur***).
  2. Fluid boluses up to **`60 mL/kg`** in the **first 60 min**.
  3. Start **vasoactive drugs 60 min** after starting fluid therapy.
- **Fluid Therapy:** **Crystalloids** (*↓ price, easy availability*) **>> Colloids** (*long-term risk in kids unknown*) — **isotonic solutions ONLY: `0.9% NS` or `Ringer Lactate`**. *(⚖️ **Pediatric Surviving Sepsis 2020:** **balanced crystalloids like RL/Plasma-Lyte** slightly preferred over 0.9% NS; and in resource-limited settings **without ICU/ventilation**, avoid aggressive boluses if **no hypotension** — *FEAST trial*!)*
- **Sepsis Antibiotic Coverage:** **3rd-gen Cephalosporin + Vancomycin**.
- **Vasoactive Drugs Summary (p. 258):**
  - **Vasopressors** (*alter vascular resistance*): **Epinephrine · Norepinephrine · Vasopressin**.
  - **Inotropes** (*↑ cardiac contractility*): **Epinephrine · Dobutamine · Milrinone (PDE-III inhibitor) · Levosimendan (myocardial Ca²⁺ sensitizer)**.
  - **Vasodilators** (*dilate blood vessels*): **Nitroglycerine · Nitroprusside**.
- **4 Therapeutic End-Points (p. 258):**
  1. **Normalization of vitals** (normal HR / BP)
  2. **Urine output `> 1 mL/kg/hr`**
  3. **CRT `< 2 sec`**
  4. **Normal mentation**

---

## 🩺 Bedside Notes & Clinical Tips
- **What you actually see / ask on rounds:**
  - **Don't wait for low BP to call shock!** By the time a child's BP drops below **`70 + (2 × age in yrs)`** (5th percentile systolic!), they are **about to arrest!** Catch shock early at **tachycardia + cold feet + CRT > 3 s + irritability**!
  - **Always palpate the *LIVER edge* after every single fluid bolus!**
- **First-step ER / PICU action:**
  - **In *cardiogenic* shock (S₃ gallop, big liver, murmur):** **DO NOT slam 60 mL/kg fluids!** Give tiny cautious aliquots (`5–10 mL/kg` over 20–30 min) and start **inotropes early**!
  - **Push 1st dose of broad-spectrum antibiotics within 1 hour** of recognizing **septic shock** (*each hour of delay spikes mortality!*).
- **Red flags & escalation:**
  - **After a fluid bolus, crackles appear OR liver drops > 2 cm OR HR/RR *worsens*** → **STOP fluid boluses immediately!** (Fluid overload / hidden myocarditis / cardiogenic shock!)
  - **Refractory warm shock despite fluids + Norepi** → add **Vasopressin** + consider **Hydrocortisone** (especially prior steroid use, purpura fulminans, meningococcemia!).
- **Common bedside mistakes:**
  - **Using *hypotonic* dextrose fluids (`D5W`, `0.18% NS`) for shock boluses** → **NEVER!** Causes acute cerebral edema / hyponatremia! Use **isotonic `RL` / `0.9% NS` ONLY**.
  - **Relying on old-school *Dopamine* over *Epinephrine/Norepinephrine*** — modern **Pediatric Surviving Sepsis 2020** strongly favors **Epinephrine** (cold) and **Norepinephrine** (warm) over Dopamine!
  - **Forgetting to check blood glucose** — sick shocked kids silently crash into hypoglycemia!
- **Differential pearls:**
  - **Cold shock** (low CO, high SVR, `CRT > 3 s`, feeble pulse → **Epi**) **vs. Warm shock** (high/normal CO, low SVR, `flash CRT < 1 s`, bounding pulse → **Norepi**).

---

## High-Yield Summary Box
- **m/c pediatric shock:** **Hypovolemic**; **Compensated shock** = **NORMAL BP**, **↑ HR, CRT > 3 s, agitation**.
- **Rules of 60:** **IO at 60 s** · **`60 mL/kg` in 60 min** · **Vasoactives at 60 min**.
- **Fluids:** Isotonic **`0.9% NS` / `RL`** only (caution in cardiogenic shock!). **Sepsis Abx:** **3rd-gen Ceph + Vancomycin**.
- **Drugs:** **Cold** = **Epinephrine** (or Dopamine 5–9); **Warm** = **Norepinephrine** (or Dopamine ≥ 10); **Milrinone** (PDE-III), **Levosimendan** (Ca²⁺ sensitizer).
- **4 End-points:** Normal HR/BP, **UOP `> 1 mL/kg/hr`**, **CRT `< 2 s`**, normal mentation.

---

## Quick Recall Mnemonic Set
1. **Rules of 60:** **"60 s IO · 60 mL/kg Fluid · 60 min Pressor!"**
2. **Shock Endpoints — "V-U-C-M":** **V**itals normal, **U**OP `> 1`, **C**RT `< 2 s`, **M**entation normal.
3. **5th-Percentile Min Systolic BP (1–10 yrs):** **`70 + (2 × age in years)`** *(below this = DECOMPENSATED!)*.

---

## Links & Source Footer
- **Previous:** [[PED-53 - Paediatric Resuscitation]]
- **Next:** *(Final chapter of Pediatrics — Marrow Ed8 complete!)*
- **Related:** [[PED-46 - Diabetic Ketoacidosis]], [[SURG-07 - Shock Part 1]], [[SURG-08 - Shock Part 2]]
- **Cross-Vault MOCs:** [[Medicine MOC]], [[Surgery MOC]]
- **Parent MOC:** [[Pediatrics MOC]]

📖 Source: Marrow Pediatrics Ed8 (v1.0, 2024), Unit: Miscellaneous, pp. 255–258 (Shock). Cross-verified against *Pediatric Surviving Sepsis 2020*, *AHA PALS*, & *Nelson Textbook of Pediatrics*.
