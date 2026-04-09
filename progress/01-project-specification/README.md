# Task 01 — Project Specification

## Goal

Produce a single, self-contained document (`spec.md` in this directory) that serves as the authoritative reference for the entire project. Every subsequent task should be traceable back to a decision made in the spec. The spec must be detailed enough that a new team member can understand what is being studied, why, and exactly how, without reading any external paper.

---

## Required sections

### 1. Motivation and problem statement

- Explain why sequential fine-tuning without data replay is the realistic setting.
- Explain why standard tool-calling fine-tuning ignores ambiguous user intents.
- State concisely what gap this project fills.

### 2. Research questions

Restate and, if needed, refine the three core research questions from `README.md`:

1. Does ambiguity-aware training mitigate or exacerbate catastrophic forgetting?
2. Is forgetting in small LLMs primarily syntactic (JSON formatting) or semantic (wrong tool / wrong arguments)?
3. Which training objective best balances tool retention and safe ambiguity handling?

For each question, specify:
- The hypothesis to be tested.
- The primary metric used to answer it.
- The expected outcome and why.

### 3. Models

List every candidate model with justification. For each model specify:
- Full model name and HuggingFace identifier.
- Parameter count.
- Why it is included (e.g. strong tool-calling baseline, fits in single 3090, represents a model family).
- Known tool-calling or instruction-following capabilities.

Requirements:
- All models must be at most 4B parameters.
- All models must fit on one or two RTX 3090 GPUs (24 GB VRAM each) for inference and fine-tuning with reasonable batch size.
- Include at least one model with native function-calling support and at least one without.

### 4. Datasets

#### 4a. Tool-calling datasets (A, B, and C)

Three ToolBench categories are used as datasets A, B, and C, covering three distinct sequential transitions (A→B, B→C, A→C). All three must have non-overlapping tool schemas and domains.

| | Dataset A | Dataset B | Dataset C |
|---|---|---|---|
| Name | ToolBench — Finance | ToolBench — Communication | ToolBench — Travel |
| Source / URL | `OpenBMB/ToolBench` | `OpenBMB/ToolBench` | `OpenBMB/ToolBench` |
| Size (train / val / test) | | | |
| Tool schema format | OpenAI function-call format | OpenAI function-call format | OpenAI function-call format |
| Domains and tool types | Finance APIs (e.g. market data, banking, billing) | Communication APIs (e.g. email, messaging, notifications) | Travel APIs (e.g. booking, flight search, itinerary) |
| Disjoint from the other two | Yes | Yes | Yes |

Requirements:
- All three datasets must have non-overlapping tool schemas and domains.
- Each split must be large enough for meaningful fine-tuning (minimum guidance: ≥1 000 training examples per dataset).
- Specify the exact train/validation/test split ratios or sizes.

#### 4b. Ambiguity dataset

The ambiguity dataset is constructed using a hybrid approach (LLM-assisted generation + targeted perturbations). Specify:
- Construction methodology: how ambiguous requests are generated (e.g. LLM-assisted generation, manual authoring, perturbation of existing tool-calling examples).
- Operationalised definition of "ambiguous": precise criteria that determine when a request requires clarification rather than a direct tool call (e.g. missing required argument, multiple plausible tools, underspecified intent).
- Annotation process: who assigns the ground-truth label ("clarification needed" vs. "call directly") and how inter-annotator agreement is measured.
- Format of each example: user request, available tool schemas, expected model response (clarifying question or direct tool call), and the label.
- Target size and train/validation/test split.
- Quality checks: filtering criteria, deduplication, balance between ambiguous and unambiguous examples.

### 5. Experimental setup

#### 5a. Sequential fine-tuning protocol

Three sequential transitions are studied, each with exactly two fine-tuning stages:

| Transition | Stage 1 | Stage 2 |
|------------|---------|---------|
| A → B | SFT on A | SFT on B |
| B → C | SFT on B | SFT on C |
| A → C | SFT on A | SFT on C |

For each transition, report tool accuracy on the first dataset after stage 2 (forgetting) and on the second dataset after stage 2 (acquisition).

Specify:
- Whether any continual learning baselines are included (e.g. EWC, LoRA replay, joint training upper bound).

#### 5b. Ambiguity-aware training protocol

- Where ambiguity training is inserted in the sequence (concurrent with B, after B, etc.).
- Training objective: pure SFT, SFT + auxiliary loss, or RL (PPO / GRPO / DPO).
- If RL: reward signal definition for correct tool call, wrong tool call, clarification when needed, clarification when not needed.

#### 5c. Hyperparameters

Specify or give a search range for:
- Learning rate, scheduler, warmup.
- Batch size and gradient accumulation.
- Number of epochs per stage.
- LoRA rank and alpha (if parameter-efficient fine-tuning is used).
- Max sequence length.

#### 5d. Hardware and runtime estimates

Estimates depend on model size and fine-tuning mode. Fill in once models are selected.

| Configuration | GPU configuration | VRAM per GPU | Estimated time per run |
|---|---|---|---|
| 4B model — full fine-tune | | | |
| 4B model — LoRA | | | |
| 1B model — full fine-tune | | | |
| 1B model — LoRA | | | |
| 0.5B model — full fine-tune | | | |
| 0.5B model — LoRA | | | |

### 6. Evaluation metrics

For each metric specify its formula or reference implementation, and which research question it addresses.

Mandatory metrics:
- **Tool accuracy on the first dataset after sequential training** — primary forgetting metric, reported for all three transitions (A→B, B→C, A→C).
- **Tool accuracy on the second dataset** — acquisition metric, reported for all three transitions.
- **JSON / schema validity rate** — syntactic forgetting metric, reported per transition and per dataset.
- **Semantic error breakdown** — wrong tool selected, wrong argument name, wrong argument value.
- **Clarification precision / recall** — on the ambiguity test set: fraction of ambiguous requests correctly identified, fraction of unambiguous requests incorrectly flagged.
- **Backward transfer (BWT)** — measures how learning the second dataset affects performance on the first. Formula: BWT = R_{T_1, T_2} − R_{T_1, T_1}; negative = forgetting. Reported per transition.
- **Forward transfer (FWT)** — measures whether training on the first dataset improves performance on the second before that second stage. Formula: FWT = R_{T_2, T_1} − R_{T_2, \text{base}}. Reported per transition.

Optional but encouraged:
- Perplexity on held-out splits.
- Human evaluation sample for clarification question quality.

### 7. Baselines

List every baseline and its purpose:

| Baseline | Description | Purpose |
|----------|-------------|---------|
| Joint training | Train on A ∪ B simultaneously (per transition) | Forgetting upper bound |
| Sequential SFT (no replay) | Train on A then B, no ambiguity objective | Forgetting lower bound |
| Sequential SFT + ambiguity (SFT) | Add ambiguity-aware SFT objective | Main experimental condition |
| Sequential SFT + ambiguity (RL) | RL stage after SFT, if feasible | RQ3 |

### 8. Open questions

List any decisions not yet made that must be resolved before or during execution, with a reference to the task ID where they will be resolved. Examples:
- Final model selection pending VRAM profiling.
- Ambiguity threshold operationalisation.
- Whether RL is in scope given compute.
