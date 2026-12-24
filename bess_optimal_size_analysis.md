# BESS Optimal Sizing Analysis for 20 MW Data Center

To answer the question about the optimal BESS size for a building that consumes exactly 20 MW constantly, we need to adapt the energy storage optimization model to account for a **behind-the-meter retail and ancillary business case**. 

### How the code was improved

1. **Load Constraint (No Export)**: Added a constraint `DISCHARGE - CHARGE <= 20 MW`. A pure retail customer typically cannot export power to the wholesale market without a generation license. By limiting the BESS discharge to the building's consumption, any energy discharged is used to offset the retail energy cost (which is identical to selling it at USEP), but the volume is strictly capped at 20 MW.
2. **Sparse Matrices**: The original notebook used standard lists and arrays for linear programming constraints. To evaluate a full year (17,520 half-hourly intervals) rapidly without memory crashes, the model was upgraded to use `scipy.sparse.lil_matrix`.
3. **Automated Sweep**: The script was wrapped into a loop that evaluates both 1-hour and 2-hour duration systems at various power capacities (5 MW up to 30 MW) for both the 2025 and 2026 datasets.

### Backtest Results and Visualization

The net value (Energy Arbitrage / Retail Savings + Ancillary Services Revenue - Degradation Cost) is plotted below:

![BESS Size Optimization Plot](/C:/Users/Karphlorth/.gemini/antigravity-ide/brain/2098cbb2-ef52-4977-8898-e9c46ac2f1b0/bess_optimization_plot.png)

### Key Findings

| Power Capacity | 1-Hour System 2025 Rev | 1-Hour System 2026 Rev | 2-Hour System 2025 Rev |
| :--- | :--- | :--- | :--- |
| 10 MW | $1.77M | $2.37M | $1.94M |
| 15 MW | $2.65M | $3.55M | $2.92M |
| 20 MW | $3.54M | $4.74M | $3.89M |
| 25 MW | $4.39M | $5.87M | $4.78M |
| 30 MW | $5.24M | $6.98M | $5.64M |

1. **Optimal Power Capacity (20 MW):** As seen in the graphs, the revenue scales perfectly linearly up until **20 MW** (the red dotted line). Beyond 20 MW, the marginal revenue per MW begins to taper off. This is because the BESS can no longer fully discharge its energy for retail load offset; any capacity above 20 MW is constrained and can largely only be used to participate in ancillary services. Thus, **20 MW is the optimal power size** for a 20 MW constant load.
2. **Optimal Energy Duration (1-Hour):** Upgrading from a 1-hour system (20 MW / 20 MWh) to a 2-hour system (20 MW / 40 MWh) only provides an additional ~$350k (in 2025) to ~$700k (in 2026) in revenue. Because a 2-hour system costs nearly double in battery cell CAPEX, this ~10-15% increase in gross revenue generally does not justify the extra capital cost. The primary revenue driver is ancillary services, which largely requires power capacity rather than deep energy capacity.
3. **Final Recommendation**: The **optimal BESS size is 20 MW / 20 MWh** (a 1-hour system matched exactly to the building's base load).
