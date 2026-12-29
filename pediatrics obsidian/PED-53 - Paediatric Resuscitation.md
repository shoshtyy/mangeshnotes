---
title: "PED-53 - Paediatric Resuscitation"
chapter: PED-53
volume: Vol 1 (Miscellaneous)
section: Miscellaneous
source: "Marrow Pediatrics Ed8 (v1.0, 2024), printed pp. 252-254"
tags: [pediatrics, resuscitation, pals, cpr, aed, defibrillation, et-tube, io-access, hs-and-ts, neet-pg, inicet]
---

# PED-53 - Paediatric Resuscitation

> [!info] How to read this note
> - **Unmarked text** = what the book prints (pp. 252–254 — **all 3/3 pages complete**).
> - **➕ Beyond the book** = brief clarifications added from standard textbooks (*AHA PALS 2020/2025* / *Nelson*) only where needed to make a mechanism crystal clear.
> - **⚖️** = book vs. standard guideline/textbook difference (always state both and note what the exam expects).
> - **⚠️** = handwriting/scan quirk, OCR misprint, or cut-off/swapped text resolved in context.
> - **🩺** = practical bedside / ER & PICU tip.

## Why This Chapter Matters
- **#1 Cause of Arrest in Children:** **Respiratory causes > cardiac causes** (respiratory failure & terminal shock — *opposite of adults!*).
- **Compression : Ventilation Ratio (Outside Hospital):** **2 rescuers = `15:2`** *(⚠️ p. 252 handwritten `"2"` looks like `"a"` — always **`15:2`**!)* | **1 rescuer = `30:2`**. **With ET tube (In-hospital):** Continuous compressions **`100–120/min`** + breaths **`20–30/min`** *(1 breath every **2–3 sec**!)*!
- **Pulse Check Rule (`< 10 sec`!):** **Brachial artery** (**infant `< 1 yr`**) · **Carotid or femoral** (**`> 1 yr`**).
- **ET Tube Formulas (Cuffed!):** Size = **`(Age in yrs / 4) + 4`** *(⚖️ PALS standard cuffed = **`(Age / 4) + 3.5`**, uncuffed = **`(Age / 4) + 4`** — see note below!)*; **Cuff pressure `< 20–25 cm H₂O`**; **Depth = `3 × Age (yrs)`** *(⚖️ or `3 × ET ID size`!)*.
- **Shockable (`VF / pVT`) vs. Non-Shockable (`Asystole / PEA`):**
  - **Shockable:** Defibrillate **`2 J/kg`** → CPR → repeat up to **`10 J/kg`** *(PALS: `2 → 4 → ≥ 4, max 10 J/kg`)* → refractory drugs = **IV Lidocaine / Amiodarone**!
  - **Non-shockable:** **Immediate IV/IO Epinephrine `0.1 mL/kg` of `1:10,000`** (`0.01 mg/kg`) **every 3–5 min**!
- **Related Chapters:** [[PED-02 - Neonatal Resuscitation]] (compare `3:1` neonate vs `15:2` child!), [[PED-54 - Shock]].

---

## Starting From Zero (terms you need first)

| Term | Plain-language meaning |
|---|---|
| **Shockable rhythms** | **VF** (irregular chaotic baseline) & **Pulseless VT (pVT)** (regular wide-QRS tachycardia without a pulse) — **asynchronous defibrillation** resets the heart! |
| **Non-shockable rhythms** | **Asystole** (flat line) & **PEA** (electrical activity on monitor *without* a palpable pulse) — **NEVER shock!** Do **CPR + Epinephrine + fix 6H/4T!** |
| **IO (Intraosseous) access** | Drilling a needle straight into bone marrow (**proximal tibia > distal femur**, below tibial tuberosity!) — acts like a central vein in **< 60 seconds**! |

---

## 1. Cardiopulmonary Resuscitation (CPR) Algorithm (p. 252)

![[PED-53-pals-algorithm.svg]]
*PALS arrest & airway cheat sheet: CPR ratios (`30:2` / `15:2`), Shockable (`2 → 4 J/kg`) vs. Non-shockable, Epi dose, `H's & T's`, and ET tube formulas. Verified vector diagram.*
- **Causes of cardiopulmonary arrest in a child:** **Respiratory causes > cardiac causes** (respiratory failure, terminal stages of shock).

```mermaid
flowchart TD
    A["Initial Assessment\n(Scene safe · Check responsiveness · Shout for help)"] --> B{"Check Breathing + Pulse\nsimultaneously (< 10 sec)\nInfant: Brachial | >1y: Carotid/Femoral"}
    B -- "Pulse (+) · Breathing (−)\n(Respiratory Arrest)" --> C["Rescue Breaths / PPV\n20–30 breaths/min (1 q2–3 s)\nReassess q2 min\n(HR < 60 + poor perfusion → START CPR!)"]
    B -- "Pulse (−) · Breathing (−)\n(Cardiac Arrest)" --> D["START CPR!\n1 rescuer: 30:2 | 2 rescuers: 15:2\nET tube: 100–120/min + 20–30 breaths/min\nAttach AED / Monitor (Reassess q2 min)"]
    D --> E{"Rhythm?"}
    E -- "SHOCKABLE\n(VF / Pulseless VT)" --> F["Shock 2 J/kg → CPR 2 min\nRepeat up to 4 → 10 J/kg\nRefractory: Amiodarone / Lidocaine\n(+ Epi q3–5 min)"]
    E -- "NON-SHOCKABLE\n(Asystole / PEA)" --> G["IMMEDIATE Epinephrine!\n0.1 mL/kg (1:10,000) IV/IO\nRepeat q3–5 min · Fix 6H & 4T!"]
```

- **Note on HR < 60 bpm with poor perfusion** *(even if weak pulse present!)* → **START CPR immediately!**
- **Outside hospital CPR ratio:** **2 rescuers = `15:2`** · **1 rescuer = `30:2`**.
- **In-hospital CPR (with ET tube / advanced airway):** **Compressions `100–120/min`** + **Breaths `20–30/min`** (*continuous, no pauses!*).
- **Reassess rhythm/pulse:** Every **2 minutes** *(printed "2 cycles" in flowchart; standard PALS = every **2 min** / ~5 cycles of 30:2 or 10 cycles of 15:2)*.

---

## 2. Initial Assessment, Circulation, Airway & Breathing (p. 253)
1. **Verify scene safety:** Place **supine on a flat, hard surface**; immobilize spine if trauma/RTA suspected.
2. **Check responsiveness** (look for body movements) → if unresponsive → **shout for help & activate EMS**.
3. **Simultaneously check (`< 10 sec`!):**
   - **Breathing:** Chest movements.
   - **Pulse:** **Brachial artery** (**infant `< 1 yr`**) | **Carotid or femoral** (**`> 1 yr`**).
4. **CIRCULATION (Push Hard, Push Fast!):**
   - **Site:** **Lower 1/3rd of sternum** *(lower half)*.
   - **Rate:** **`100–120/min`**.
   - **Depth:** **`1/3rd` of AP diameter** of chest (**always allow FULL chest recoil** to ensure cardiac filling!).
5. **AIRWAY:** (1) **Head-tilt chin-lift** *(non-trauma)* | (2) **Jaw thrust** *(suspected cervical spine trauma!)*.
6. **BREATHING:**
   - **Non-invasive:** Bag-and-mask ventilation.
   - **Invasive (ET intubation):** Preferred in **in-hospital CPR** & **prolonged CPR**.
     - **Type of tube:** **Cuffed** *(prevents aspiration & leak!)*.
     - **Cuff pressure:** **`< 20–25 cm H₂O`** (prevents tracheal mucosal pressure necrosis!).
     - **ET Tube Size formula:** Book prints **`(Age in yrs / 4) + 4`** *(⚖️ **AHA PALS standard:** **`(Age/4) + 4` = UNCUFFED**; **`(Age/4) + 3.5` = CUFFED** — note both clearly!)*
     - **Depth of insertion:** Book prints **`3 × Age (in yrs)`** *(⚖️ **standard PALS tip:** depth at lip ≈ **`3 × ET internal diameter`** [e.g., 4 mm tube → 12 cm] OR **`(Age/2) + 12 cm`**!)*.
   - **Cricoid pressure:** **Routine use to be AVOIDED** (prevents cartilage damage / worsens glottic view!).
   - **Breathing rate (with advanced airway / rescue breathing):** **`20–30 breaths/min`** (**1 breath every 2–3 seconds**).

---

## 3. Vascular Access, Defibrillation & Reversible Causes (`6H & 4T`) (p. 254)
- **Vascular Access:**
  - **Preferred route:** **IV route** — large accessible vein (**femoral vein**).
  - **Alternate route (if IV fails in 60 sec!):** **Intraosseous (IO) route** — **proximal tibia > distal femur** (**below tibial tuberosity** — *avoid growth plate!*).
- **Automated External Defibrillator (AED) / Defibrillator:**
  - Displays rhythm to decide management → **asynchronous depolarization** of myocardium (shock).
  - **1. Shockable rhythms (Wide QRS):**
    - **a. Ventricular Fibrillation (VF):** Irregular rhythm / QRS.
    - **b. Pulseless Ventricular Tachycardia (pVT):** Regular wide-complex rhythm / QRS.
  - **2. Non-shockable rhythms:**
    - **a. Asystole:** Flat line.
    - **b. Pulseless Electrical Activity (PEA):** Organized electrical wave, **no pulse!**
- **Reversible Causes (`6H and 4T` — printed lists 5 H bullets + 4 T's; *6th H = **Hyper/Hypokalemia** counted as 2!*):**
  - **6 H's:** **H**ypovolemia · **H**ypothermia · **H**ypoglycemia · **H**ydrogen ion (Acidosis) · **H**ypokalemia · **H**yperkalemia *(➕ standard PALS also includes **H**ypoxia!)*.
  - **4 T's:** **T**hromboembolism (*Pulmonary / Coronary*) · **T**oxin · **T**amponade (Pericardial) · **T**ension pneumothorax.

---

## 🩺 Bedside Notes & Clinical Tips
- **What you actually see / ask on rounds (code-blue reality!):**
  - **The #1 difference between *Newborn* vs. *Pediatric* vs. *Adult* CPR ratios:**
    - **Neonate (NRP):** **`3:1`** (90:30/min)
    - **Child/Infant (PALS, 2 rescuers):** **`15:2`** *(1 rescuer: `30:2`!)*
    - **Adult (ACLS):** **`30:2`**
  - **Use a *Broselow tape*!** Guessing a child's weight during a cardiac arrest causes catastrophic 10× epinephrine or shock-energy errors!
- **First-step ER / PICU action:**
  - **Minimize pauses in chest compressions (`< 10 seconds`!)** — rotate the person compressing every **2 minutes** (tired hands lose depth fast!).
  - **Confirm *Asystole* in a second lead + check loose cables** before calling it flatline!
- **Red flags & escalation:**
  - **Infant with HR `55 bpm`, cold mottled skin, weak pulse** → **don't wait for zero!** **HR `< 60` + poor perfusion = START CPR immediately!**
  - **Child with unexplained PEA after trauma/central line/severe asthma** → think **Tension Pneumothorax** (needle decompress!) or **Cardiac Tamponade** (pericardiocentesis!) — **drugs alone won't revive them!**
- **Common bedside mistakes:**
  - **Hyperventilating the child during CPR** (*squeezing the bag too fast!*) — raises intrathoracic pressure → **kills venous return & cerebral blood flow!** Stick strictly to **`1 breath every 2–3 seconds`**!
  - **Confusing *PALS Epi* (`0.1 mL/kg` of 1:10,000) with *NRP Epi* (`0.2 mL/kg` of 1:10,000)!** Know which exam question you're answering!
  - **Pushing IO needle into the *epiphyseal growth plate*** — aim **1–2 cm BELOW the tibial tuberosity** on the flat anteromedial surface!
- **Differential pearls:**
  - **Cardioversion (synchronized — *WITH a pulse!* unstable SVT/VT)** **vs. Defibrillation (asynchronous — *NO pulse!* VF/pVT)**.

---

## High-Yield Summary Box
- **m/c cause of arrest in kids:** **Respiratory > cardiac**.
- **Ratios:** 1 rescuer **`30:2`** | 2 rescuers **`15:2`** | ET tube **`100–120/min` + `20–30 breaths/min`**.
- **Pulse check (`< 10 s`):** **Brachial** (infant) · **Carotid/Femoral** (`> 1 yr`).
- **ET Tube:** **Cuffed** (`< 20–25 cm H₂O`); PALS **`(Age/4)+3.5` cuffed / `+4` uncuffed**; **NO routine cricoid pressure**.
- **IO access:** **Proximal tibia** > distal femur (below tuberosity!).
- **Shockable (VF/pVT):** **`2 J/kg` → up to `10 J/kg`**, refractory = **Amiodarone / Lidocaine**.
- **Non-shockable (Asystole/PEA):** Immediate **Epi `0.1 mL/kg` (1:10,000) q3–5 min** + fix **6H & 4T**.

---

## Quick Recall Mnemonic Set
1. **Arrest Ratios — "3:1 (Baby), 15:2 (2-Person Kid), 30:2 (Solo / Adult)"**.
2. **Pulse Check — "Baby Brachial, Big Kid Carotid/Femoral (< 10 sec)"**.
3. **Epi Dose Split — "NRP = 0.2 · PALS = 0.1" (mL/kg of 1:10,000)**.
4. **Reversible Causes — "6 H's & 4 T's":** Hypovolemia, Hypothermia, Hypoglycemia, H⁺ (acidosis), Hypo/Hyper-K⁺ *(+ Hypoxia!)* | Thrombosis, Toxin, Tamponade, Tension pneumothorax.

---

## Links & Source Footer
- **Previous:** [[PED-52 - Bleeding Disorders]]
- **Next:** [[PED-54 - Shock]]
- **Related:** [[PED-02 - Neonatal Resuscitation]]
- **Cross-Vault MOCs:** [[Anesthesia MOC]], [[Medicine MOC]]
- **Parent MOC:** [[Pediatrics MOC]]

📖 Source: Marrow Pediatrics Ed8 (v1.0, 2024), Unit: Miscellaneous, pp. 252–254 (Paediatric Resuscitation). Cross-verified against *AHA PALS Guidelines* & *Nelson Textbook of Pediatrics*.
