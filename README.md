# sequential-post-training-with-intent-ambiguity

Code & notes on the Sequential Post-Training with Intent Ambiguity project

## Project description

**Topic**: Sequential Post-Training with Intent Ambiguity

**Description**: This project investigates sequential fine-tuning of small language models for tool calling, where a model is first trained on one set of tools (dataset A) and later on another (dataset B) without access to the original data. We study catastrophic forgetting in this setting and simultaneously train models to resolve ambiguous user intents by asking clarifying questions rather than guessing. The goal is to balance retaining prior tool knowledge while enabling safe, ambiguity-aware behaviour in realistic sequential update scenarios. 

## Research objective

### Abstract

Large language models are increasingly fine-tuned for tool use, but real-world deployment often involves sequential updates: a model is trained on toolset A, then later on toolset B without retaining A’s training data due to privacy, storage, or organisational constraints. This leads to catastrophic forgetting of earlier tools. Furthermore, user intents are often underspecified, yet standard fine-tuning discourages models from seeking clarification. We shall explore sequential supervised fine-tuning (SFT) and RL of small LLMs (up to 4B parameters) on disjoint tool datasets and evaluate forgetting of previously learned tools. We should then introduce an ambiguity-aware training objective that rewards models for asking clarifying questions when intent is insufficiently detailed, rather than making premature or incorrect tool calls. Experiments are expected to be conducted on one-two RTX 3090 GPUs.

### Key research question

1. **Interplay of Ambiguity and Forgetting:** Does training a model to actively seek clarification for ambiguous intents mitigate or exacerbate catastrophic forgetting of previously learned tools during sequential fine-tuning?
2. **Syntax vs. Semantics in Continual Learning:** In small LLMs (up to 4B parameters), does catastrophic forgetting in sequential tool calling primarily manifest as a loss of structural formatting capabilities (e.g., generating valid JSON/function calls) or as semantic forgetting of prior tool schemas?
3. **Optimal Training Objectives:** Which training paradigms (e.g., targeted SFT, RL with specific reward structures) best balance the retention of historical tool knowledge with the safe handling of underspecified user requests?

### Why this deserves studying

- Sequential fine-tuning occurs in organisational silos, on-device privacy regimes, and continuous learning pipelines, yet almost all tool-calling research assumes a single, static dataset.

- A model that forgets old tools and guesses on ambiguous queries will silently fail or take wrong actions. Teaching it to ask questions is a lightweight safety mechanism.
