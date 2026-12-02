# Conteúdo modularizado

- Recommended allocation: [table]
- Conditional conversion range and assumptions: [lower, upper, evidence]
- New channels to test: [list]

## Phase 5: Output Format

```markdown
# Ad Campaign Analysis — [Product/Client] — [DATE]

Period: [Date range]
Total spend: $[X]
Platform(s): [Google / Meta / LinkedIn]
Primary goal: [Conversions / Revenue / Leads]

---

## Executive Summary

[3-5 sentences: Overall performance verdict, biggest win, biggest problem, top recommendation including any reallocation moves]

---

## Performance Dashboard

| Campaign | Spend | Impressions | Clicks | CTR | CPC | Conversions | CPA | ROAS | Verdict |
|----------|-------|------------|--------|-----|-----|-------------|-----|------|---------|
| [Name] | $[X] | [N] | [N] | [X%] | $[X] | [N] | $[X] | [X] | [Scale/Optimize/Pause] |

---

## Investigation Report

**Spend requiring review: $[X] ([X%] of total spend; not necessarily incremental waste)**

### Spend on zero-observed-conversion items: $[X]
[List of keywords/ads/audiences with spend but no conversions]

### Spend on high-observed-CPA items: $[X]
[List of items with CPA > 3x target]

### Proposed bounded tests
[Items to investigate, evidence, spend cap and rollback criteria; no guaranteed savings]

---

## Candidates to Test

### Top Keywords/Audiences
| Item | CPA | Conv Rate | Current Spend | Recommended Spend |
|------|-----|----------|--------------|-------------------|

### Top Ads
| Ad | CTR | Conv Rate | Observation and uncertainty |
|----|-----|----------|-------------|

---

## A/B Test Results

### [Test Name]
- Variant A: [Metric] (n=[N])
- Variant B: [Metric] (n=[N])
- Method, effect interval, p-value/alpha and stopping rule: [actual justified calculations]
- **Verdict:** [Winner / Continue / Inconclusive]

---

## Budget Reallocation

### Current vs Recommended Allocation

| Channel | Current | Recommended | Change | Why |
|---------|---------|------------|--------|-----|
| [Channel] | $[X] | $[Y] | [+/-$Z] | [1-line reason] |

**Scenario range (conditional on stated assumptions):**
- Conversions: [lower] to [upper]
- Blended CPA: $[lower] to $[upper]

### Funnel Stage Coverage
[Coverage map with gaps identified]

### New Channel Recommendations

#### [Channel Name]
- **Why test:** [Reasoning]
- **Recommended test budget:** $[X]/mo for [X weeks]
- **Success criteria:** CPA < $[X]
- **Competitors using it:** [Yes/No — who]

---

## Action Plan

### Immediate (This Week)
- [ ] **Pause:** [Specific items — keywords, ads, audiences]
- [ ] **Scale:** [Specific items — increase budget/bids]
- [ ] **Add negatives:** [Specific keywords from search terms]
- [ ] **Reallocate:** [Specific dollar shifts between channels]

### This Month
- [ ] **Test:** [New ad angles / audiences / landing pages]
- [ ] **Restructure:** [Ad groups that need splitting or merging]
- [ ] **Optimize:** [Bid strategy changes]
- [ ] **Monitor reallocation:** Track CPA shifts on scaled channels, watch for diminishing returns

### Next Month
- [ ] **Expand:** [New campaigns / channels to test]
- [ ] **Re-evaluate:** [Run this analysis again with new data, adjust allocations based on actual results]
```

Present the report inline by default. When a file is requested, create `campaign-analysis-[YYYY-MM-DD].md` in the authorized directory; preserve existing files with a new name unless replacement is authorized.

## Limitations

- Aggregate platform exports support descriptive analysis but usually cannot establish causality, incrementality, or CPA significance.
- Tracking gaps, attribution windows, view-through credit, consent loss, duplicated conversions, currency, timezone, and conversion definitions can make channels non-comparable.
- Small samples, seasonality, auction dynamics, creative fatigue, and budget saturation can invalidate historical extrapolation.
- ROAS is not profit and attributed revenue is not necessarily incremental revenue.
- Benchmarks vary by market, vertical, placement, objective, and date; never invent or silently generalize one.
- Budget recommendations are hypotheses. Validate them with bounded tests, monitoring, and rollback rules before wider changes.
- The skill cannot see platform-side experiments or customer-level outcomes unless the user supplies appropriate, privacy-safe data.

## Cost

| Component | Cost |
|-----------|------|
| Data analysis | Model or platform charges may apply |
| Statistical calculations | No mandatory external tool; provider charges may apply |

## Tools Required

- No mandatory external service; use reproducible local calculation tools for arithmetic, intervals and statistical tests
- User provides campaign data as CSV, paste, or screenshot

## Examples

- "Analyze my ad campaign performance"
- "Which ads should I pause?"
- "Where am I wasting ad budget?"
- "Is my Google Ads campaign working?"
- "Optimize my Meta Ads spend"
- "How should I allocate my ad budget?"
- "Should I spend more on Google or Meta?"
- "Reallocate my ad spend"
- "Where am I getting the best ROAS?"
- "Optimize my multi-channel ad budget"

Platform budget, bid, targeting and audience changes are proposals unless separately authorized. Report undefined ratios as unavailable when their denominator is zero; do not average channel CPA or ROAS without the corresponding weights.

Calculate pooled ratios from compatible numerators/denominators and distinguish relative lift from percentage-point differences. Keep fractional attributed conversions descriptive; they are not independent Bernoulli trials for a two-proportion test. Reach is not additive across overlapping campaigns and attributed conversions can duplicate across channels; show an undeduplicated sum only with that label. Negative-keyword, exclusion and schedule actions in tables are proposed tests subject to business constraints, not automatic fixes. Missing funnel rates make modeled CAC unavailable; rate products require coherent cohorts and nonzero denominators.
