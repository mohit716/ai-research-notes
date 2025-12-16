# Prompt Compression and Reasoning Robustness in GPT-4o

## Setup

* Model: GPT-4o (ChatGPT)
* Task: Classic three-switches and one-lamp reasoning puzzle
* Method: Progressive prompt compression (full prompt → medium → heavily compressed)
* Goal: Observe how reasoning quality and explanation detail change as instructional scaffolding is removed

## Experiment

We evaluated GPT-4o on the same underlying reasoning task using three prompt variants:

1. **Full prompt** with explicit instructions and request for explanation
2. **Medium compression** with reduced wording and no explicit explanation request
3. **Heavy compression** with minimal context and no guidance on explanation style

The correct solution requires using both the light state (on/off) and residual heat of the bulb to infer which switch controls the lamp in a single visit.

## Observations

* GPT-4o produced the correct solution across all three prompt variants
* The key insight (using bulb heat in addition to light) was preserved even under heavy compression
* Explanation length decreased slightly with compression, but logical completeness remained intact
* All three switches were consistently and correctly accounted for
* No heuristic shortcut or incomplete reasoning was observed, even in the most compressed prompt

## Interpretation

These results suggest that GPT-4o’s internal representation of well-known reasoning patterns is robust to significant prompt compression. For this task family, removing instructional scaffolding did not degrade either correctness or explanatory coherence.

This indicates that prompt compression does not necessarily lead to reasoning collapse when the underlying problem structure is strongly encoded. Degradation, if it occurs, may depend more on novelty, ambiguity, or competing interpretations than on prompt length alone.

## Notes

This is an exploratory qualitative probe intended to understand the relationship between prompt verbosity and reasoning quality, not to benchmark accuracy or generalize across task types.
