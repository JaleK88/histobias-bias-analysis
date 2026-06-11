# HistoBias – Turkish Parliamentary Bias Keyword Analysis

**Author:** Jale K88  
**For:** Student assistant application (Turkish & English annotation)  
**Project:** DFG-funded "Analyzing Historical and Cross-Cultural Bias through NLP" (HistoBias)  
**Supervisor:** Prof. Dr. Steffen Eger, University Technology Nuremberg (UTN)

---

## 📌 Overview

This repository contains an R-based text analysis of a **real Turkish parliamentary commission transcript** (TBMM KEFEK, 2 April 2026) on **gender‑based violence, institutional coordination, and media normalisation**.

The goal is to demonstrate the ability to:
- Preprocess Turkish political text (tokenisation, stopword removal)
- Extract **bias‑relevant keywords** aligned with HistoBias dimensions
- Produce interpretable visualisations and frequency tables

---

## 📁 Files

| File | Description |
|------|-------------|
| `histobias_analysis.R` | Full R script: loads transcript, cleans text, computes frequencies, plots bias keywords |
| `histobias_bias_plot.png` | Bar chart showing frequencies of selected bias terms |
| `histobias_word_frequencies.csv` | Complete word frequency table from the transcript |
| `histobias_bias_terms.csv` | Subset of bias‑relevant terms only |
| `transcript.txt` | Raw parliamentary text (source: TBMM public record) |

---

## 🔍 Bias Dimensions Analysed (HistoBias alignment)

| Dimension | Example keywords found |
|-----------|------------------------|
| **Gender bias** | `kadın`, `kadına`, `kadınlar`, `töre`, `namus` |
| **Institutional failure / impunity** | `cezasızlık`, `koruma kararı yok`, `tutuksuz`, `caydırıcı değil` |
| **Media normalisation** | `dizi`, `televizyon`, `normalleştirme`, `rating`, `özenti` |
| **Perpetrator attitudes** | `fail`, `sabıka`, `öfke kontrolü`, `alkol`, `madde bağımlılığı` |
| **Protective mechanisms** (inverse bias) | `kelepçe`, `KADES`, `konukevi`, `ŞÖNİM` |
| **Economic vulnerability** | `yoksulluk`, `barınma`, `iş bulma` |

> **Note:** Migration‑related terms (`göçmen`, `sığınmacı`) were absent – a finding in itself, suggesting a gap for cross‑country comparison.

---

## 🖥️ How to Run

1. Clone this repository or download the `.R` script.
2. Open `histobias_analysis.R` in RStudio.
3. Install required packages if missing:
   ```r
   install.packages(c("tidyverse", "tidytext"))
