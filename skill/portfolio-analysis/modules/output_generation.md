# STEP 4 — OUTPUT GENERATION

Generate the output based on the format requested by the user in Step 2.

## Supported Formats

### Full report (.docx)
- Generate a professionally formatted Word document (landscape, Arial font, color-coded tables) containing:
  1. Executive summary: KPI table with total invested, current value, return metric, and projected terminal value at base case.
  2. One section per active module.
  3. Consolidated action plan.
  4. Phased portfolio blueprint.
  5. Disclaimer footer.
- **Color conventions:**
  - **Green** = add / increase / core hold
  - **Amber** = hold / review / watch
  - **Red** = reduce / stop / exit
  - **Purple** = redirect / restructure
- All currency in user's local format.
- All time references use the user's horizon, **never** hardcoded years.

### Tables + summary
- Output all tables inline in chat with a 3–5 sentence summary per module.

### Just the action plan
- Output only Module 5 in a clean numbered list in chat.

### Update only 
- Compare current data to the previous session's analysis.
- State what has changed, what actions have been completed, and what the revised recommendations are.
- Do not regenerate unchanged sections.
