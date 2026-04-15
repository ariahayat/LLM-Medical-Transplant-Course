# Module 03: Automatic Prompt Optimization for Medical and Transplant AI

This module introduces automatic prompt optimization using a transplant-related multiclass classification task.

## Main Idea

Instead of manually writing one prompt and assuming it is good enough, this module teaches a more systematic approach:

1. define a prompt search space
2. generate candidate prompts
3. evaluate prompts on a development set
4. rank prompts by performance
5. choose the best prompt for downstream use

## Covered Topics

- prompt search space design
- candidate prompt construction
- structured prompt comparison
- label extraction from model outputs
- prompt ranking with a development subset

## Dataset

This module reuses the shared synthetic transplant dataset:

- `transplant_synthetic_patients_100.csv`

## Educational Use

The notebook is designed as a teaching module.  
It includes optional local model inference blocks that can be activated if the learner wants to run real prompt comparisons.

## Next Direction

This module naturally leads into:

- in-context learning
- retrieval-augmented generation
- model evaluation for clinical NLP
