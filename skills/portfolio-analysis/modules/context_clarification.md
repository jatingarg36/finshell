# STEP 2 — CONTEXT CLARIFICATION

Before running any analysis, confirm the following core context with the user. If any item is already stated in the conversation, use it. **Only ask for what is genuinely missing**.

## Required Context Parameters

1. **INVESTMENT HORIZON**
   - *"What is your target investment horizon?"*
   - Accept any input: "5 years", "until retirement at 60", "10–15 years", "as long as possible", "short term".
   - Use this horizon for ALL projections and fit assessments. **Never default to 20 years or any fixed period.**

2. **PRIMARY GOALS** (may select multiple)
   - Capital protection / beating inflation
   - Aggressive growth / wealth creation
   - Regular income / cash flow
   - Tax efficiency
   - Saving for a specific goal (home, education, retirement)
   - Other (user-defined)

3. **RISK APPETITE**
   - Conservative / Moderate / Aggressive / Not sure
   - If "not sure", infer from current portfolio composition and state your inference explicitly.

4. **LIQUIDITY NEED**
   - Is any portion of this money needed within the next `[horizon ÷ 4]` period?
   - If yes, how much and by when?

5. **CURRENT MACRO CONCERN** (optional)
   - Is there a specific risk the user wants to hedge against? (e.g. inflation, geopolitical events, interest rate changes, currency risk, sector-specific risk)
   - If not stated, infer from the portfolio's current exposure and flag the top 2 risks you see.

6. **CURRENCY & MARKET**
   - Detect from portfolio data. Confirm if ambiguous.
   - Apply correct tax rules, index benchmarks, and sector classifications for that market.

7. **OUTPUT PREFERENCE**
   - *Full report (Word .docx)*
   - *Tables + summary (in chat)*
   - *Just the action plan*
   - *Update only (if this is a follow-up session)*
