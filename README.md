# Glaucoma Neuro-Rehab Predictor (GNRP)

**Machine Learning & Explainable AI Pipeline for Personalized Post-Surgical Neuroprotection in Advanced Open-Angle Glaucoma**

> **Interactive Notebook:** [Launch in Google Colab](https://google.com)  
> **Stack:** Python 3.10+ | CatBoost | Scikit-Learn | SHAP | Pandas | Matplotlib

## Overview
Primary Open-Angle Glaucoma (POAG) is a leading cause of irreversible blindness. Even after successful surgical normalization of intraocular pressure (IOP) via Non-Penetrating Deep Sclerectomy (NPDS), progressive retinal ganglion cell (RGC) dysfunction frequently persists due to neuroinflammation, hypoxia, and mitochondrial metabolic crisis.

Based on findings from a **PhD dissertation in Ophthalmology** (*Krasnov Research Institute of Eye Diseases, Moscow, 2026*), this repository implements an end-to-end Data Science pipeline that models **morphofunctional dissociation** and predicts patient response to multimodal physiostimulation.

## Clinical Protocol & Study Design
* **Cohort:** 78 patients (78 eyes) with Stage III POAG post-NPDS, modeled into a statistically calibrated synthetic cohort ($N = 600$) preserving empirical distributions and correlation structures ($r_s = 0.84$).
* **Therapeutic Window:** Adjuvant rehabilitation initiated at **1 month post-surgery** (following hydrodynamic adaptation).
* **Multimodal Physiostimulation Protocol (10 daily sessions):**
  1. **Transcranial Magnetostimulation (TCMS):** Traveling pulsed magnetic field ($43\text{ mT}$, $1\text{–}16\text{ Hz}$) combined with electrical stimulation ($25\text{ mA}$, $8\text{–}80\text{ Hz}$).
  2. **Endonasal Electrophoresis of Semax 0.1%:** Targeted perineural neuropeptide delivery bypassing the blood-brain/blood-ocular barrier ($0.6\text{–}1.0\text{ mA}$, $8\text{–}15\text{ min}$).
  3. **Thermal Heliox Inhalation:** Normobaric $21\%\text{ O}_2 / 79\%\text{ He}$ gas mixture heated to $85^\circ\text{C}$ ($11\text{ min}$) to reduce oxidative stress and improve tissue oxygenation.

## Key Scientific & ML Findings
1. **Morphofunctional Dissociation Verified by SHAP:** Static structural OCT metrics (`RNFL`, `GCC`) show no statistically significant change over 6 months ($p > 0.05$) and minimal predictive weight in `CatBoost` models. Conversely, transient and steady-state Pattern Electroretinography (`AN95`, `AP1ssP`) serve as primary early biomarkers of RGC viability and visual field preservation (`MD`).
2. **Long-Term Functional Retention:** Surgical IOP reduction alone yields only transient functional gains that regress to baseline by month 6. Adding multimodal physiostimulation sustains a **+1.75 dB** net `MD` advantage at 6 months ($p < 0.01$).
3. **Phenotype Stratification:** `K-Means` clustering identifies three RGC recovery phenotypes (*High Reserve*, *Moderate Reserve*, *Early Exhaustion*), providing objective criteria (`AP1ssP` decline at stable IOP) for scheduling repeat biannual rehabilitation courses.

## Repository Structure
* `glaucoma-neurorehab-predictor.ipynb` — Full interactive Google Colab notebook containing the cohort generator, longitudinal trajectory plots, `CatBoost` regressors, `SHAP` feature attribution, `K-Means` phenotyping, and an interactive patient simulator.
