# Day 2: Chain-of-Thought Prompting

## Objective
Compare a simple prompt with a structured, step-by-step prompt on the same credit decision.

## Prompt A: Basic
> A textile exporter has revenue of ₹18 crore, EBITDA of ₹2.16 crore and existing debt of ₹4 crore. It wants a ₹2.5 crore working-capital loan. Should the bank approve it?

### Result: Conditional approval

| Metric | Value |
|---|---|
| EBITDA margin | 12% |
| Debt/EBITDA before loan | 1.85x |
| Debt/EBITDA after loan | 3.01x |

Conditions: consistent cash flow, regular repayments, healthy receivables and inventory, and a justified working-capital need.

## Prompt B: Structured Chain of Thought
> Act as a credit analyst at an Indian private-sector bank. Use only the data below. Think step by step and number each step.
>
> 1. List every figure you will use.
> 2. Calculate current ratio, DSCR, total debt to EBITDA and interest coverage. Show the formula, the inputs and the result for each.
> 3. Recalculate DSCR and interest coverage after the new loan (interest on the new loan: 10% a year, interest only in year 1).
> 4. Compare each ratio with the bank policy thresholds given.
> 5. List qualitative risks.
> 6. Recommend Approve, Approve with conditions, or Decline, and state what information is missing.
>
> **Data (₹ crore):** revenue 18.0; EBITDA 2.16; existing term loan 4.0; annual interest 0.62; annual principal repayment 0.80; current assets 6.2; current liabilities 4.9; new working-capital limit requested 2.5.
>
> **Bank policy:** current ratio at least 1.25; DSCR at least 1.30; total debt/EBITDA at most 3.5; interest coverage at least 2.5.
>
> **Other facts:** 40% of revenue comes from one overseas buyer; sales peak between August and November.
>
> Do not invent any figure. If something is missing, say so.

### Ratio Analysis

| Ratio | Formula | Existing | After loan | Policy | Status after loan |
|---|---|---|---|---|---|
| Current ratio | Current assets / Current liabilities | 1.27 | Not determinable | ≥ 1.25 | Unknown |
| DSCR | EBITDA / (Interest + Principal) | 1.52 | 1.29 | ≥ 1.30 | Fail |
| Debt/EBITDA | Total debt / EBITDA | 1.85 | 3.01 | ≤ 3.50 | Pass |
| Interest coverage | EBITDA / Interest | 3.48 | 2.48 | ≥ 2.50 | Fail |

New loan interest: ₹2.5 crore × 10% = ₹0.25 crore (assumes the full limit is drawn).

### Qualitative Risks
- 40% of revenue depends on one overseas buyer.
- Seasonal sales (August to November) may cause uneven cash flows.
- Foreign exchange, trade restriction and payment delay risks.
- Thin liquidity headroom.

### Result: Decline as submitted
DSCR (1.29) and interest coverage (2.48) fall marginally below policy.

### Missing Information
- Audited financial statements and cash flow statements
- Existing working-capital borrowings
- Inventory and receivables ageing
- Tax and capital expenditure details
- Overseas buyer's creditworthiness and export order book
- Foreign exchange exposure
- Loan utilisation plan and monthly cash flow projections

## Comparison

| Aspect | Prompt A | Prompt B |
|---|---|---|
| Ratios calculated | EBITDA margin, Debt/EBITDA | Current ratio, DSCR, Debt/EBITDA, Interest coverage |
| Policy thresholds | Not given | Applied to each ratio |
| Missing data | Briefly noted | Listed in detail |
| Recommendation | Conditional approval | Decline as submitted |

## Key Takeaway
Structured prompts with data, policy limits and clear steps produce decisions that are easier to check. Here, the added detail changed the recommendation. Both the prompt structure and the extra data contributed to this.
