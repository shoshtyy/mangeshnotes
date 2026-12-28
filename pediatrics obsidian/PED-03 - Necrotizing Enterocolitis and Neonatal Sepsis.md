---
title: "PED-03 - Necrotizing Enterocolitis and Neonatal Sepsis"
chapter: PED-03
volume: Vol 1 (Neonatology)
section: Neonatology
source: "Marrow Pediatrics Ed8 (v1.0, 2024), printed pp. 10-14"
tags: [pediatrics, neonatology, nec, modified-bells-staging, pneumatosis-intestinalis, neonatal-sepsis, sepsis-screen, neet-pg, inicet]
---

# PED-03 - Necrotizing Enterocolitis and Neonatal Sepsis

> [!info] How to read this note
> - **Unmarked text** = what the book prints (pp. 10–14 — **all 5/5 pages complete**).
> - **➕ Beyond the book** = brief clarifications added from standard textbooks (*Nelson* / *NNF* / *IAP*) only where needed to make a mechanism crystal clear.
> - **⚖️** = book vs. standard guideline/textbook difference (always state both and note what the exam expects).
> - **⚠️** = handwriting/scan quirk, OCR misprint, or cut-off/swapped text resolved in context.
> - **🩺** = practical bedside / NICU tip.

## Why This Chapter Matters
- **Modified Bell's Staging (NEC):** **Stage IIA = Pneumatosis intestinalis** (characteristic of NEC); **Stage IIB = Pneumatosis portalis** (portal vein gas); **Stage IIIB = Pneumoperitoneum** (absolute indication for surgery).
- **Neonatal Sepsis Organisms (India vs. Worldwide):** **India = *Klebsiella* (m/c)** > *Acinetobacter* > *S. aureus*; **Worldwide = Group B *Streptococcus* (GBS)** > *E. coli* > *Listeria*.
- **Sepsis Screen (≥ 2 positive):** **TLC < 5000/mm³**, **ANC < 1800/mm³**, **I/T ratio > 0.2**, **Micro-ESR > 15 mm/hr**, **CRP > 1 mg/dL**; **Newest marker = ↑ Procalcitonin**; **Gold standard = Blood culture**.
- **Lumbar Puncture Rule:** Do LP in **all symptomatic babies** (and LOS workups); **contraindicated / not needed in asymptomatic EOS babies** (even with risk factors).
- **Related Chapters:** [[PED-01 - Normal Newborn]], [[PED-06 - Neonatal Hypothermia and Neonatal Hypoglycemia]], [[PED-14 - Breastfeeding]] (HMOs prevent NEC).

---

## Starting From Zero (terms you need first)

| Term | Plain-language meaning |
|---|---|
| **Necrotizing Enterocolitis (NEC)** | Most common & devastating **surgical emergency in neonates** — ischemic/inflammatory necrosis of the immature preterm gut *(m/c site: **terminal ileum & ascending colon**!)*. |
| **Pneumatosis intestinalis** | Air bubbles trapped **inside the intestinal wall** on X-ray (made by gas-forming bacteria) — pathognomonic of **Stage IIA NEC**. |
| **Pneumatosis portalis** | Air from the gut wall tracking up the superior mesenteric vein into the **portal vein** (branching dark lines over the liver) — **Stage IIB NEC**. |
| **Early-onset vs. Late-onset sepsis** | Cut-off is **72 hours of life**: **< 72 hrs = maternal source**; **> 72 hrs = hospital/community-acquired**. |
| **I/T ratio** | Ratio of **immature (bands) to total neutrophils**; **> 0.2** indicates marrow stress from bacterial infection. |

---

## 1. Necrotizing Enterocolitis (NEC) (pp. 10–11)
- **Most common and devastating surgical emergency in neonates.**
- **Etiopathogenesis:**
  1. **Prematurity (< 32 weeks)** → immaturity of GI mucosa, immunity & gut motility.
  2. **Top feeds without breastmilk** (formula, cow's milk) → pathogenic bacterial colonization → inflammatory necrosis. *(➕ Breastmilk **prevents NEC** via **sIgA, lactoferrin, & HMOs**!)*
  3. **Other factors:** **Asphyxia**, **maternal cocaine use**, **polycythemia**, **congenital heart disease** → splanchnic vasoconstriction → ischemia & necrosis.

### 1.1 Modified Bell's Staging (pp. 10–11)

| Stage | Clinical Features | Imaging |
|---|---|---|
| **IA** *(Suspect NEC)* | Non-specific (vomiting, abdominal distension, temperature instability) + **Occult blood in stools** | Normal / mild ileus |
| **IB** *(Suspect NEC)* | **Gross blood in stools** | Normal / mild ileus |
| **IIA** *(Definite NEC)* | **Absent bowel sounds** ± abdominal tenderness | **Pneumatosis intestinalis** *(characteristic of NEC)* |
| **IIB** *(Definite NEC)* | Absent bowel sounds + **abdominal wall edema** | **Pneumatosis portalis** *(air in intestinal wall → SMV → portal vein)* |
| **IIIA** *(Complicated NEC)* | **Induration, redness/erythema of abdominal wall, tenderness**, septic shock/DIC | Ascites *(peritonitis without perforation)* |
| **IIIB** *(Complicated NEC)* | **Intestinal perforation** | **Pneumoperitoneum** *(air under diaphragm / football sign!)* |

- **Lab triad (seen only after Stage IIB):** **Thrombocytopenia**, **Metabolic acidosis**, **Hyponatremia** (not great for early diagnosis).

![[PED-03-nec-xray.jpg]]
*Necrotizing Enterocolitis (Stage IIA/IIB) abdominal radiograph: bubbly/linear intramural gas (**pneumatosis intestinalis**) in the right lower quadrant **plus** branching dark lines of **portal venous gas** (**pneumatosis portalis**) overlying the right liver shadow. Source: [Wikimedia Commons — File:Pneumatosis_intestinalis_und_hepatis_bei_NEC_0W_-_CR_ap_-_001.jpg](https://commons.wikimedia.org/wiki/File:Pneumatosis_intestinalis_und_hepatis_bei_NEC_0W_-_CR_ap_-_001.jpg) by Hellerhoff (CC BY-SA 4.0).*

### 1.2 Management of NEC (p. 11)

```mermaid
flowchart LR
    A["Suspected / Definite NEC"] --> B["Stop ALL feeds (NPO) + OG decompression\n+ TPN + IV Antibiotics"]
    B --> C{"Pneumoperitoneum\n(Stage IIIB)?"}
    C -- "NO (IA → IIIA)" --> D["Medical Management\nIA: 3 d | IB: 7–10 d | II–IIIA: 14 d\n(Amp/Penicillin + Aminoglycoside + Metro)"]
    C -- "YES (Perforation!)" --> E{"Hemodynamically\nStable?"}
    E -- "UNSTABLE / ELBW" --> F["Bedside Peritoneal Drainage\n→ stabilize → Laparotomy"]
    E -- "STABLE" --> G["Exploratory Laparotomy\nResection & Anastomosis / Stoma"]
```

- **Until Stage IIIA — Medical Management:**
  - **NPO** + **OG/NG tube decompression** + **Total Parenteral Nutrition (TPN)**.
  - **IV Antibiotics:** **Penicillin/Ampicillin** (Gram +ve) + **Aminoglycosides** (Gram −ve) + **Metronidazole** (Anaerobes — *especially in Stage II/III!*).
  - **Duration:** **Stage IA: 3 days** | **Stage IB: 7–10 days** | **Stage II & IIIA: 14 days**.
- **Stage IIIB (Perforation) — Surgical Management:**
  - **Hemodynamically unstable:** **Peritoneal drainage** (emergency bedside) → after stabilization → **Laparotomy**.
  - **Hemodynamically stable:** **Laparotomy** → **Resection & anastomosis** (or temporary stoma).
  - If untreated: **m/c cause of neonatal GI surgical mortality**.
  - ➕ **Late complication:** **Intestinal stricture** (m/c: colon) presenting weeks later with obstruction!

---

## 2. Neonatal Sepsis (pp. 12–14)

### 2.1 Early-Onset vs. Late-Onset Sepsis (p. 12)

| Feature | Early-Onset Sepsis (EOS) | Late-Onset Sepsis (LOS) |
|---|---|---|
| **Onset** | **First 72 hrs of life** | **> 72 hrs** |
| **Source** | **Maternal** (ascending/intrapartum) | **Hospital-acquired / community infection** |
| **Risk factors** | **Chorioamnionitis**, maternal genital infection (foul-smelling liquor), **ROM > 72 hrs** *(⚖️ standard textbook/IAP risk flag: **PROM > 18 hrs**!)*, maternal fever, ≥ 3 unclean PV exams | **Unclean hands** of healthcare workers/caregivers, **LBW** (↓ immunity), **lack of breastfeeding**, central lines/ventilators |
| **Type of infection** | **Pneumonia >> Sepsis** | **Equal incidence** of Sepsis, Pneumonia & Meningitis |

### 2.2 Organisms & Clinical Features (p. 12)
- **India:** **1. *Klebsiella* (m/c)**, **2. *Acinetobacter***, **3. *S. aureus***.
- **Worldwide:** **1. Group B *Streptococcus* (GBS)**, **2. *E. coli***, **3. *Listeria***.
- **Symptoms:** Non-specific — **suspect sepsis in any sick baby**.
  - **Early:** Change in feeding pattern (refusal of feeds), lethargy, **hypothermia >> fever**, apnea, prolonged CRT.
  - **Pneumonia:** Respiratory distress. **Meningitis:** Fever, irritability, **high-pitched cry, bulging fontanelle**, seizures.

### 2.3 Investigations & Sepsis Screen (p. 13)
- **Gold standard:** **Blood culture** *(draw **≥ 1 mL** blood **before** starting antibiotics, but never delay antibiotics waiting for it!)*
- **Sepsis Screen (Positive if ≥ 2 findings present):**

| Component | Value in Sepsis |
|---|---|
| **Total Leukocyte Count (TLC)** | **↓ (< 5000 / mm³)** |
| **Absolute Neutrophil Count (ANC)** | **↓ (< 1800 / mm³)** |
| **Immature / Total (I/T) neutrophil ratio** | **↑ (> 0.2)** |
| **Micro-ESR** | **↑ (> 15 mm/hr)** *(in 1st hr)* |
| **CRP** | **↑ (> 1 mg/dL)** |

- **Newest marker:** **↑ Procalcitonin** *(rises faster than CRP!)*.
- **Lumbar Puncture:** Indicated in **all symptomatic babies**; **avoid/not needed in asymptomatic EOS babies** (even with maternal risk factors).

### 2.4 Empirical Antibiotics & Sepsis Algorithm (pp. 13–14)

| Clinical Scenario | Empirical Regimen |
|---|---|
| **Low resistance (community / EOS)** | **Penicillin / Ampicillin** (Gram +ve) + **Aminoglycoside** (Amikacin / Gentamicin) |
| **Suspected meningitis** | **Ampicillin + 3rd-gen Cephalosporin (Cefotaxime)** *(➕ avoid **Ceftriaxone** in neonates → displaces bilirubin from albumin → **kernicterus** & precipitates with IV Ca²⁺!)* |
| **High resistance (NICU / LOS)** | **Piperacillin-Tazobactam + Amikacin (m/c)** OR **Ciprofloxacin + Amikacin** |

- **Duration:** **Culture-negative: 5–7 days (1 wk)** | **Culture-positive (others): 2 weeks** | **Meningitis: 3 weeks** *(Gram-negative meningitis often needs **≥ 21 days**!)*.

```mermaid
flowchart TD
    A["Suspected Neonatal Sepsis"] --> B{"EOS (< 72 h)\nor LOS (> 72 h)?"}
    B -- "EOS (< 72 h)" --> C{"Risk factors / Symptoms?"}
    C -- "No risk, well" --> D["Routine observation"]
    C -- "Risk factors, well" --> E["Blood culture + Empirical Abx\n(NO LP!)"]
    C -- "Symptomatic" --> F["Blood culture + LP + Empirical Abx"]
    B -- "LOS (> 72 h)" --> G{"Well vs. Sick?"}
    G -- "Well, no symptoms" --> D
    G -- "Symptoms (+), NOT sick" --> H["Sepsis Screen\n(if ≥ 2 positive → Culture + LP + Abx)"]
    G -- "Symptoms (+), SICK" --> F
```

---

## 🩺 Bedside Notes & Clinical Tips
- **What you actually see / ask on rounds:**
  - **First classic sign of NEC** in a preterm baby: **feeding intolerance** (increased pre-feed gastric residuals, **bilious/green vomiting**, shiny distended belly) + **new apnea/bradycardia** — *don't wait for bloody stools!*
  - **Always inspect abdominal wall color** & **mark the baseline abdominal girth** with a skin pen q4–6h in suspected NEC!
  - **Sepsis never shouts in newborns!** A mom saying *"he just seems quiet and stopped sucking well"* IS a sepsis workup until proven otherwise.
- **First-step NICU action:**
  - **Suspected NEC:** **STOP feeds immediately (NPO)**, put a **large-bore OG tube on free drainage**, start **IV maintenance fluids + antibiotics**, and order a **left-lateral decubitus abdominal X-ray** *(best view to spot free air over the liver — pneumoperitoneum!)*.
  - **Suspected sepsis:** Draw **1–2 mL blood culture aseptically** → **push first dose of IV antibiotics IMMEDIATELY** (every hour of delay raises mortality!).
- **Red flags & escalation:**
  - **Erythema/induration/bruising of anterior abdominal wall** in NEC = **Stage IIIA / impending perforation** → call **pediatric surgery TODAY**, not after it ruptures!
  - **Persistent thrombocytopenia + metabolic acidosis + falling BP** despite antibiotics → escalating shock / fungal sepsis (*Candida*!) / perforated NEC.
- **Common bedside mistakes:**
  - **Giving Ceftriaxone to a jaundiced neonate** → **ALWAYS pick Cefotaxime** (Ceftriaxone displaces bilirubin → **kernicterus** + fatal calcium-ceftriaxone lung/kidney precipitates!).
  - **Skipping the LP** in a baby with *positive blood culture* — meningitis frequently co-exists even without a bulging fontanelle!
  - **Using a tiny heel-prick blood volume** (`0.1 mL`) for culture → massive false-negative rate! Draw **≥ 1 mL** venous blood.
- **Differential pearls:**
  - **NEC (preterm, formula, pneumatosis intestinalis)** **vs. Spontaneous Intestinal Perforation (SIP)** *(ELBW baby + **early steroids/indomethacin**, **pneumoperitoneum WITHOUT pneumatosis intestinalis**, well-looking belly!)*.

---

## High-Yield Summary Box
- **NEC:** **< 32 wks + formula** (breastmilk protects!); **IIA = Pneumatosis intestinalis**, **IIB = Pneumatosis portalis**, **IIIB = Pneumoperitoneum** (drainage if unstable, laparotomy if stable).
- **Sepsis organisms:** **India = *Klebsiella***; **World = GBS**.
- **Sepsis screen (≥ 2):** TLC **< 5000**, ANC **< 1800**, I/T **> 0.2**, micro-ESR **> 15**, CRP **> 1**; newest = **Procalcitonin**; gold standard = **Blood culture**.
- **Meningitis antibiotic rule:** **Ampicillin + Cefotaxime** (**NEVER Ceftriaxone!**).
- **Antibiotic duration:** Culture −ve **1 wk**, Culture +ve **2 wks**, Meningitis **3 wks**.

---

## Quick Recall Mnemonic Set
1. **Bell's Imaging — "Intestinalis (IIA) → Portalis (IIB) → Peritoneum (IIIB)":** Air moves from gut **wall** → **portal vein** → **peritoneal cavity**.
2. **Sepsis Duration — "1 – 2 – 3 Weeks":** **1** wk (culture −ve), **2** wks (culture +ve), **3** wks (meningitis).
3. **India vs World Sepsis — "KAS vs GEL":** India = **K**lebsiella, **A**cinetobacter, **S**taph; World = **G**BS, **E**. coli, **L**isteria.
4. **Neonate Cephalosporin Rule:** **"CefoTAXime = Safe; CefTRIAxone = Trouble (kernicterus + Ca²⁺)!"**

---

## Links & Source Footer
- **Previous:** [[PED-02 - Neonatal Resuscitation]]
- **Next:** [[PED-04 - Respiratory Distress in Newborn]]
- **Related:** [[PED-01 - Normal Newborn]], [[PED-14 - Breastfeeding]]
- **Cross-Vault MOCs:** [[Microbiology MOC]], [[Surgery MOC]]
- **Parent MOC:** [[Pediatrics MOC]]

📖 Source: Marrow Pediatrics Ed8 (v1.0, 2024), Unit: Neonatology, pp. 10–14 (Necrotizing Enterocolitis & Neonatal Sepsis). Cross-verified against *Nelson Textbook of Pediatrics*, *NNF*, *IAP*, and *Wikimedia Commons* radiographs.
