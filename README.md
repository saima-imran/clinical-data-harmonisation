# clinical-data-harmonisation
SNOMED CT terminology standardisation of clinical microbiology data — Python.
# Clinical Data Harmonisation — Python
**Author:** Saima Imran  
**Date:** April 2026  
**Language:** Python (pandas, matplotlib, seaborn)  


---

## Project Overview

Clinical microbiology laboratories across Sweden record infection test results using inconsistent terminology. The same bacterium may be written as "E. coli", "Escherichia coli", "e.coli", or "ESCHERICHIA COLI" depending on the laboratory system, the year, or the individual entering the data. This inconsistency makes it impossible to compare or analyse data across hospitals and regions at a population scale.

This project simulates the core data harmonisation challenge faced by the **CRITICAL MICROBES** database at Umeå University — and demonstrates a computational pipeline to solve it using Python, SNOMED CT medical ontology mapping, and data quality assessment.

---

## The Problem

| Issue | Scale |
|-------|-------|
| Messy pathogen names | 22 unique variants for only 5 bacteria |
| Inconsistent result values | 18 variants for only 4 outcomes |
| Multiple laboratories | 5 Swedish labs (Umeå, Stockholm, Gothenburg, Lund, Uppsala) |
| Records processed | 200 simulated patient records |

---

## Methods

### Step 1 — Dataset Creation
A realistic simulated dataset of 200 patient records was created, representing infection test data from 5 Swedish clinical microbiology laboratories (LAB_UME, LAB_STO, LAB_GOT, LAB_LUN, LAB_UPP). Each record contains a patient ID, laboratory code, raw pathogen name, raw test result, patient age, and sample date.

The raw pathogen names and result values were deliberately made inconsistent — reflecting real-world data quality issues in clinical laboratory systems.

### Step 2 — SNOMED CT Mapping
SNOMED CT (Systematized Nomenclature of Medicine Clinical Terms) is the international standard for clinical terminology. Each pathogen was mapped to its official SNOMED CT code and standardised name using a dictionary-based mapping approach.

| Messy variant | Standardised name | SNOMED CT code |
|---------------|-------------------|----------------|
| E. coli, e.coli, ESCHERICHIA COLI | Escherichia coli | 112283007 |
| Staph aureus, staph. aureus, S. aureus | Staphylococcus aureus | 3092008 |
| Strep pneumoniae, strep pneumo | Streptococcus pneumoniae | 9861002 |
| Klebsiella, K. pneumoniae | Klebsiella pneumoniae | 56415008 |
| Pseudomonas, P. aeruginosa | Pseudomonas aeruginosa | 52499004 |

Result values were also standardised: positive/POS/pos → Positive, negative/NEG/neg → Negative, resistant/R/RES → Resistant, sensitive/S/SEN → Sensitive.

### Step 3 — Visualisation
Four charts were produced showing the before and after effect of harmonisation on both pathogen names and result values.

### Step 4 — Quality Report
A structured data quality report was generated showing harmonisation rate, SNOMED CT code assignment, and laboratory record distribution.

---

## Results

### Chart 1 — Before: 22 Messy Pathogen Names (red)
Shows the fragmented distribution of pathogen names before harmonisation. Each bar represents one unique string variant. The same bacterium appears multiple times under different names, making population-level analysis impossible.

### Chart 2 — After: 5 Standardised Pathogen Names (green)
After SNOMED CT mapping, all 22 variants collapse into 5 clean standardised names. Each bacterium now has exactly one representation, enabling cross-laboratory comparison.

### Chart 3 — Before: 18 Messy Result Values (red)
Shows 18 different ways laboratories recorded test outcomes — a mix of abbreviations, capitalisations, and full words all meaning the same four things.

### Chart 4 — After: 4 Standardised Result Values (green)
After standardisation, all 18 variants reduce to 4 clean outcomes: Positive, Negative, Resistant, Sensitive.

---

## Key Findings

- **Harmonisation rate: 100%** — all 200 records successfully mapped to SNOMED CT
- **Pathogen name variants reduced: 22 → 5**
- **Result value variants reduced: 18 → 4**
- **Data is now ready for population-scale linkage to Swedish national registers**

---

## Relevance to CRITICAL AI Project

This project directly demonstrates the core computational challenge of the CRITICAL AI doctoral project at Umeå University — developing robust methods to harmonise nationwide clinical microbiology data and link it to longitudinal population registries. The techniques demonstrated here — dictionary-based terminology mapping, SNOMED CT standardisation, and data quality assessment — form the foundation of the CRITICAL MICROBES database pipeline.

---

## Tools and Libraries

| Library | Purpose |
|---------|---------|
| pandas | Data loading, cleaning, transformation |
| numpy | Numerical operations and random data generation |
| matplotlib | Chart creation and saving |
| seaborn | Statistical visualisation styling |
| collections.Counter | Frequency counting of terminology variants |
| re | Regular expression text cleaning |

---

## Files

- `clinical_data_harmonisation.ipynb` — main Jupyter notebook
- `harmonisation_results.png` — before/after visualisation chart
- `README.md` — this file

---

## How to Run

```bash
# Install required libraries
pip install pandas numpy matplotlib seaborn

# Open Jupyter
jupyter notebook

# Open clinical_data_harmonisation.ipynb and run all cells
