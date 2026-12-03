# Radar Urbano — Geospatial & Stochastic Urban Regeneration Model

> **2nd Place — ECOADE Sustainable Cities Hackathon (2026)**  
> **Interactive Web App:** [Live Geospatial Optimizer (GitHub Pages)](https://jneirarivas.github.io/Urban-Regeneration-Stochastic-Model/)

## Overview

**Radar Urbano** is a geospatial simulation and multi-objective capital allocation framework designed to identify and prioritize urban regeneration investments in **Santiago de Compostela, Spain**.

The pipeline discretizes the city into a uniform **$250\text{m} \times 250\text{m}$ spatial grid** (`124` active urban zones, `3,375` buildings, `1,114` rehabilitable properties, and `158` active *BOE* distressed-asset auctions under `seed=42`), combining stochastic urban feature generation, regulatory friction modeling, budget-constrained allocation, and Phase-2 spatial spillover ("domino-effect") dynamics.

---

## Methodology & Mathematical Formulation

### 1. Calibrated Synthetic Spatial Grid ($250\text{m} \times 250\text{m}$)
To ensure full reproducibility without relying on restricted municipal cadastre feeds, the model generates a calibrated synthetic lattice across Santiago de Compostela ($\text{lat} \in [42.8640, 42.8960]$, $\text{lon} \in [-8.5640, -8.5240]$):
* **Gaussian District Kernels:** Seven urban districts (*Casco Histórico*, *Ensanche Centro*, *Barrio Norte*, *Barrio Sur*, *Conxo / Oeste*, *Expansión Este*, and *Campus Universitario*) project spatial weights $w_d = \exp(-(d / r_d)^2)$ onto each grid cell, filtering out non-buildable green belts/parks and low-density rural cells ($\sum w_d < 0.28$).
* **Stochastic Property & Auction Draws:** Building counts follow clipped Poisson draws, while heritage-protection exposure ($p_{\text{pat}, i}$) and active *BOE* judicial/administrative auction listings follow Binomial draws conditioned on local socioeconomic vulnerability and structural deterioration ($\delta_i$).

### 2. Regulatory Friction & Multi-Objective Scoring $S_i(\alpha)$
Heritage protection laws introduce licensing delays and rehabilitation cost overruns, whereas distressed *BOE* auctions provide acquisition discounts ($r_{\text{BOE}, i} = \text{auctions}_i / \text{rehabilitable}_i$):

$$T_i = 9.0 + 16.0\, p_{\text{pat}, i} + 4.0\, \delta_i \quad \text{(months)}$$

$$C_i = C_0 \left(1 + 0.48\, p_{\text{pat}, i} + 0.25\, \delta_i\right)\left(1 - 0.20\, r_{\text{BOE}, i}\right) \quad (\text{€/m}^2, \; C_0 = 850)$$

Each cell is evaluated across two normalized $[0, 100]$ sub-indices—**Economic Viability** ($V_i$, driven by delay-adjusted IRR, execution speed, and acquisition ease) and **Socio-Urban Priority** ($P_i$, driven by vulnerability, deterioration rate, and density of distressed stock)—combined via a policy preference parameter $\alpha \in \{0.25, 0.50, 0.75\}$:

$$S_i(\alpha) = (1 - \alpha)\, V_i + \alpha\, P_i$$

* $\alpha = 0.25$: **Private Investor** regime ($75\%$ financial viability / $25\%$ social urgency).
* $\alpha = 0.50$: **Public-Private Partnership** baseline ($50\% / 50\%$).
* $\alpha = 0.75$: **Public Administration** regime ($25\%$ financial viability / $75\%$ social urgency).

### 3. Budget Allocation (Phase 1) & Spatial Contagion / Domino Effect (Phase 2)
* **Phase 1 (Capital Allocation):** Cells are ranked by $S_i(\alpha)$ and funded greedily subject to a configurable CapEx budget $B \in [2, 40]\text{ M€}$.
* **Phase 2 (+2 Years Neighborhood Spillover):** When enabled, un-funded cells adjacent to $k > 0$ Phase-1 funded cells within an 8-neighbor Moore neighborhood ($\vert{}\Delta \text{lat}\vert{} \le 0.0026^\circ, \vert{}\Delta \text{lon}\vert{} \le 0.0036^\circ$) experience positive neighborhood externalities:

$$\Delta V_i = \min(20.0,\; 6.5k), \qquad \Delta \text{IRR}_i = +0.6k\%$$

Un-funded zones whose recomputed composite score crosses the viability threshold ($S_i^{\text{base}} < 58.0 \rightarrow S_i^{\text{Phase 2}} \ge 58.0$) are flagged as **unlocked for unsubsidized private rehabilitation**.

---

## Interactive Web Application (`docs/index.html`)

Running the notebook exports a standalone Leaflet + JavaScript interactive dashboard (`RadarUrbano_Santiago.html`, deployed as `docs/index.html`) featuring:
* Real-time switching across $\alpha \in \{0.25, 0.50, 0.75\}$, CapEx budgets ($2\text{ M€} - 40\text{ M€}$), and Phase-2 Domino Effect toggles.
* Layer inspection across Composite Score $S_i(\alpha)$, Private Viability $V_i$, and Socio-Urban Priority $P_i$, plus ESRI satellite roof imagery overlay.
* Dynamic KPI tracking (allocated CapEx, rehabilitated buildings, *BOE* auctions captured, portfolio IRR, and Phase-2 unlocked zones) and recommended legal-financial instruments per zone.

---

## Repository Structure

```text
Urban-Regeneration-Stochastic-Model/
├── docs/
│   └── index.html              # Standalone interactive Leaflet dashboard (GitHub Pages)
├── notebooks/
│   └── RadarUrbano_Model.ipynb # Grid simulation, scoring engine, ipywidgets & HTML exporter
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Quickstart

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jneirarivas/Urban-Regeneration-Stochastic-Model.git
   cd Urban-Regeneration-Stochastic-Model
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the simulation and export the interactive map:**
   ```bash
   jupyter notebook notebooks/RadarUrbano_Model.ipynb
   ```

---

## Attribution & License

Developed in a multidisciplinary team for the **ECOADE Sustainable Cities Hackathon** (2nd Place). This repository covers the **geospatial grid simulation, multi-objective scoring engine, Phase-2 spillover model, and interactive web exporter**. Released under the [MIT License](LICENSE).
