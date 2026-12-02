# SPECTRA — Unsupervised E-Waste Visual Sorting

**🥈 2nd Place (National), Big Data Challenge — Satria Data 2026**
**Live demo:** https://huggingface.co/spaces/aryaharis0406/SPECTRA

SPECTRA (*Sistem Pemilahan E-waste Cerdas Terintegrasi*) turns the photos that drop-box staff already take at every e-waste handover into structured data: item type, hazard level (B3), and a recommended handling pathway. **No labeled data is used to build the clusters.**

---

## Problem

- Indonesia's e-waste is projected to grow from **2.1 Mt (2023) to 4.4 Mt (2030)**, and only **17.4%** is handled by the formal recycling system.
- There is no official e-waste classification guide and no labeled dataset, so first-mile sorting at drop boxes is manual and inconsistent.
- Hazardous items (CRT TVs, lithium batteries) are mixed with high-value items (phones, laptops, PCBs).

## Approach

```mermaid
flowchart LR
    A[Handover photo] --> B[pHash dedup<br/>Hamming ≤ 5]
    B --> C[Background removal<br/>IS-Net / rembg]
    C --> D[Squash resize<br/>+ flip averaging]
    D --> E[PE-Core-L Pooled<br/>frozen encoder]
    E --> F[L2 → PCA 128 → L2]
    F --> G[K-Means, k = 14]
    G --> H{Quality gate}
    H -- pile / blurry / crushed --> R[Ask staff to retake]
    H -- ok --> I{OOD gate<br/>distance to centroid}
    I -- unknown item --> M[Manual check]
    I -- known --> J[Handling pathway<br/>+ dashboard]
```

1. **Pre-processing:** 3,961 images, 328 near-duplicates removed with pHash, backgrounds removed with IS-Net (3,127 clean, 506 fallback to the original image).
2. **Representation:** three frozen vision encoders compared (PE-Core-L, DINOv3-L, SigLIP2-SO400M) with different pooling strategies, all projected to PCA-128.
3. **Clustering:** K-Means (k-means++, 10 inits, seed 42).
4. **Validation:** bootstrap stability (ARI), consensus clustering (PAC) against a column-shuffled null baseline, comparison with agglomerative clustering, and an Out-of-Distribution test on 246 external images.
5. **Sub-cluster audit:** splits inside a cluster are kept only if they are stable (ARI ≥ 0.6) **and** change the handling decision (B3 risk or economic value).

## Results

**Backbone selection** (stability measured at the same k = 12 for all backbones)

| Backbone | Best silhouette | Best k | Stability (ARI) |
|---|---:|---:|---:|
| **PE-Core-L (Pooled)** | 0.314 | 14 | **0.811** |
| PE-Core-L (CLS) | 0.280 | 10 | 0.665 |
| PE-Core-L (Mean-Patch) | 0.229 | 10 | 0.749 |
| DINOv3-L (Pooled) | **0.370** | 16 | 0.758 |
| DINOv3-L (CLS) | 0.336 | 16 | 0.743 |
| SigLIP2-SO400M (Pooled) | 0.270 | 14 | 0.778 |

DINOv3 has the cleanest boundaries, but PE-Core-L was chosen because a sorting system needs clusters that stay the same as new data arrives.

**Algorithm comparison** (k = 14)

| Method | Stability (ARI) ↑ | PAC ↓ | NMI ↑ | Consensus ↑ |
|---|---:|---:|---:|---:|
| **K-Means** | **0.950** | **0.100** | **0.835** | **0.815** |
| Agglomerative (ward) | 0.775 | 0.119 | 0.811 | 0.764 |
| Agglomerative (average) | 0.864 | 0.268 | 0.769 | 0.666 |
| Agglomerative (complete) | 0.650 | 0.182 | 0.755 | 0.647 |

**Out-of-Distribution gate:** AUC **0.828**, blocking **80.2%** of unseen items (fans, bulbs, routers, rice cookers, etc.).

## From clusters to operations

The 14 clusters are 11 item types plus 3 image-condition clusters (pile, blurry, crushed). The condition clusters act as a quality gate.

| Pathway | Clusters |
|---|---|
| ⚠️ **B3 hazardous handling** | Television (lead-glass CRT), Battery |
| 🔧 **Function test → refurbish** | Laptop & PC, Mobile phone |
| 💰 **High-value recycling** | PCB & motherboard, Printer |
| ♻️ **Bulk recycling** | Washing machine, Microwave, Mouse, Radio & player |
| 📷 **Retake photo** | Pile, Blurry, Crushed |

Sub-cluster audit adds finer decisions inside one cluster:
- **Phone:** intact screen (refurbish) vs. cracked screen (parts recovery)
- **TV:** CRT (lead, B3) vs. flat panel
- **Printer:** toner (inhalation risk) vs. inkjet (skin contact)
- **Battery:** lead-acid, cylindrical cell, phone Li-ion, laptop Li-ion

## Dashboard

The [Hugging Face demo](https://huggingface.co/spaces/aryaharis0406/SPECTRA) takes a photo or an item name and returns the category, sub-type, risk level, and handling pathway.

## Data

- Main set: 3,961 images from the BDC 2026 preliminary round (Electronic category)
- OOD set: 246 openly licensed images from Openverse and Open Images V7 (207 unseen items, 39 known-item controls), checked for overlap with the main set

## Team

- Arya Haris Prasetio Siahaan
- Ginsa Kurnia Putri
- Wong Ryan Sebastian

## Citation

Paper: *SPECTRA: Penemuan Struktur Visual E-Waste Berbasis PE-Core-L (Pooled) dan Unsupervised Clustering*, Big Data Challenge, Satria Data 2026.
