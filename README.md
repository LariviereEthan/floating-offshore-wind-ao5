# gemini-code-1797968027897

# 540 MW Floating Offshore Wind Farm — Multi-Physics & Techno-Economic Pipeline (AO5 Groix & Belle-Île)

Open, reproducible Python workflow coupling **10-year ERA5 metocean reanalysis**, **OpenFAST** aero-hydro-servo-elastic surrogate curves, **FLORIS v4.6** farm-level wake modeling, and an **NREL 2024 / French CfD bankable financial model** for a 540 MW floating offshore wind farm (36 × IEA 15 MW RWT on UMaine VolturnUS-S semi-submersible platforms) at the French AO5 commercial tender site in the Bay of Biscay.

## Methodology & Pipeline Architecture

1. **10-Year ERA5 Metocean & $V^3$ Risk Quantification (2014–2023, 87,648 h):**
    - Automated monthly retrieval (`cdsapi`, `xarray`) of 100 m wind vectors and wave parameters ($H_s$, $T_p$, mean wave direction), extrapolated to 150 m hub height ($\alpha = 0.10$ neutral marine boundary layer).
    - Two-parameter Weibull characterization ($k = 2.08$, $c = 10.65\text{ m/s}$, mean wind speed $9.43\text{ m/s}$), circular wind-wave directional misalignment statistics (median offset: $35.8^\circ$, mean: $50.9^\circ$), and cubic wind-power inter-annual variability ($\sigma_{\text{energy}} = 10.06\%$ vs. $\sigma_V = 3.78\%$) for P50/P90 exceedance estimation.
2. **OpenFAST Floating Turbine Surrogate & Platform Dynamics:**
    - Integration of coupled aero-hydro-servo-elastic lookup tables across four representative sea states ($H_s \in \{0.5, 1.5, 3.0, 5.0\}\text{ m}$) and wind speeds $[3, 25]\text{ m/s}$.
    - Quantification of wave-induced power curve shifts (convex below-rated Jensen gain yielding a $+0.06\%$ net single-turbine hydrodynamic effect) and 6-DOF platform displacements (peak rotor thrust of $1.90\text{ MN}$ and $4.1^\circ$ quasi-static pitch at $10\text{ m/s}$).
3. **FLORIS v4.6 GCH Farm Wake & Platform-Tilt Modeling:**
    - Injection of site-weighted hybrid $(P, C_t)$ profiles and aerodynamic platform-tilt thrust correction ($C_{t,\text{eff}}(V) = C_t(V) \cos \theta_{\text{tilt}}(V)$) into NREL’s Gauss-Curl Hybrid (GCH) steady-state wake solver.
    - Evaluation across a $6 \times 6$ cardinal grid ($7D = 1,680\text{ m}$ spacing), capturing diagonal wake bypass under prevailing $250^\circ$ Atlantic westerlies ($\approx 95\%$ energy availability factor).
4. **Bankable Techno-Economic Assessment (NREL 2024 & French CfD, 2025 EUR):**
    - Bathymetric CapEx scaling from NREL’s 739 m deep-water floating reference to the 200 m study depth ($5,656\text{ EUR/kW}$, $-23\%$ unit CapEx reduction) and dynamic WOMBAT-based OpEx ($104.5\text{ EUR/kW/yr}$ base + $\times 2.5$ tow-to-port major overhauls in Years 10 and 20).
    - 25-year Discounted Cash Flow (DCF) model under a partially inflation-indexed French Contract for Difference ($115\text{ EUR/MWh}$ base strike price, 40% indexation), cross-checked against the NREL Fixed Charge Rate (FCR) method and stress-tested via P90 downside and Tornado sensitivity analyses.

## Summary of Key Indicators

| Domain | Metric | Value |
| --- | --- | --- |
| **Metocean (150 m)** | Weibull Parameters ($k$ / $c$) | $2.08$ / $10.65\text{ m/s}$ (mean $9.43\text{ m/s}$) |
| **Resource Risk** | Cubic Inter-Annual Energy Variability ($\sigma_{\text{energy}}$) | $10.06\%$ |
| **Farm Yield** | Net Farm AEP (P50 / P90, $\eta_A = 0.95$) | $\approx 2.46\text{–}2.47$ / $2.15\text{ TWh/yr}$ (~52% net CF) |
| **Capital Cost** | Depth-Adjusted CapEx (540 MW, 200 m) | $5,656\text{ EUR/kW}$ ($3.05\text{ G€}$) |
| **LCOE (2025 EUR)** | P50 (DCF / NREL FCR) & P90 Downside | $\approx 105\text{–}107\text{ EUR/MWh}$ (P50) / $\approx 121\text{ EUR/MWh}$ (P90) |
| **Project Returns** | Financial Viability ($4.01\%$ real WACC, CfD $115\text{ €/MWh}$) | NPV $\approx 850\text{ M€}$ | IRR $\approx 6.4\%$ | 13-yr payback |

## Known Modeling Boundaries

- **Sea-State Discretization & Collinear Forcing:** OpenFAST curves sample four discrete $H_s$ states under collinear wind-wave propagation ($0^\circ$). While second-order for annual energy yield ($<1\%$ AEP sensitivity), full $H_s\text{–}T_p$ scatter reduction and cross-swell misalignment ($35.8^\circ$ site median) remain necessary for mooring and structural fatigue design.
- **Steady-State Wake & Empirical Fatigue Proxy:** FLORIS resolves time-averaged wake deficits with static tilt-adjusted $C_t$ rather than dynamic wave-induced wake meandering; downstream wake-induced fatigue is represented economically through the Year 10 and Year 20 OpEx overhaul multipliers rather than closed-loop Damage Equivalent Load (DEL) iterations.
- **Neutral Atmospheric Stability:** Vertical extrapolation uses a fixed Hellman exponent ($\alpha = 0.10$) without Monin-Obukhov stability stratification.

## Repository Structure

- `notebooks/ao5_floating_wind_pipeline.ipynb` — Complete Python workflow with rendered plots, wake maps, and financial tables.
- `data/Raw_Metocean_Data_150m.csv` — Consolidated 10-year hourly ERA5 wind and wave time series extrapolated to 150 m.
- `data/Ferme_Courbes_Puissance_Hydro.csv` — OpenFAST wave-conditioned power, thrust ($C_t$), and 6-DOF platform motion lookup table.
- `requirements.txt` — Python package dependencies.

## Reproducing the Analysis

Clone the repository, install dependencies, and run the Jupyter notebook:

```bash
git clone [https://github.com/](https://github.com/)LariviereEthan/floating-offshore-wind-ao5.git
cd floating-offshore-wind-ao5
pip install -r requirements.txt
jupyter notebook notebooks/ao5_floating_wind_pipeline.ipynb
```

Pre-consolidated ERA5 data is included in `data/` for immediate execution. Re-running raw NetCDF ingestion from scratch requires Copernicus Climate Data Store credentials configured in `~/.cdsapirc` or via the `CDSAPI_KEY` environment variable.

## Author & Context

Developed by **Ethan Larivière** within the *Project in Marine Renewable Energies* (MEGE Master, Instituto Superior Técnico — Universidade de Lisboa, 2025/2026).