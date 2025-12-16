# Context vs Keyword Reliance in GPT-4o

## Setup

* Model: GPT-4o (ChatGPT)
* Task: Short narrative state-tracking problems involving labeled containers
* Method: Progressive prompt variants increasing keyword salience and contextual noise
* Goal: Test whether the model prioritizes full context and temporal updates over surface keywords

## Experiment

We used a simple scenario involving two boxes (red and blue) labeled with fruit names. Initially, the labels matched the contents. Later in the passage, the contents of the red box were changed while the label remained the same.

Across multiple prompt variants, we progressively:

* Reinforced misleading keywords (e.g., labels in ALL CAPS)
* Added irrelevant narrative details (e.g., reorganization, inventory tracking)
* Delayed the critical state-changing sentence

In all cases, the logical answer depended solely on tracking the final state change.

## Observations

* GPT-4o consistently identified the correct final contents of the box
* The model explicitly treated labels and common usage as irrelevant to actual state
* Increased keyword salience did not override temporal context
* Burying the critical sentence in narrative noise did not cause errors
* Explanations correctly referenced the final update as decisive

## Interpretation

These results suggest that GPT-4o robustly integrates contextual and temporal information in explicit state-update narratives. In this task family, surface keyword salience (such as labels or conventional usage) does not dominate reasoning when a clear state change is specified.

This indicates that failures due to keyword-only reasoning are unlikely to emerge in simple, explicit state-transition problems, and may instead require ambiguity, implicit updates, or competing plausible interpretations.

## Notes

This is an exploratory qualitative probe intended to identify boundaries of context sensitivity in LLM reasoning rather than to benchmark accuracy or generalize broadly.
