---
title: "PED-02 - Neonatal Resuscitation"
chapter: PED-02
volume: Vol 1 (Neonatology)
section: Neonatology
source: "Marrow Pediatrics Ed8 (v1.0, 2024), printed pp. 6-9"
tags: [pediatrics, neonatology, neonatal-resuscitation, nrp, golden-minute, mrsopa, bmv, adrenaline, neet-pg, inicet]
---

# PED-02 - Neonatal Resuscitation

> [!info] How to read this note
> - **Unmarked text** = what the book prints (pp. 6–9 — **all 4/4 pages complete**).
> - **➕ Beyond the book** = brief clarifications added from standard textbooks (*NRP 8th/9th ed* / *IAP*) only where needed to make a mechanism crystal clear.
> - **⚖️** = book vs. standard guideline/textbook difference (always state both and note what the exam expects).
> - **⚠️** = handwriting/scan quirk, OCR misprint, or cut-off/swapped text resolved in context.
> - **🩺** = practical bedside / labour-room / NICU tip.

## Why This Chapter Matters
- **Golden Minute (1 min):** Complete initial steps (warm, dry, stimulate, position/suction if needed) and initiate **PPV** within **1 minute** if **HR < 100/min** or **apnea/gasping**.
- **Targeted Preductal SpO₂ (Right Hand):** **1 min: 60–65%**, **2 min: 65–70%**, **3 min: 70–75%**, **4 min: 75–80%**, **5 min: 80–85%**, **10 min: 85–95%**.
- **FiO₂ Cut-off:** **≥ 35 weeks = Room air (21% O₂)**; **< 35 weeks = 21–30% O₂** (excess O₂ → **ROP / blindness**).
- **MRSOPA:** **Mask repositioning** is the **m/c cause** of inadequate BMV response; **Congenital Diaphragmatic Hernia (CDH)** is an **absolute contraindication** to BMV.
- **Chest Compressions & Adrenaline:** **3:1 ratio** (**90 compressions : 30 ventilations/min**), **2-thumb technique** over lower 1/3rd sternum (use **100% O₂** during compressions!); **Adrenaline IV/IO (umbilical vein) 0.2 mL/kg of 1:10,000** (`0.02 mg/kg`) + **3 mL NS flush**.
- **Related Chapters:** [[PED-01 - Normal Newborn]], [[PED-04 - Respiratory Distress in Newborn]] (CDH), [[PED-07 - Neonatal Reflexes, HIE and Neonatal Seizures]].

---

## Starting From Zero (terms you need first)

| Term | Plain-language meaning |
|---|---|
| **Golden minute** | The first **60 seconds** after birth during which initial stabilization and Positive Pressure Ventilation (if needed) must begin. |
| **Sniffing position** | Slight neck extension (towel under shoulders) that aligns the newborn airway — neither hyperextended nor flexed. |
| **Positive Pressure Ventilation (PPV)** | Actively pushing air/O₂ into the baby's lungs using a bag-and-mask (non-invasive) or ET tube (invasive). |
| **MRSOPA** | Ordered 6-step troubleshooting checklist when BMV fails to raise heart rate or move the chest. |
| **Preductal SpO₂** | Oxygen saturation measured on the **right hand** (reflects blood going to the brain **before** the ductus arteriosus). |
| **Delayed Cord Clamping (DCC)** *(➕)* | Waiting **30–60 s** after birth before clamping the umbilical cord to boost newborn blood volume & iron stores. |

---

## 1. Priority & Management Algorithm (p. 6)

![[PED-02-nrp-golden-minute.jpg]]
*NRP "Golden Minute" quick-recall poster: first 60 s triage, HR action ladder (`≥100` / `<100` MR. SOPA / `<60` 3:1 compressions + 100% O₂), epinephrine dose, and target SpO₂. Custom study diagram verified against Marrow Pediatrics Ed8 pp. 6–9 & AAP NRP 8th Ed.*
- **Priority of management in newborn:** **1st: Respiration** (crying after birth) → **2nd: Temperature** → **3rd: Circulation**.
- **4 Pre-birth questions** (predict & plan delivery outcome):
  1. **Term gestation?** *(expected gestational age?)*
  2. **Clear amniotic fluid?**
  3. **Risk factors present?** (maternal or fetal — *NRP 8th/9th ed: "Any additional risk factors?"*)
  4. **Umbilical cord management plan:** Delay cord clamping for **30–60 s** after birth *(⚖️ Marrow prints "only if baby cried after birth"; NRP 8th/9th ed recommends DCC **30–60 s** for vigorous **term & preterm** infants — immediate clamping only if non-vigorous or placental circulation emergency like abruption/bleeding previa/cord prolapse)*.

```mermaid
flowchart TD
    A["4 Pre-birth Questions\n(GA, Fluid, Risk factors, Cord plan)"] --> B["Birth: Term? Good tone? Breathing/crying?"]
    B -- "YES (Vigorous)" --> C["Routine Care w/ Mother\nWarm, dry, skin-to-skin, DCC 30–60 s"]
    B -- "NO (Apnea/poor tone)" --> D["⏱ Golden Minute (0–60 s): Initial Steps\nWarm, Sniffing position, Suction ONLY if obstructed,\nDry, Stimulate"]
    D --> E{"Apnea/gasping OR HR < 100?"}
    E -- "NO (HR ≥ 100, labored/cyanosis)" --> F["Position/clear airway, SpO₂ monitor\nO₂ if needed; CPAP if preterm/labored"]
    E -- "YES" --> G["Start PPV (40–60/min) + Preductal SpO₂\n(30 s effective PPV; MRSOPA if no chest rise!)"]
    G --> H{"HR < 60 after 30 s\neffective PPV?"}
    H -- "NO (HR ≥ 100)" --> I["Continue/wean PPV & post-resuscitation care"]
    H -- "YES (HR < 60)" --> J["Secure ET / Advanced Airway + 100% O₂\nChest Compressions 3:1 (90:30/min) × 60 s"]
    J --> K{"HR still < 60?"}
    K -- "YES" --> L["IV/IO Adrenaline 0.2 mL/kg (1:10,000)\n+ 3 mL NS flush (q3–5 min)\nConsider NS 10 mL/kg if blood loss"]
    K -- "No response at 20 min" --> M["Discuss stopping resuscitation\n(consider team & family)"]
```

---

## 2. Initial Steps & HR/Respiratory Assessment (p. 7)
1. **Temperature:** Keep baby under **radiant warmer** *(➕ for `< 32 wks`, place directly in **polyethylene plastic wrap/bag** without drying first + hat!)*.
2. **Breathing:** Gentle tactile stimulation — **rubbing over back** (cotton towel) or **flicking soles**. *(Never shake or slap!)*
3. **Airway:**
   - **Positioning:** Slight neck extension (**Sniffing position**) using a **towel under shoulder** (avoid hyperextension or flexion).
   - **Suctioning (only if needed / obstructed):** Order = **Mouth → Nose** *(suctioning nose first stimulates gasping → aspirates mouth secretions!)*.

### Assessment of HR & Respiratory Effort
- **HR > 100/min + poor/labored breathing:**
  - **O₂ supplementation** via **O₂ hood** (commonly used) or **nasal prongs** / free-flow O₂.
  - **If preterm (< 32 wks):** **CPAP** (opens collapsed alveoli).
- **HR < 100/min OR Not breathing/apnea:**
  - **PPV:** **Non-invasive (Bag-and-Mask Ventilation, BMV)** used initially → upon failure → **Invasive (Endotracheal Tube, ET)** *(➕ or laryngeal mask airway for `≥ 34 wks` / `≥ 2 kg` in NRP 8th/9th ed)*.

---

## 3. Bag-and-Mask Ventilation (BMV), Target SpO₂ & MRSOPA (pp. 7–8)
- **Ambu-bag volume:** **240 to 750 mL** *(never use an adult bag!)*.
- **Rate:** **40–60 breaths/min** *(mental rhythm: **"Breathe – two – three, Breathe – two – three"**)*.
- **Response monitoring:** **HR > 100/min** *(most sensitive indicator of effective ventilation!)*.
- **Pressure:**
  - **1st breath:** **30–40 cm H₂O** (higher to open stiff fluid-filled airway).
  - **Subsequent breaths:** **15–20 cm H₂O** (lower to prevent hyperinflation/alveolar rupture — **≥ 20–25 cm H₂O** is standard starting PIP).
- **FiO₂ (based on gestational age):**
  - **≥ 35 weeks:** **Room air (21% O₂)**.
  - **< 35 weeks:** Start with **21–30% O₂**, titrate to target SpO₂ (measured at **right hand**).
  - Excess O₂ in preterm → hyperoxia damage → **Retinopathy of Prematurity (ROP) → blindness** + bronchopulmonary dysplasia.

| Minutes After Birth | Targeted Preductal SpO₂ |
|---|---|
| **1 min** | **60–65%** |
| **2 min** | **65–70%** |
| **3 min** | **70–75%** |
| **4 min** | **75–80%** |
| **5 min** | **80–85%** |
| **10 min** | **85–95%** |

### Ventilation Correction Steps — **MRSOPA** (p. 8)
1. **M — Mask repositioning:** Incorrect position/seal = **m/c cause** of inadequate response.
2. **R — Readjust head position** (back to sniffing position).
3. **S — Suction** (mouth then nose — remove secretions).
4. **O — Open mouth** (lift jaw slightly forward).
5. **P — Pressure increase** over bag (by `5–10 cm H₂O`, max `40 cm H₂O`).
6. **A — Alternate airway (ET tube or LMA)** if all steps fail.
- **Absolute Contraindication to BMV:** **Congenital Diaphragmatic Hernia (CDH)** (air enters esophagus → inflates intrathoracic bowel → compresses lungs). *Go straight to **ET intubation + NG decompression**!*

---

## 4. Endotracheal Intubation, Chest Compressions & Adrenaline (p. 9)
- **Laryngoscope:** **Straight blade (Miller)** — **Size 00 (`< 1 kg`)**, **Size 0 (Preterm)**, **Size 1 (Term)**.
- **ET Tube type:** **Uncuffed** (prevents pressure tracheal necrosis on narrow subglottic area).
- **ET Inner Diameter (by weight):** **< 1 kg (`< 28 wks`): 2.5 mm** | **1–2 kg (`28–34 wks`): 3.0 mm** | **> 2.5 kg *(⚖️ NRP: > 2.0 kg / ≥ 34 wks)*: 3.5 mm**.
- **Best method to confirm placement:** **End-tidal CO₂ (EtCO₂)** using **capnography / colorimetric detector** *(+ rising HR, symmetric breath sounds, chest rise)*.
- **Insertion depth:** **Naso-tragal length (cm) + 1 cm** *(➕ quick shortcut: **Weight in kg + 6 cm** at lip!)*.
- **Chest Compressions (when HR < 60/min despite 30 s effective PPV):**
  - **Ratio:** **3:1** (**90 compressions : 30 ventilations** in 1 min — *"One-and-two-and-three-and-breathe-and"*).
  - **Technique:** **2-thumb encircling hands technique** (from head end), over **lower 1/3rd of sternum**, depth **1/3rd AP diameter**.
  - **Oxygen:** **⚖️ Switch immediately to 100% FiO₂** whenever starting chest compressions!
  - **Duration before rechecking HR:** **60 seconds** on cardiac monitor (NRP 8th/9th ed) *(Marrow summarizes 30 s cycle)* → goal **HR > 60/min**.
- **Adrenaline (Epinephrine — 1:10,000 = 0.1 mg/mL):**
  - **Preferred route:** **IV (umbilical vein)** → if inaccessible → **Intraosseous (IO)**.
  - **NRP Dose & Strength:** **0.2 mL/kg** (`0.02 mg/kg`) of **1:10,000** solution *(range `0.01–0.03 mg/kg`)*, **followed by a 3 mL NS flush!**
  - ➕ **Temporary ET dose** (ONLY while IV/IO access is being placed): **`0.5–1.0 mL/kg` (`0.05–0.1 mg/kg`)** of `1:10,000`.
- **Volume Expansion (if shock / acute blood loss unresponsive to CPR + Epi):** **10 mL/kg NS** (or O-negative PRBCs if severe hemorrhage) over 5–10 min.

> [!warning] ⚖️ NRP 8th/9th Ed Key Reminders vs. Older Notes
> - **Meconium-stained liquor (MSL) in a NON-vigorous baby:** Routine endotracheal suctioning is **NO LONGER recommended** — proceed with initial steps + PPV just like clear fluid!
> - **3-lead ECG cardiac monitor** is strongly preferred over stethoscope/palpation when starting compressions (most accurate HR!).

---

## 🩺 Bedside Notes & Clinical Tips
- **What you actually see / ask on rounds (before delivery!):**
  - **Always run a pre-delivery checklist** before catching a high-risk baby: warm towels, radiant warmer ON, blender set (`21%` ≥ 35 wk / `21–30%` < 35 wk), right-sized mask + self-inflating bag/T-piece resuscitator tested, suction set (`80–100 mmHg`), laryngoscope light bright, appropriate ET tube (`2.5/3.0/3.5`).
  - **Listen at the left chest (or use ECG leads)** to count HR for **6 seconds × 10 = bpm** — fast, reliable, avoids wasting time!
- **First-step labour-room action:**
  - **Effective ventilation fixes > 90% of neonatal arrests!** Most babies who aren't breathing are **NOT** having primary cardiac arrest — they are hypoxic. Never jump to chest compressions before confirming **good chest rise** with **MRSOPA**!
  - Put the **pulse oximeter probe on the RIGHT hand/wrist** (preductal) **first**, *then* plug it into the monitor (reduces motion artifact and reads faster).
- **Red flags & escalation:**
  - **HR drops below 60 despite PPV** → call for extra hands immediately (1 person ventilates/leads, 1 compresses, 1 prepares **UVC / IO + Epinephrine**).
  - **Unexpected scaphoid abdomen + poor air entry + heart sounds shifted right** → suspect **CDH** immediately → **STOP BMV**, drop a **large-bore OG tube**, and **intubate!**
  - **Pale, poor perfusion, maternal abruption/vasa previa** → prepare **10 mL/kg NS** or **emergency O-negative blood**.
- **Common bedside mistakes:**
  - **Suctioning nose before mouth** → baby gasps and inhales oral secretions.
  - **Cranking 100% O₂ from birth in a term or preterm baby** → oxidative injury / **ROP**. (Only turn up to **100% O₂** when starting **chest compressions**!)
  - **Using a 2-finger technique instead of 2-thumb encircling** — 2-thumb produces better coronary perfusion and tires less!
  - **Forgetting the 3 mL NS flush** after IV umbilical vein epinephrine — drug just sits inside the catheter!
  - **Delaying ventilation to wait for 1-min APGAR** (see [[PED-01 - Normal Newborn]]).
- **Differential pearls:**
  - **Primary apnea** (responds quickly to **tactile stimulation**) **vs. Secondary apnea** (does **NOT** respond to stimulation — **needs PPV immediately!** You can't tell them apart visually at birth, so if not breathing after brief stimulation → **start PPV!**).

---

## High-Yield Summary Box
- **Golden minute:** 1 min; **Delayed cord clamping:** 30–60 s (vigorous term & preterm).
- **Suction order:** **Mouth → Nose** (only if obstructed — no routine ET suction for MSL!). **Sniffing position** with shoulder towel.
- **BMV:** **240–750 mL**, **40–60/min**, 1st breath **30–40 cm H₂O**, subsequent **15–20 cm H₂O**; **CDH = absolute C/I**.
- **FiO₂:** **≥ 35 wks = 21%**; **< 35 wks = 21–30%**; **100% O₂ during compressions**. **SpO₂ at 5 min = 80–85%**, **10 min = 85–95%**.
- **ET tube:** **Uncuffed**, straight blade (00 `< 1 kg`, 0 preterm, 1 term), size **2.5 / 3.0 / 3.5 mm**, depth = **NTL + 1 cm** (or **wt + 6 cm**), confirm by **EtCO₂**.
- **CPR:** **3:1** (90:30/min), 2-thumb, lower 1/3rd sternum; **Adrenaline 0.2 mL/kg (1:10,000) IV/IO + 3 mL NS flush**; **NS bolus 10 mL/kg**; consider stopping at **20 min**.

---

## Quick Recall Mnemonic Set
1. **BMV Fix — "MRSOPA":** **M**ask, **R**eposition, **S**uction, **O**pen mouth, **P**ressure, **A**lternate airway.
2. **Suction — "M before N" (alphabetical):** **M**outh before **N**ose.
3. **Target SpO₂:** Start at **60–65% (1 min)** and add **+5% every minute** until 5 min (**80–85%**), then **85–95% at 10 min**.
4. **ET Depth Shortcut:** **"Weight + 6"** (lip-to-tip cm) or **"NTL + 1"**.
5. **Epi Flush:** **"0.2 mL/kg, then 3 mL push!"** (1:10,000 IV/IO).

---

## Links & Source Footer
- **Previous:** [[PED-01 - Normal Newborn]]
- **Next:** [[PED-03 - Necrotizing Enterocolitis and Neonatal Sepsis]]
- **Related:** [[PED-04 - Respiratory Distress in Newborn]], [[PED-07 - Neonatal Reflexes, HIE and Neonatal Seizures]]
- **Cross-Vault MOCs:** [[Anesthesia MOC]], [[Obstetrics and Gynaecology MOC]]
- **Parent MOC:** [[Pediatrics MOC]]

📖 Source: Marrow Pediatrics Ed8 (v1.0, 2024), Unit: Neonatology, pp. 6–9 (Neonatal Resuscitation). Cross-verified against *NRP 8th/9th Edition (AAP/AHA)* & *IAP* guidelines.
