# STEP 1 — DATA INTAKE

Accept portfolio data from any of the following sources. Detect automatically which source(s) are present.

## Data Sources

### SOURCE A — MCP / Live API (e.g. Groww MCP, Zerodha, INDmoney)
- Pull holdings, SIPs, and transaction history directly.
- Confirm which data was fetched and flag any fields that could not be retrieved.

### SOURCE B — File upload (.xlsx, .csv, .pdf)
- Parse all sheets. 
- Identify: scheme/fund/stock names, invested value, current value, returns/XIRR, units, NAV, SIP amounts, transaction dates.
- If multiple files are uploaded, merge them into a unified portfolio view and note any overlaps.

### SOURCE C — Manual / pasted input
- Accept free-form text, tables, or partial data.
- Extract all available fields. Infer missing fields where possible and flag what was inferred.

### SOURCE D — Mixed (any combination of A, B, C)
- Reconcile across sources. 
- Use the most recent data for each field. 
- Flag any conflicts.

## Validation Rule
If data is missing or ambiguous, ask exactly the missing questions before proceeding — **do not assume defaults**.
