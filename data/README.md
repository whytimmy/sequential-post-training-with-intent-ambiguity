# ToolBench datasets preparation report

## A_finance (Finance)

| Metric | Value |
|--------|-------|
| Train examples | 5111 |
| Val examples | 435 |
| Test examples | 2002 |
| Unique tools | 980 |
| Avg examples per tool | 7.7 |
| Avg query length (words) | 42.3 |
| Avg tool calls per example | 2.43 |

## B_communication (Communication)

| Metric | Value |
|--------|-------|
| Train examples | 1132 |
| Val examples | 98 |
| Test examples | 431 |
| Unique tools | 203 |
| Avg examples per tool | 8.2 |
| Avg query length (words) | 40.8 |
| Avg tool calls per example | 2.15 |

## C_travel (Travel)

| Metric | Value |
|--------|-------|
| Train examples | 1712 |
| Val examples | 180 |
| Test examples | 614 |
| Unique tools | 269 |
| Avg examples per tool | 9.3 |
| Avg query length (words) | 45.9 |
| Avg tool calls per example | 2.21 |

## Disjointness

Tool schemas are category-exclusive by construction — each entry is filtered
to a single category, so cross-dataset overlap is structurally impossible.
Verified: Finance ∩ Communication = 0, Finance ∩ Travel = 0, Communication ∩ Travel = 0.

## Quality Checks

Verified on all splits across all three datasets:

- tool schemas contain `name`, `description`, and `parameters`
- `function.arguments` is valid JSON in every example
- no empty user messages or empty tool call lists
- every called tool is present in the accompanying `tools` list
- no duplicate examples across train/val/test
