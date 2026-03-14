# MODULE 2 — DRY POWDER & ENTRY STRATEGY

**Run Condition:** Run if user has stated a "buy the dip" intent, OR liquidity is available, OR portfolio has >10% cash/liquid.

## Instructions

1. Identify available or mobilisable capital.
2. Suggest a staggered deployment plan with trigger levels proportional to the user's risk appetite:
   - **Conservative:** 3 tranches at `–3%`, `–7%`, `–12%`
   - **Moderate:** 3 tranches at `–5%`, `–10%`, `–15%`
   - **Aggressive:** 2 tranches at `–8%`, `–15%`
   - *(Override with user-specified levels if provided.)*
3. For each tranche, specify target assets and rationale aligned to the user's goals.

## Output Schema

Output the **Deployment Table** with the following format:

| Trigger Drop | Deploy Amount | % of Available Capital | Target Assets | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| [-X%] | [Amount] | [%] | [Assets] | [Brief rationale] |
