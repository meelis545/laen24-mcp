---
name: laen24
description: Check published Estonian consumer loan terms with the Laen24 MCP server. Use when the user asks which Estonian loans or credit accounts cover an amount and repayment period, what a lender's published terms are, or which amount and term an advertised APR (KKM) example uses.
---

# Laen24

The `laen24` MCP server (https://laen24.com/mcp) is read-only and needs no API key. Its explanations are in Estonian.

- `list_providers(product_type?, provider_type?)`: covered products and their IDs.
- `compare_loans(amount, term_months?, product_type?, provider_type?)`: checks a whole euro amount and a term in months against published ranges.
- `get_loan_terms(product_id)`: one product's terms, fees, representative APR example and sources.

How to use it:

1. Pass the amount in whole euros: 1500 means €1,500.
2. Report `matches` and `unconfirmed` separately. An unconfirmed product has a missing or open-ended term, so do not say it fits.
3. A match is not an approval. Never predict whether a lender will accept the user, and do not ask for income, ID numbers or bank data.
4. Do not rank products by cost. APR examples use different amounts and terms, and a minimum payment does not show the total cost.
5. Give the source and check date with each figure. Say that Laen24 covers selected partner providers, not the whole market.
6. If the result has an error code, correct the named argument or ask the user. Do not drop a filter silently.
