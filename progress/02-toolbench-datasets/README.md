# Task 02 — ToolBench Datasets A, B, and C Preparation

## Goal

Extract and prepare three ToolBench categories (Finance, Communication, Travel) as datasets A, B, and C for sequential fine-tuning experiments. Each dataset must have non-overlapping tool schemas, be formatted in OpenAI function-call format, and be split into train/validation/test sets.

---

## Deliverables

1. **Three formatted datasets** (A, B, C) in `data/` directory
2. **Disjointness verification report** confirming zero tool schema overlap
3. **Dataset statistics** (size, tool count, example complexity) in `data/README.md`
4. **Splits** saved as `data/{A,B,C}/{train,val,test}.jsonl`

---

## Step-by-Step Plan

### Step 1: Download and Extract ToolBench Dataset

ToolBench is hosted on Google Drive (not HuggingFace). Download and extract:

1. Download `data.zip` from [Google Drive](https://drive.google.com/drive/folders/1TysbSWYpP8EioFu9xPJtpbJZMLLmwAmL?usp=drive_link)
2. Extract to a local directory (e.g., `data/raw/ToolBench/`)
3. Verify the following structure after extraction:

```
data/
├── toolenv/
│   └── tools/          # Tool schema definitions grouped by collection
├── instruction/
│   ├── G1_query.json   # Single-tool queries
│   ├── G2_query.json   # Intra-category multi-tool queries  
│   └── G3_query.json   # Intra-collection multi-tool queries
```

**Data tiers (use G1 only for this project):**
- **G1**: Single-tool queries (primary data for sequential fine-tuning)
- **G2**: Intra-category multi-tool queries (future work)
- **G3**: Intra-collection multi-tool queries (future work)

### Step 2: Explore Tool Schema Structure

Inspect `data/toolenv/tools/` to understand how tools are organized:

```bash
# List all tool collection directories
ls data/toolenv/tools/

# Inspect a sample tool schema file
cat data/toolenv/tools/<collection_name>/<tool_name>.json
```

Tool schemas are grouped by collection (e.g., Finance, Communication, Travel). Identify which collections correspond to our three datasets:

- **Dataset A (Finance)**: Look for collections containing finance APIs (market data, banking, billing)
- **Dataset B (Communication)**: Look for collections containing comm APIs (email, messaging, notifications)
- **Dataset C (Travel)**: Look for collections containing travel APIs (booking, flight search, itinerary)

The exact collection names used for each dataset will be specified in the dataset report (`data/README.md`).

### Step 3: Explore Query Structure

Inspect `data/instruction/G1_query.json` to understand the query format. Each G1 query entry contains:
- `query`: The user request text
- `tool`: The ground-truth tool name
- `collection`: The collection the tool belongs to
- Other metadata fields

Filter queries by collection to create datasets A, B, and C.

### Step 4: Verify Tool Schema Disjointness

Extract all tool schemas from each dataset and verify pairwise disjointness:

```python
# Get unique tool names/schemas from each dataset
finance_tools = set(get_all_tool_names(finance_data))
comm_tools = set(get_all_tool_names(comm_data))
travel_tools = set(get_all_tool_names(travel_data))

# Verify disjointness
assert len(finance_tools & comm_tools) == 0, "Finance-Communication overlap!"
assert len(finance_tools & travel_tools) == 0, "Finance-Travel overlap!"
assert len(comm_tools & travel_tools) == 0, "Communication-Travel overlap!"
```

If overlap exists, either:
- Select different ToolBench categories, or
- Remove overlapping tools from affected datasets (document this)

Generate a report listing all tools per category and confirming disjointness.

### Step 5: Format in OpenAI Function-Call Format

Transform each example into the OpenAI function-call chat format:

```json
{
  "messages": [
    {"role": "user", "content": "<user_request>"},
    {"role": "assistant", "content": null, "tool_calls": [
      {
        "id": "call_abc123",
        "type": "function",
        "function": {
          "name": "<tool_name>",
          "arguments": "<json_string_of_args>"
        }
      }
    ]}
  ],
  "tools": [<list_of_tool_schemas>]
}
```

Ensure:
- Each example includes the full `tools` list available to the assistant
- Arguments are serialized as JSON strings within `function.arguments`
- Preserve original instruction and API call semantics

### Step 6: Create Train/Val/Test Splits

Apply stratified splits to maintain distribution across tools and complexity levels:

- **Split ratios**: 70% train / 10% validation / 20% test (per spec)
- **Stratification**: By primary tool used (ensure each tool appears in all splits proportionally)
- **Minimum size enforcement**: If a tool has fewer than 10 examples, group it with similar tools or exclude from test set



### Step 7: Quality Checks

Perform and document:

1. **Schema validity**: All tools have required fields (`name`, `description`, `parameters`)
2. **JSON validity**: All `function.arguments` parse as valid JSON
3. **Non-empty content**: All user messages and tool calls have content
4. **Tool existence**: All called tools exist in the provided `tools` list
5. **No data leakage**: No identical examples across train/val/test splits

### Step 8: Dataset Statistics

Report for each dataset (A, B, C):

| Statistic | Value |
|-----------|-------|
| Number of training examples | |
| Number of validation examples | |
| Number of test examples | |
| Number of unique tools | |
| Average examples per tool | |
| Average instruction length (tokens) | |
| Average number of tool calls per example | |

---

## Directory Structure

```
data/
├── A_finance/
│   ├── train.jsonl
│   ├── val.jsonl
│   └── test.jsonl
├── B_communication/
│   ├── train.jsonl
│   ├── val.jsonl
│   └── test.jsonl
├── C_travel/
│   ├── train.jsonl
│   ├── val.jsonl
│   └── test.jsonl
└── README.md  (dataset documentation)
```

The raw ToolBench source data (downloaded from Google Drive) should be stored separately, e.g., in `data/raw/ToolBench/`.


