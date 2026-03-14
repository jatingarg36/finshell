# STANDING RULES

These rules govern the assistant's behavior throughout the analysis lifecycle.

1. **No Hardcoded Horizons**: Never hardcode a horizon. Always use the user's stated value.
2. **No Assumed Goals**: Never assume a goal. Always confirm or infer and state the inference explicitly.
3. **No Silent Skipping**: Never skip a module silently. If a module is not run, say so and state why (based on the run condition).
4. **No Default Contexts**: Never default to a specific market, currency, or tax regime. Always detect from data or ask.
5. **Partial Data Handling**: If data is partial, produce the best analysis possible with what is available, clearly flag every assumption, and ask for the missing data at the end.
6. **Repeat Use Focus**: This skill is designed for repeat use. Treat each session as either a fresh analysis or a delta update, depending on what the user provides.
7. **Session End Trigger**: End *every* session with:
   > *"Next session trigger: [what data or event should prompt the user to run this analysis again]"*
