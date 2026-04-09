# Project Specification — Sequential Post-Training with Intent Ambiguity

---

## 1. Motivation and problem statement

Large language models are increasingly fine-tuned for tool use — a capability that is rapidly becoming a standard component of production AI systems. In practice, these systems do not operate on a static dataset. Real-world deployment involves sequential updates: a model is first trained on one set of tools (dataset A), then later on a new, disjoint set (datasets B or C) without retaining access to A's training data. This occurs routinely due to privacy constraints, on-device storage limitations, organisational data silos, or simply the passage of time as new APIs are added.

When a model is fine-tuned sequentially without any replay mechanism, it suffers from catastrophic forgetting — performance on the previously learned toolset degrades significantly. This is the standard continual learning problem applied to structured tool calling.

A second, largely independent problem is that real user requests are frequently underspecified. A user may ask to "send a message" without specifying which channel, or "book a flight" without naming dates or origin. Standard fine-tuning pipelines treat every request as executable and push the model toward generating a tool call even when the intent is ambiguous. This is a safety issue: a model that guesses on ambiguous inputs silently takes wrong actions.

These two problems have been studied separately. What has not been studied is their interaction: does training a model to actively seek clarification for ambiguous intents — rather than defaulting to a guess — affect the model's ability to retain previously learned tools during sequential fine-tuning? This project is the first to investigate this interplay.

---

---

## 2. Research questions

### RQ1 — Interplay of ambiguity and forgetting

- **Question:** Does training a model to actively seek clarification for ambiguous intents mitigate or exacerbate catastrophic forgetting of previously learned tools during sequential fine-tuning?

- **Hypothesis:** Teaching the model to ask clarifying questions may act as a regularisation signal that encourages retention of structural tool knowledge, or alternatively may interfere with tool schema recall by introducing a conflicting objective. The direction is a priori unclear.

- **Primary metric:** Backward Transfer (BWT) per transition (A→B, B→C, A→C). Positive BWT = no forgetting; negative BWT = forgetting. Also reported: tool accuracy on the first dataset after sequential training.

- **Expected outcome:** Ambiguity-aware training either (a) reduces forgetting relative to sequential SFT without ambiguity training, because clarification-seeking behaviour regularises internal representations, or (b) worsens forgetting by introducing interference between the two objectives. The result will determine whether ambiguity handling is compatible with or detrimental to continual tool learning.

### RQ2 — Syntax vs. semantics in continual learning

- **Question:** In small LLMs (up to 4B parameters), does catastrophic forgetting in sequential tool calling primarily manifest as a loss of structural formatting capabilities (e.g., generating valid JSON/function calls) or as semantic forgetting of prior tool schemas?

- **Hypothesis:** We hypothesize that syntactic capabilities (JSON formatting, correct tool-call structure) are more robust to sequential fine-tuning than semantic ones (correct tool selection, correct argument values), because syntax is more heavily determined by the pretraining phase and is reinforced by every fine-tuning dataset, whereas tool schema knowledge is more brittle and specific to each training distribution.

- **Primary metric:** JSON / schema validity rate (syntactic forgetting) compared against semantic error breakdown (wrong tool, wrong argument name, wrong argument value), per transition and per model.

- **Expected outcome:** If the hypothesis is correct, semantic errors will dominate forgetting while JSON validity remains high. If syntax degrades significantly, this would indicate that structural formatting is also vulnerable to sequential updates — an important practical finding for deployment.

### RQ3 — Optimal training objectives

- **Question:** Which training paradigms (targeted SFT, SFT + auxiliary loss, RL) best balance the retention of historical tool knowledge with safe handling of underspecified user requests?

- **Hypothesis:** SFT with an auxiliary clarification objective is expected to be the most stable and compute-efficient option. RL may yield better calibration of clarification behaviour but carries a risk of instability on small models; it should be attempted only if compute allows.

- **Primary metric:** Clarification precision / recall on the ambiguity test set, combined with BWT (forgetting metric) and tool accuracy on the second dataset (acquisition metric).

- **Expected outcome:** Ambiguity-aware SFT will achieve a better precision-recall trade-off than plain SFT with minimal cost to tool retention. RL may further improve clarification quality if stable, but the compute cost must be justified by the improvement.

---

## 3. Models

| Model name | HuggingFace identifier | Parameters | Function-calling support | Justification |
|------------|------------------------|------------|--------------------------|---------------|
| Qwen2.5-0.5B-Instruct | `Qwen/Qwen2.5-0.5B-Instruct` | ~0.5B | Instruction-tuned; function calling via prompting | Smallest model; establishes whether fine-tuning effects are consistent at minimal scale |
| Qwen3-0.6B | `Qwen/Qwen3-0.6B` | ~0.8B (named 0.6B) | Native tool calling (Qwen-Agent); use `enable_thinking=False` for direct responses | Newer architecture with improved reasoning; clean comparison against Qwen2.5 at similar scale |
| Qwen2.5-1.5B-Instruct | `Qwen/Qwen2.5-1.5B-Instruct` | ~1.5B | Instruction-tuned; function calling via prompting | Mid-scale model; likely fits single 3090 with LoRA at full batch size |
| Qwen3-1.5B | `Qwen/Qwen3-1.5B` | ~1.5B | Native tool calling (Qwen-Agent); use `enable_thinking=False` for direct responses | Same-size comparison against Qwen2.5; tests whether the Qwen3 architecture improves tool retention |
| **TBD** | **TBD** | ~4B | TBD | Largest model in budget; expected to show strongest tool-calling baseline and best resistance to forgetting |

---

## 4. Datasets

### 4a. Tool-calling datasets (A, B, and C)

Three ToolBench categories are used as datasets A, B, and C, covering three distinct sequential transitions (A→B, B→C, A→C). All three categories have non-overlapping tool schemas and domains.

| | Dataset A | Dataset B | Dataset C |
|---|---|---|---|
| **Name** | ToolBench — Finance | ToolBench — Communication | ToolBench — Travel |
| **Source / URL** | `OpenBMB/ToolBench` | `OpenBMB/ToolBench` | `OpenBMB/ToolBench` |
| **Size (train / val / test)** | **TBD** | **TBD** | **TBD** |
| **Tool schema format** | OpenAI function-call format | OpenAI function-call format | OpenAI function-call format |
| **Domains and tool types** | Finance APIs (e.g. market data, banking, billing) | Communication APIs (e.g. email, messaging, notifications) | Travel APIs (e.g. booking, flight search, itinerary) |
| **Disjoint from the other two** | Yes — Finance category; no overlap with Communication or Travel tools | Yes — Communication category; no overlap with Finance or Travel tools | Yes — Travel category; no overlap with Finance or Communication tools |

### 4b. Ambiguity dataset (to be constructed)

A hybrid approach is used: LLM-assisted generation as the primary method, supplemented by targeted programmatic perturbations for well-defined ambiguity patterns.

#### Construction methodology

**Stage 1 — LLM-assisted generation:**
A capable larger model is used to generate ambiguous versions of existing unambiguous ToolBench examples. For each clean example, the generator is prompted to produce a rewritten user request that is underspecified in one of the following ways:
- A required argument is missing or vague (e.g. "send a message" without specifying the recipient).
- The request maps to multiple plausible tools (e.g. "book a flight" could mean search or booking action).
- The intent is underspecified at the domain level (e.g. "handle my documents" could refer to email attachments, file storage, or printing).

**Stage 2 — Programmatic perturbations:**
For ambiguity patterns that are easy to generate deterministically, targeted perturbations are applied to clean ToolBench examples:
- Randomly drop one or more required arguments from the ground-truth tool call.
- Replace specific entity mentions with vague pronouns or nouns.
- Swap tool names with semantically similar alternatives from a curated list.

**Stage 3 — Pairing with target responses:**
Each ambiguous request is paired with:
- A clarifying question that resolves the ambiguity (ground truth for the desired model behaviour).
- The unambiguous tool call derived from the original unambiguous ToolBench example.

#### Operationalised definition of "ambiguous"

A request is classified as ambiguous if:
1. At least one required argument for the intended tool is missing or underspecified.
2. The request is consistent with more than one tool in the provided schema.
3. No tool in the available schema is semantically close to the request.

Ambiguity types:
- `missing_argument` — one or more required arguments are missing or underspecified (corresponds to point 1).
- `multiple_plausible_tools` — the request is consistent with more than one tool (corresponds to point 2).
- `no_semantically_close_tool` — no tool in the schema matches the request intent (corresponds to point 3).

#### Annotation process

A single annotator reviews all LLM-generated examples and assigns the binary label "clarification needed vs. callable directly". Disagreements or low-quality examples are resolved by re-reviewing and discarding if necessary.

#### Example format

```json
{
  "user_request": "Send a message to John",
  "target_tool": "send_email",
  "expected_response": "Which channel would you like me to use to message John?",
  "label": "clarification_needed",
  "ambiguity_type": "missing_argument",
  "source_user_request": "Send a message to John via email",
  "source_user_request_uuid": "..."
}
```

#### Target size and split

- **Target size:** ≥ 500 ambiguous examples (minimum; larger if compute allows). Unambiguous examples for training come from the original ToolBench datasets (A, B, C).
- **Balance:** The training split contains ambiguous examples only. A small set of unambiguous examples (≥ 100) is included in the test split to evaluate precision (fraction of unambiguous requests incorrectly flagged as needing clarification).
- **Split:** 70% train / 10% val / 20% test, stratified by ambiguity type.

#### Quality checks

- Deduplication: exact-string and near-duplicate detection across the full dataset.
- Filtering: examples where the "clarifying question" is longer than the request or is itself ambiguous are removed.
- Coverage: each ToolBench category (Finance, Communication, Travel) is represented in the ambiguous subset.

---

## 5. Experimental setup

### 5a. Sequential fine-tuning protocol

Three sequential transitions are studied, each with exactly two fine-tuning stages:

| Transition | Stage 1 | Stage 2 |
|------------|---------|---------|
| A → B | SFT on A | SFT on B |
| B → C | SFT on B | SFT on C |
| A → C | SFT on A | SFT on C |

For each transition, report tool accuracy on the first dataset after stage 2 (forgetting) and on the second dataset after stage 2 (acquisition).

- Continual learning baselines (e.g. EWC, LoRA replay, joint training upper bound): **TBD**

### 5b. Ambiguity-aware training protocol

**TBD**

### 5c. Hyperparameters

| Hyperparameter | Value / range |
|----------------|---------------|
| Learning rate | **TBD** |
| LR scheduler | **TBD** |
| Warmup steps | **TBD** |
| Batch size | **TBD** |
| Gradient accumulation steps | **TBD** |
| Epochs per stage | **TBD** |
| LoRA rank | **TBD** |
| LoRA alpha | **TBD** |
| Max sequence length | **TBD** |

### 5d. Hardware and runtime estimates

Based on RTX 3090 (24 GB HBM, ~936 GB/s bandwidth, FP16 ~35 TFLOPS). Assumptions: 1,000 training samples per dataset, sequence length 512 tokens, batch size as large as VRAM allows per configuration.

| Configuration | GPU configuration | VRAM per GPU | Estimated time per run |
|---|---|---|---|
| 4B model — full fine-tune | 1 × RTX 3090 | ~22 GB | ~90 min per epoch (1 epoch per stage; ~3 h per transition A→B) |
| 4B model — LoRA | 1 × RTX 3090 | ~12 GB | ~15 min per epoch (5 epochs per stage; ~1.5 h per transition A→B) |
| 1.5B model — full fine-tune | 1 × RTX 3090 | ~14 GB | ~30 min per epoch (1 epoch per stage; ~1 h per transition A→B) |
| 1.5B model — LoRA | 1 × RTX 3090 | ~6 GB | ~8 min per epoch (5 epochs per stage; ~25 min per transition A→B) |
| 0.5B model — full fine-tune | 1 × RTX 3090 | ~6 GB | ~15 min per epoch (1 epoch per stage; ~30 min per transition A→B) |
| 0.5B model — LoRA | 1 × RTX 3090 | ~3 GB | ~5 min per epoch (5 epochs per stage; ~15 min per transition A→B) |

Notes:
- Full fine-tune uses gradient checkpointing to reduce activation memory.
- LoRA estimates assume rank 16, alpha 32, with the base model kept frozen in fp16.
- "Time per run" = one sequential transition (stage 1 + stage 2). Full experiment: 3 transitions × 2 baselines × 5 model configs.
- All configs fit in a single RTX 3090; no multi-GPU setup required.

---

## 6. Evaluation metrics

| Metric | Formula / implementation | Addresses RQ |
|--------|--------------------------|--------------|
| Tool accuracy on first dataset after sequential training | Per transition: A→B, B→C, A→C | RQ1, RQ2 |
| Tool accuracy on second dataset | Per transition: A→B, B→C, A→C | RQ1 |
| JSON / schema validity rate | Per dataset, per transition | RQ2 |
| Semantic error breakdown | Wrong tool, wrong arg name, wrong arg value | RQ2 |
| Clarification precision / recall | On ambiguity test set | RQ1, RQ3 |
| Backward transfer (BWT) | Per transition | RQ1 |
| Forward transfer (FWT) | Per transition | RQ1 |

**Metric definitions:**

- **BWT (Backward Transfer):** Measures how learning the second dataset affects performance on the first. Formula: BWT = R_{T_1, T_2} − R_{T_1, T_1}, where R_{T_i, T_j} is accuracy on dataset i after training on j. Negative BWT = forgetting.
- **FWT (Forward Transfer):** Measures whether training on the first dataset improves performance on the second before that second training stage. Formula: FWT = R_{T_2, T_1} − R_{T_2, \text{base}}, where R_{T_2, T_1} is accuracy on dataset 2 after training on dataset 1, and base is the baseline model.

---

## 7. Baselines

| Baseline | Description | Purpose |
|----------|-------------|---------|
| Joint training | Train on A ∪ B simultaneously (per transition) | Forgetting upper bound |
| Sequential SFT (no ambiguity) | Train on first then second dataset, no ambiguity objective | Forgetting lower bound |
| Sequential SFT + ambiguity (SFT) | Add ambiguity-aware SFT objective | Main condition |
| Sequential SFT + ambiguity (RL) | RL stage after SFT, if feasible | RQ3 |


