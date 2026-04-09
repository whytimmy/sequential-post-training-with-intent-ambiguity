# ToolBench Datasets A, B, and C — Preparation Report

## Dataset Source

- **ToolBench**: [OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench)
- **Download**: [Google Drive](https://drive.google.com/drive/folders/1TysbSWYpP8EioFu9xPJtpbJZMLLmwAmL?usp=drive_link)
- **Local raw data**: `data/raw/ToolBench/`
- **Data tier used**: G1 (single-tool queries only; G2 and G3 excluded)

## Collection Mapping

| Dataset | Domain | ToolBench Collection(s) | Number of Tools |
|---------|--------|------------------------|-----------------|
| A | Finance | | |
| B | Communication | | |
| C | Travel | | |

## Tool Schema Disjointness Verification

**Method**: Extracted all tool names from each collection and computed pairwise intersections.

**Results**:

| Pair | Overlap Count | Disjoint? |
|------|--------------|-----------|
| A – B | | ✓ / ✗ |
| A – C | | ✓ / ✗ |
| B – C | | ✓ / ✗ |

**Conclusion**: All three datasets have non-overlapping tool schemas. ✓

## Dataset Statistics

### Dataset A — Finance

| Statistic | Value |
|-----------|-------|
| Number of training examples | |
| Number of validation examples | |
| Number of test examples | |
| Number of unique tools | |
| Average examples per tool | |
| Average instruction length (tokens) | |
| Average number of tool calls per example | |

### Dataset B — Communication

| Statistic | Value |
|-----------|-------|
| Number of training examples | |
| Number of validation examples | |
| Number of test examples | |
| Number of unique tools | |
| Average examples per tool | |
| Average instruction length (tokens) | |
| Average number of tool calls per example | |

### Dataset C — Travel

| Statistic | Value |
|-----------|-------|
| Number of training examples | |
| Number of validation examples | |
| Number of test examples | |
| Number of unique tools | |
| Average examples per tool | |
| Average instruction length (tokens) | |
| Average number of tool calls per example | |

## Splits

**Split ratios**: 70% train / 10% validation / 20% test  
**Stratification**: By primary tool used

| Dataset | Train | Val | Test | Total |
|---------|-------|-----|------|-------|
| A | | | | |
| B | | | | |
| C | | | | |

---

## Quality Checks

- [ ] Schema validity: All tools have required fields (`name`, `description`, `parameters`)
- [ ] JSON validity: All `function.arguments` parse as valid JSON
- [ ] Non-empty content: All user messages and tool calls have content
- [ ] Tool existence: All called tools exist in the provided `tools` list
- [ ] No data leakage: No identical examples across train/val/test splits

## Example Entries

### Dataset A — Finance

**Example 1**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 2**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 3**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

### Dataset B — Communication

**Example 1**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 2**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 3**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

### Dataset C — Travel

**Example 1**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 2**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

**Example 3**

| Field | Value |
|-------|-------|
| Query | |
| Tool | |
| Parameters | |

## Output Files

| File | Description |
|------|-------------|
| `data/A_finance/train.jsonl` | Finance training set (OpenAI function-call format) |
| `data/A_finance/val.jsonl` | Finance validation set |
| `data/A_finance/test.jsonl` | Finance test set |
| `data/B_communication/train.jsonl` | Communication training set |
| `data/B_communication/val.jsonl` | Communication validation set |
| `data/B_communication/test.jsonl` | Communication test set |
| `data/C_travel/train.jsonl` | Travel training set |
| `data/C_travel/val.jsonl` | Travel validation set |
| `data/C_travel/test.jsonl` | Travel test set |

**Link to the datasets**: ...

## Notes

- Any issues encountered during extraction or filtering
- Decisions made regarding tool or query exclusions
- Deviations from the original plan
