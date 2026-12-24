# Grid-Level BESS Hedging Analysis Results

As you correctly identified, removing the behind-the-meter export constraint profoundly changes the economics of the BESS. Below are the results of the newly simulated capacity sweep.

![BESS Hedging Optimization Plot](/C:/Users/Karphlorth/.gemini/antigravity-ide/brain/f9950e16-9f0d-40ff-b734-a7446c0c520c/bess_hedging_sweep.png)

### 1. The Myth of the "20 MW Optimal Size" is Busted
In the previous behind-the-meter model, revenue tapered off beyond 20 MW because the system physically couldn't discharge more energy than the data center consumed. 

Now that the BESS is a grid-level asset, **revenue scales perfectly linearly regardless of size.** A 30 MW system generates exactly 50% more revenue than a 20 MW system. The 20 MW data center load is simply a financial threshold, not a physical barrier.

### 2. Optimal Investment (ROI) vs. Maximum Revenue
To distinguish between absolute revenue and capital efficiency, the script now incorporates CAPEX (Assumed at `$300k/MW` and `$250k/MWh`). 

*   **1-Hour Systems** yield a constant ROI of **~125.6%** across all sizes (10 MW to 30 MW).
*   **2-Hour Systems** yield a constant ROI of **~108.7%** across all sizes.

Because the BESS operates independently in a linear wholesale market (assuming price-taker status), there are no diminishing returns on capital. **The 1-hour system is definitively the optimal investment structure**, as adding a second hour of energy capacity heavily inflates CAPEX but fails to generate proportional ancillary revenue.

### 3. Sizing for Hedge Coverage
Since ROI is constant for any 1-hour BESS size, the "optimal" MW capacity is dictated entirely by how much of the data center's energy bill you wish to offset (Hedge Coverage), constrained by your available capital:

| Power (1-Hour) | Duration | CAPEX ($M) | ROI (%) | Hedge Coverage (%) |
| :--- | :--- | :--- | :--- | :--- |
| 10 MW | 1-Hour | $5.5 M | 125.6% | 11.8% |
| 15 MW | 1-Hour | $8.25 M | 125.6% | 17.7% |
| 20 MW | 1-Hour | $11.0 M | 125.6% | 23.6% |
| 25 MW | 1-Hour | $13.75 M | 125.6% | 29.5% |
| 30 MW | 1-Hour | $16.5 M | 125.6% | 35.4% |

*(Note: Hedge Coverage = Annualized BESS Net Revenue / Annualized Data Center 20MW Electricity Cost)*

### Final Conclusion
For a grid-level financial hedge:
1.  **Optimal Energy Capacity:** 1-Hour duration.
2.  **Optimal Power Capacity:** There is no mathematically "optimal" cap under price-taker assumptions. You should size the MW capacity purely based on your CAPEX budget and your target hedge coverage ratio. (For example, to achieve a 100% hedge in this specific 3-month pricing environment, you would theoretically need an ~85 MW / 85 MWh system).
