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

#### 4a. Tool-calling datasets (A and B)

For each candidate dataset specify:
- Name, source, and URL.
- Number of examples (train / validation / test).
- Tool schema format (JSON, OpenAI function-call format, etc.).
- Domain and tool types covered.
- Why it is a good candidate for the A or B role (i.e. what makes A and B sufficiently disjoint).

Requirements:
- A and B must have non-overlapping tool schemas and domains.
- Each split must be large enough for meaningful fine-tuning (minimum guidance: ≥1 000 training examples per dataset).
- Specify the exact train/validation/test split ratios or sizes.

#### 4b. Ambiguity dataset

The ambiguity dataset will be constructed from scratch. Specify:
- Construction methodology: how ambiguous requests are generated (e.g. LLM-assisted generation, manual authoring, perturbation of existing tool-calling examples).
- Operationalised definition of "ambiguous": precise criteria that determine when a request requires clarification rather than a direct tool call (e.g. missing required argument, multiple plausible tools, underspecified intent).
- Annotation process: who assigns the ground-truth label ("clarification needed" vs. "call directly") and how inter-annotator agreement is measured.
- Format of each example: user request, available tool schemas, expected model response (clarifying question or direct tool call), and the label.
- Target size and train/validation/test split.
- Quality checks: filtering criteria, deduplication, balance between ambiguous and unambiguous examples.

### 5. Experimental setup

#### 5a. Sequential fine-tuning protocol

- Exact sequence: pre-trained base → SFT on A → SFT on B.
- Whether any continual learning baselines are included (e.g. EWC, LoRA replay, joint training upper bound).
- Checkpoint saving strategy.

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

- GPU configuration (number of 3090s, VRAM usage target).
- Estimated wall-clock time per training run.
- Framework: Transformers, TRL, DeepSpeed, etc.

### 6. Evaluation metrics

For each metric specify its formula or reference implementation, and which research question it addresses.

Mandatory metrics:
- **Tool accuracy on A after training on B** — primary forgetting metric.
- **Tool accuracy on B** — acquisition metric.
- **JSON / schema validity rate** — syntactic forgetting metric.
- **Semantic error breakdown** — wrong tool selected, wrong argument name, wrong argument value.
- **Clarification precision / recall** — on the ambiguity test set: fraction of ambiguous requests correctly identified, fraction of unambiguous requests incorrectly flagged.
- **Backward transfer (BWT)** and **Forward transfer (FWT)** — standard continual learning metrics.

Optional but encouraged:
- Perplexity on held-out splits.
- Human evaluation sample for clarification question quality.

### 7. Baselines

List every baseline and its purpose:

| Baseline | Description | Purpose |
|----------|-------------|---------|
| Joint training | Train on A ∪ B simultaneously | Forgetting upper bound |
| Sequential SFT (no replay) | Train on A then B, no ambiguity objective | Forgetting lower bound |
| Sequential SFT + ambiguity | Add ambiguity objective | Main experimental condition |
| RL fine-tuning (if feasible) | RL stage after SFT | RQ3 |

### 8. Open questions

List any decisions not yet made that must be resolved before or during execution, with a reference to the task ID where they will be resolved. Examples:
- Final model selection pending VRAM profiling.
- Ambiguity threshold operationalisation.
- Whether RL is in scope given compute.
