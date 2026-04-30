# ToolBench datasets preparation report

## A_finance (Finance)

| Metric | Value |
|--------|-------|
| Train examples (win=True) | 2599 |
| Val examples (win=True) | 222 |
| Test examples (win=True) | 1007 |
| Rejected examples (win=False) | 1979 |
| Unique tools | 980 |
| Avg examples per tool | 3.9 |
| Avg query length (words) | 42.6 |
| Avg tool calls per example | 2.51 |

## B_communication (Communication)

| Metric | Value |
|--------|-------|
| Train examples (win=True) | 311 |
| Val examples (win=True) | 29 |
| Test examples (win=True) | 127 |
| Rejected examples (win=False) | 757 |
| Unique tools | 203 |
| Avg examples per tool | 2.3 |
| Avg query length (words) | 40.9 |
| Avg tool calls per example | 2.28 |

## C_travel (Travel)

| Metric | Value |
|--------|-------|
| Train examples (win=True) | 662 |
| Val examples (win=True) | 77 |
| Test examples (win=True) | 254 |
| Rejected examples (win=False) | 956 |
| Unique tools | 269 |
| Avg examples per tool | 3.7 |
| Avg query length (words) | 45.5 |
| Avg tool calls per example | 2.29 |

## Files

Each dataset folder contains:
- `train.jsonl` / `val.jsonl` / `test.jsonl` — win=True examples, OpenAI function-call format, stratified 70/10/20 split by first tool
- `rejected.jsonl` — win=False examples, same format, no split

## Disjointness

Finance, Communication, and Travel categories are tool-exclusive — each record is filtered to a single category across all APIs in api_list.

## Quality Checks (win=True splits)

- tool schemas contain `name`, `description`, `parameters`
- `function.arguments` is valid JSON in every example
- no empty user messages or empty tool_calls lists
- every called tool is present in `tools`
- no duplicate examples across train/val/test
