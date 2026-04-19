# H-CoReNet: Phase-Amplitude Resonance and Harmonic Tuning for High-Resolution Urban Remote Sensing Segmentation

This repository will host the official PyTorch implementation of **H-CoReNet**.

> **Status:** The manuscript is currently **in preparation for submission**. To comply with the double-blind peer-review policies of top-tier remote sensing journals, the author information and the complete source code are temporarily withheld.

---

## 🛰️ Overview

H-CoReNet (Harmonic Resonance Network) is a novel frequency-domain decoupled architecture specifically designed for High-Resolution Remote Sensing (HRRS) semantic segmentation. 

Urban remote sensing imagery often suffers from complex morphologies, spectral confusion, and high-frequency edge aliasing. H-CoReNet addresses these bottlenecks by shifting from pure spatial-domain learning to a **physical frequency-domain decoupled feature pipeline**.

---

## 📝 Release Plan

Open science and reproducibility are strictly upheld. To comply with double-blind peer-review policies, the full codebase is temporarily withheld. Immediately following the conclusion of the review process, a comprehensive repository containing the complete experimental pipeline will be made publicly available. The planned release encompasses:

- [ ] **Core Architecture:** Complete source code for `H-CoReNet.py`, including the frequency-domain SFO, harmonic tuning HCU, and LDRWA modules.
- [ ] **Data Preparation:** Standardized data loading and preprocessing scripts for the Potsdam, Vaihingen, LoveDA, and UAVid benchmarks.
- [ ] **Training & Evaluation:** Fully reproducible training pipelines, validation loops, and multi-scale Test-Time Augmentation (TTA) inference scripts.
- [ ] **Pre-trained Models:** Readily deployable model weights for both ConvNeXt-Base and EfficientNet-B3 backbone configurations.
- [ ] **Environment Setup:** Detailed environment configuration guides and complete dependency lists.

