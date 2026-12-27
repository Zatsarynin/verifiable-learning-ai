# Research validation principles

A model update or lower training loss is not evidence of stronger play. Each experimental change should have a stated objective, baseline, numerical contract, resource budget and an independent acceptance gate.

## Technical checks

1. Confirm legal actions, masks, observations and private-information boundaries.
2. Trace the data from simulated environments through rollout/replay, Q-targets, losses, optimizers and updates.
3. Verify saved model, optimizer and moving-average state on reload. Preserve a canonical active model and a rollback version separately from experimental candidates. The current VRPO checkpoint does not retain the replay buffer or random-number-generator state; reload equivalence therefore does not imply bitwise equivalence to uninterrupted training.
4. Check for numerical equivalence before admitting a same-math optimization. If arithmetic or learning dynamics change, treat the result as a separate experiment.
5. Measure full-pipeline throughput, GPU energy, host/GPU memory and warm-up behavior, not an isolated microbenchmark or utilization percentage.
6. Evaluate candidate policies on predefined mirrored deals against fixed baselines; report confidence intervals and non-inferiority results separately from claims of improvement.
7. Reject unsupported scenarios and preserve a clear statement of which properties were not tested.

## What our evidence does not prove

The local model is not yet a certified GTO strategy. The observed performance of individual checkpoints may vary by opponent and evaluation sample. A technical PASS, an improvement against a prior checkpoint, or 6.77% more throughput does not establish exact exploitability, broad strategic superiority, or parity with published author results.

## Reproducibility and privacy

Actual model states, complete private evidence and third-party source are held apart from this portfolio. Future public experimental materials should use synthetic data, reviewed original test code, precise configuration/provenance and clearly licensed artifacts. No external data or credentials are required for reading this repository.
