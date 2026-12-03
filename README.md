# Radar Urbano — Geospatial & Stochastic Urban Regeneration Model

> **2nd Place — ECOADE Sustainable Cities Hackathon (2026)**  
> **Interactive Prototype:** [Live Geospatial Map (GitHub Pages)](https://jneirarivas.github.io/Radar-Urbano-Spatial-Model/)

## Overview

**Radar Urbano** is a geospatial data architecture and stochastic scoring framework designed to identify and evaluate urban regeneration investment opportunities in **Santiago de Compostela, Spain**. 

The model discretizes the urban area into a uniform **$250\text{m} \times 250\text{m}$ spatial grid**, integrating distressed-asset parameters from Spanish Official State Gazette (*BOE*) auctions with spatial spillover dynamics ("domino-effect" scoring) and Monte Carlo parameter uncertainty.

---

## Methodology & Mathematical Formulation

### 1. Spatial Discretization ($250\text{m} \times 250\text{m}$ Grid)
Urban parcels, structural degradation indicators, urban amenities, and distressed property listings (*BOE* judicial and administrative auctions) are aggregated onto a standardized $250\text{m} \times 250\text{m}$ lattice. Each grid cell $i$ is assigned an intrinsic regeneration potential score $I_i \in [0, 1]$ derived from normalized physical, socio-economic, and auction-spread features.

### 2. Spatial Spillover & Domino-Effect Scoring ($\alpha$-Weighting)
Urban rehabilitation exhibits strong local externalities: upgrading a distressed asset increases the expected value and viability of adjacent properties. To model neighborhood contagion effects, the composite cell score $S_i(\alpha)$ combines intrinsic cell metrics with a weighted spatial lag over neighboring cells $\mathcal{N}(i)$:

$$S_i(\alpha) = (1 - \alpha)\, I_i + \alpha \sum_{j \in \mathcal{N}(i)} w_{ij}\, I_j$$

where:
* $I_i$ is the intrinsic baseline score of cell $i$,
* $w_{ij}$ are normalized inverse-distance weights across adjacent grid cells ($\sum_{j \in \mathcal{N}(i)} w_{ij} = 1$),
* $\alpha \in \{0.25, 0.50, 0.75\}$ is a configurable spillover sensitivity parameter representing **low**, **baseline**, and **high** spatial contagion regimes.

### 3. Stochastic Investment Evaluation
To account for execution and valuation uncertainty in distressed real estate, deterministic cell metrics are propagated through a stochastic simulation layer that perturbs:
* **Acquisition spreads:** Simulated clearing discounts relative to *BOE* appraisal benchmarks.
* **Rehabilitation CapEx variance:** Cost-overrun distributions conditioned on building typology and structural state.
* **Absorption timelines:** Stochastic holding-period horizons affecting risk-adjusted project viability.

---

## Interactive Geospatial Map

The repository exports a standalone interactive HTML map (`docs/index.html`) allowing users to:
* Toggle dynamically between spatial spillover regimes ($\alpha = 0.25$, $\alpha = 0.50$, and $\alpha = 0.75$).
* Inspect cell-level composite regeneration scores and local domino-effect contributions.
* Overlay candidate *BOE* auction opportunities across Santiago de Compostela.

---

## Repository Structure

```text
Radar-Urbano-Spatial-Model/
├── docs/                  # Standalone interactive HTML map (index.html) served via GitHub Pages
├── data/                  # Sample processed 250m x 250m grid dataset (anonymized/public features)
├── src/                   # Core Python modules (grid construction, spatial scoring, stochastic engine)
├── .gitignore
├── requirements.txt       # Python dependencies
└── README.md
