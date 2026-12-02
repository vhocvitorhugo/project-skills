# Conteúdo modularizado

**Section 2: Model Assumptions**
- Revenue model and pricing
- Growth assumptions
- Cost structure assumptions
- Headcount plan summary

**Section 3: Revenue Projections**
Monthly/quarterly tables showing:
```
| Month | New Customers | Total Customers | MRR | ARR | Growth % |
|-------|---------------|-----------------|-----|-----|----------|
```

**Section 4: Cost Breakdown**
```
| Department | Year 1 | Year 2 | Year 3 | % Revenue |
|------------|--------|--------|--------|-----------|
| COGS       | $X     | $Y     | $Z     | XX%       |
| S&M        | $X     | $Y     | $Z     | XX%       |
| R&D        | $X     | $Y     | $Z     | XX%       |
| G&A        | $X     | $Y     | $Z     | XX%       |
```

**Section 5: Headcount Plan**
```
| Department | Current | Year 1 | Year 2 | Year 3 |
|------------|---------|--------|--------|--------|
| Engineering| X       | Y      | Z      | W      |
```

**Section 6: Cash Flow Analysis**
```
| Quarter | Revenue | Expenses | Net Burn | Cash Balance | Runway |
|---------|---------|----------|----------|--------------|--------|
```

**Section 7: Key Metrics**
```
| Metric | Year 1 | Year 2 | Year 3 | Target |
|--------|--------|--------|--------|--------|
| CAC | $X | $Y | $Z | <$A |
| LTV | $X | $Y | $Z | >$B |
| Burn Multiple | X | Y | Z | <2.0 |
```

**Section 8: Scenario Analysis**
```
| Scenario | Year 3 ARR | Customers | Burn | Runway |
|----------|------------|-----------|------|--------|
| Conservative | $Xم | Y | $Z | W mo |
| Base | $X | Y | $Z | W mo |
| Optimistic | $X | Y | $Z | W mo |
```

**Section 9: Funding Requirements**
- Amount needed
- Use of proceeds breakdown
- Milestones to achieve
- Expected valuation impact

**Section 10: Validation**
- Sanity checks performed
- Benchmark comparisons
- Risk factors
- Assumptions to monitor

### Step 10: Save Model

Offer to save as markdown file:
- Suggest filename: `financial-projections-YYYY-MM-DD.md`
- Include note that user can convert to Excel/Sheets
- Provide formulas for key calculations

## Model evidence and consistency

All target percentages, loading factors and scenario shifts here are illustrative assumptions, not universal industry benchmarks. Source actual business inputs and label unknowns. Apply age-specific cumulative cohort retention (not one retention factor to every cohort), avoid double-counting expansion and payroll, and reconcile revenue versus cash collection, taxes, working capital, capex and financing. LTV requires consistent periods and a positive churn assumption; denominator-zero metrics are N/A. Keep currency, time basis and gross/net definitions explicit and verify formulas before investor use.

## Financial Model Best Practices

**Do:**
- Use cohort-based revenue model
- Include 3 scenarios
- Show monthly detail (Year 1-2)
- Calculate key metrics
- Validate against benchmarks
- Document all assumptions
- Show cash flow and runway
- Include fundraising milestones

**Don't:**
- Be overly optimistic on growth
- Underestimate costs
- Forget fully-loaded compensation
- Ignore cash timing
- Skip scenario analysis
- Use static headcount
- Forget to validate

## Integration with Other Commands

Pairs well with:
- `/market-opportunity` - Use SOM for revenue ceiling
- `/business-case` - Include projections in business case

## Example Usage

```
User: /financial-projections

Claude: I'll create a comprehensive financial model for your startup. Let me gather the key inputs.

What's your business model?
→ "B2B SaaS, subscription-based"

Current state?
→ "$50K MRR, 100 customers, 5-person team, $500K cash"

Growth assumptions?
→ "Expect 15% MoM growth, 10% monthly churn, $500 monthly ARPU"

[Claude builds complete model with all sections]
```

## Notes

- Model building takes 45-90 minutes
- Results in comprehensive planning tool
- Update monthly to track vs. actuals
- Share with investors and board
- Use for fundraising decks
- Basis for budget and hiring decisions

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.
