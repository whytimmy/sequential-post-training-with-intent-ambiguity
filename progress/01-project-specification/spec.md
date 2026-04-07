# Project Specification — Sequential Post-Training with Intent Ambiguity

---

## 1. Motivation and problem statement

<!-- TODO -->

---

## 2. Research questions

### RQ1 — Interplay of ambiguity and forgetting

- **Question:**
- **Hypothesis:**
- **Primary metric:**
- **Expected outcome:**

### RQ2 — Syntax vs. semantics in continual learning

- **Question:**
- **Hypothesis:**
- **Primary metric:**
- **Expected outcome:**

### RQ3 — Optimal training objectives

- **Question:**
- **Hypothesis:**
- **Primary metric:**
- **Expected outcome:**

---

## 3. Models

| Model name | HuggingFace identifier | Parameters | Function-calling support | Justification |
|------------|------------------------|------------|--------------------------|---------------|
| | | | | |

---

## 4. Datasets

### 4a. Tool-calling datasets (A, B, and C)

Three datasets cover three distinct sequential transitions (A→B, B→C, A→C). All three must have non-overlapping tool schemas and domains.

| | Dataset A | Dataset B | Dataset C |
|---|---|---|---|
| **Name** | | | |
| **Source / URL** | | | |
| **Size (train / val / test)** | | | |
| **Tool schema format** | | | |
| **Domains and tool types** | | | |
| **Disjoint from the other two** | | | |

### 4b. Ambiguity dataset (to be constructed)

- **Construction methodology:**
- **Operationalised definition of "ambiguous":**
- **Annotation process and inter-annotator agreement:**
- **Example format:**
- **Target size and split:**
- **Quality checks:**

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

- Continual learning baselines (e.g. EWC, LoRA replay, joint training upper bound):

### 5b. Ambiguity-aware training protocol

<!-- TODO -->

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

Estimates depend on model size and fine-tuning mode. Fill in once models are selected.

| Configuration | GPU configuration | VRAM per GPU | Estimated time per run |
|---|---|---|---|
| 4B model — full fine-tune | | | |
| 4B model — LoRA | | | |
| 1B model — full fine-tune | | | |
| 1B model — LoRA | | | |
| 0.5B model — full fine-tune | | | |
| 0.5B model — LoRA | | | |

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

---

## 8. Open questions

| Question | To be resolved by task |
|----------|------------------------|
| | |
