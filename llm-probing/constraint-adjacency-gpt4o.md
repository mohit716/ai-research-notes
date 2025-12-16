# Probing Constraint and Adjacency Reasoning in GPT-4o

## Setup

* Model: GPT-4o (ChatGPT)
* Task: 5-task scheduling with ordering and adjacency constraints
* Method: Incrementally added constraints and observed reasoning behavior
* Goal: Qualitative analysis of reasoning strategies, not benchmarking

## Experiment

We began with a simple partial-order scheduling problem and progressively
introduced adjacency constraints that interacted with previously successful
solutions.

Constraints included:

* Ordering constraints (e.g., A after B, C before D)
* Adjacency exclusions (e.g., D not immediately after B, A not immediately before D)

## Observations

* GPT-4o consistently produced valid schedules
* Explanations were fluent but not proof-complete
* New constraints were handled via local repair of prior solutions
* Single adjacency constraints were handled well
* Interacting adjacency constraints triggered a shift to trial-and-error search
* Final verification steps were reliable; intermediate reasoning was noisy

## Interpretation

These observations suggest that GPT-4o does not maintain an explicit
representation of the full constraint space. Instead, it relies on heuristic
construction and local repair strategies. When such strategies fail due to
interacting constraints, reasoning degrades into inefficient search rather than
structured planning.

## Notes

This is an exploratory probe intended to build intuition and generate hypotheses
for future study.
