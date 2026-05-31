# ToolBench Datasets A, B, and C — Preparation Report

## Dataset Source

- **ToolBench**: [OpenBMB/ToolBench](https://github.com/OpenBMB/ToolBench)
- **Download**: [Google Drive](https://drive.google.com/drive/folders/1TysbSWYpP8EioFu9xPJtpbJZMLLmwAmL?usp=drive_link)
- **Local raw data**: `data_raw/`
- **Data tier used**: G1 (single-tool queries only; G2 and G3 excluded)

## Collection Mapping

| Dataset | Domain | ToolBench Collection(s) | Number of Tools |
|---------|--------|------------------------|-----------------|
| A | Finance | G1 / Finance | 214 |
| B | Communication | G1 / Communication | 76 |
| C | Travel | G1 / Travel | 71 |

## Tool Schema Disjointness Verification

**Method**: Extracted all tool names from each collection and computed pairwise intersections.

**Results**:

| Pair | Overlap Count | Disjoint? |
|------|--------------|-----------|
| A – B | 0 | ✓ |
| A – C | 0 | ✓ |
| B – C | 0 | ✓ |

**Conclusion**: All three datasets have non-overlapping tool schemas. ✓

## Dataset Statistics

### Dataset A — Finance

| Statistic | Value |
|-----------|-------|
| Number of training examples | 2599 |
| Number of validation examples | 222 |
| Number of test examples | 1007 |
| Number of unique tools | 214 |
| Average examples per tool | 3.9 |
| Average instruction length (tokens) | 54.0 |
| Average number of tool calls per example | 2.51 |

### Dataset B — Communication

| Statistic | Value |
|-----------|-------|
| Number of training examples | 311 |
| Number of validation examples | 29 |
| Number of test examples | 127 |
| Number of unique tools | 76 |
| Average examples per tool | 2.3 |
| Average instruction length (tokens) | 50.3 |
| Average number of tool calls per example | 2.28 |

### Dataset C — Travel

| Statistic | Value |
|-----------|-------|
| Number of training examples | 662 |
| Number of validation examples | 77 |
| Number of test examples | 254 |
| Number of unique tools | 71 |
| Average examples per tool | 3.7 |
| Average instruction length (tokens) | 54.0 |
| Average number of tool calls per example | 2.29 |

## Splits

**Split ratios**: 70% train / 10% validation / 20% test  
**Stratification**: By primary tool used

| Dataset | Train | Val | Test | Total |
|---------|-------|-----|------|-------|
| A | 2599 | 222 | 1007 | 3828 |
| B | 311 | 29 | 127 | 467 |
| C | 662 | 77 | 254 | 993 |

---

## Quality Checks

- [x] Schema validity: All tools have required fields (`name`, `description`, `parameters`)
- [x] JSON validity: All `function.arguments` parse as valid JSON
- [x] Non-empty content: All user messages and tool calls have content
- [x] Tool existence: All called tools exist in the provided `tools` list
- [x] No data leakage: No identical examples across train/val/test splits

## Example Entries

### Dataset A — Finance

**Example 1**

| Field | Value |
|-------|-------|
| Query | Retrieve the balance in USD for my Ethereum wallet address 0xAbC123DefG456Hij789Klm, and get the transfers made from this wallet. Also, provide me with the market capitalization data for all tokens. |
| Tool 1 | `DeFi_Watch__WALLETS_->_BALANCE_BY_CHAIN` |
| Parameters 1 | `{"address": "0xAbC123DefG456Hij789Klm", "chain": "ethereum"}` |
| Tool 2 | `DeFi_Watch__WALLETS_->_TRANSFERS_BY_CHAIN` |
| Parameters 2 | `{"address": "0xAbC123DefG456Hij789Klm", "chain": "ethereum"}` |
| Tool 3 | `DeFi_Watch__TOKENS_->_ALL_MARKET_CAP` |
| Parameters 3 | `{}` |

**Example 2**

| Field | Value |
|-------|-------|
| Query | I'm curious about the current market capitalization, liquidity value, and volume of Ripple. Can you fetch these details for me? |
| Tool 1 | `Realtime_Crypto_Prices__Market_Capitalization` |
| Parameters 1 | `{"symbol": "XRP"}` |
| Tool 2 | `Realtime_Crypto_Prices__Get_Liquidity_Value` |
| Parameters 2 | `{"symbol": "XRP"}` |
| Tool 3 | `Realtime_Crypto_Prices__Get_Realtime_Volume` |
| Parameters 3 | `{"symbol": "XRP"}` |

**Example 3**

| Field | Value |
|-------|-------|
| Query | I'm an investor in the Binance Smart Chain. Can you provide me with the BNB balance for my family's address 0xABCDEF123456789ABCDEF123456789ABCDEF123? |
| Tool 1 | `Binance_Smart_Chain__Account_Balance` |
| Parameters 1 | `{"address": "0xABCDEF123456789ABCDEF123456789ABCDEF123", "network": "mainnet"}` |
| Tool 2 | `Binance_Smart_Chain__Block` |
| Parameters 2 | `{"block": "123456", "network": "mainnet"}` |

### Dataset B — Communication

**Example 1**

| Field | Value |
|-------|-------|
| Query | I would like to create a new account on Hesab. Please assist me in generating a unique email address, password, and username. |
| Tool 1 | `Hesab__Hesab_Yarat` |
| Parameters 1 | `{"name": "John Doe", "birthday": 729561600, "mail": "john.doe@example.com", "password": "P@ssw0rd"}` |

**Example 2**

| Field | Value |
|-------|-------|
| Query | I want to format a phone number in a specific region. The phone number is +86 123-456-7890. Can you provide the formatted version? Also, give me the list of available regions. |
| Tool 1 | `Phone_Formatter__regions` |
| Parameters 1 | `{"language": "en"}` |

**Example 3**

| Field | Value |
|-------|-------|
| Query | I'm curious about the DNS records and WHOIS information for a specific IP address. Can you retrieve the DNS entries and WHOIS details for the IP address? |
| Tool 1 | `Retrieve_DNS_Entries__/api/dns` |
| Parameters 1 | `{}` |
| Tool 2 | `Retrieve_DNS_Entries__/api/whois` |
| Parameters 2 | `{}` |

### Dataset C — Travel

**Example 1**

| Field | Value |
|-------|-------|
| Query | I am planning a family vacation to Italy and I need to know the visa requirements for Indian citizens. Could you please provide me with the necessary information? |
| Tool 1 | `Visa_Requirements__/visa-requirements` |
| Parameters 1 | `{"passport": "Indian", "destination": "Italy"}` |
| Tool 2 | `Visa_Requirements__/countries` |
| Parameters 2 | `{}` |

**Example 2**

| Field | Value |
|-------|-------|
| Query | My company is organizing a global conference and we need to check the visa requirements for participants from different countries. Can you provide us with the relevant information? |
| Tool 1 | `Visa_Requirements__/countries` |
| Parameters 1 | `{}` |
| Tool 2 | `Visa_Requirements__/visa-requirements` |
| Parameters 2 | `{"passport": "US", "destination": "AD"}` |

**Example 3**

| Field | Value |
|-------|-------|
| Query | I'm planning a trip to Europe and I want to visit some of the biggest cities. Can you provide me with a list of all the cities? |
| Tool 1 | `BiggestCities__Get_All_Cities` |
| Parameters 1 | `{}` |
| Tool 2 | `BiggestCities__Get_Cities_by_filter` |
| Parameters 2 | `{"is_id": "XY123"}` |

## Output Files

| File | Description |
|------|-------------|
| `data/A_finance/train.jsonl` | Finance training set (OpenAI function-call format) |
| `data/A_finance/val.jsonl` | Finance validation set |
| `data/A_finance/test.jsonl` | Finance test set |
| `data/A_finance/rejected.jsonl` | Finance win=False traces |
| `data/B_communication/train.jsonl` | Communication training set |
| `data/B_communication/val.jsonl` | Communication validation set |
| `data/B_communication/test.jsonl` | Communication test set |
| `data/B_communication/rejected.jsonl` | Communication win=False traces |
| `data/C_travel/train.jsonl` | Travel training set |
| `data/C_travel/val.jsonl` | Travel validation set |
| `data/C_travel/test.jsonl` | Travel test set |
| `data/C_travel/rejected.jsonl` | Travel win=False traces |

**Link to the datasets**: ...

## Notes

- Win=False traces (incomplete trajectories) are excluded from train/val/test and saved separately as `rejected.jsonl` per dataset (A: 1979, B: 757, C: 956).
- Overall yield ~51% of filtered records. Main causes: 19% have no corresponding answer file in G1_answer, 26% are win=False traces, 4% have unresolvable function name mismatches between query and trace.
- Function name normalization (removing spaces, underscores, hyphens, slashes, dots, brackets) is applied only to lookup matching — output data is unchanged.
