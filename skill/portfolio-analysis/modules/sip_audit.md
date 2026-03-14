# MODULE 4 — SIP / RECURRING INVESTMENT AUDIT

**Run Condition:** Run if SIP data is available.

## Instructions

1. Cross-validate each SIP against its holding's fit score from Module 3.
2. Flag misalignments: e.g., high SIP into low-fit asset; zero SIP into high-fit asset.
3. Build an optimised SIP blueprint.
   - For each SIP: **INCREASE / HOLD / REDUCE / STOP / REDIRECT / NEW** (with exact revised amount).
4. Show the step-up SIP benefit: model a 10% annual step-up on the top 2 recommended SIPs and show the incremental corpus at horizon end.
5. Project the optimised SIP corpus at three scenarios (Conservative/Base/Optimistic).
6. Show combined terminal value: existing corpus + optimised SIPs.

## Output Schema

Output the **Optimised SIP Allocation Table** and **Projection Table**.

| SIP/Asset | Current Amount | Fit Score | Action | Revised Amount | Step-up (10%) Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Asset] | [Amount] | [1-10] | [Action] | [Amount] | [Impact] |
