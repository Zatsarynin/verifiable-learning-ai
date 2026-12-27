# Roadmap and compute request

## Next bounded research step

The published VRPO HUNL200 reference reports training for approximately 63 hours on four RTX 5090 GPUs (252 GPU-hours). Our local configuration intentionally uses a much smaller batch and replay capacity; equal iteration counts are not equivalent to equal sample exposure or equal model quality.

Proposed milestones:

1. Verify and preserve the retained 12,300-iteration candidate and correct optimizer/model state.
2. Prepare a reproducible Linux/CUDA environment and a multi-GPU smoke test using the author baseline; benchmark safe scaling, memory and throughput.
3. Run a bounded reference-scale experiment after confirming resources, budget and checkpoint persistence. Compare results with fixed baselines, report confidence intervals and negative results.
4. Build a minimal offline educational hand-review prototype for supported game states, then test it with consent-based adult learner/coach feedback.
5. Evaluate the feasibility of explicit range-conditioned analysis and six-max scenarios separately; do not silently reuse a heads-up policy as a six-max model.

## Compute support

A small GPU allocation or cloud credits would help test the actual multi-GPU performance and run a controlled learning comparison. A preliminary budget of approximately USD 150–250 is a planning target for a short benchmark and reference run on competitive commodity GPU rental; actual cost and duration must be measured and confirmed. We are also interested in research grants supporting reproducible AI evaluation.

## Educational direction

Our proposed educational product focuses on post-session feedback, probabilistic reasoning and explainable uncertainty. The proposed research contribution is a documented methodology for independent verification of learning models. The educational benefits and transfer beyond poker are hypotheses to validate, not outcomes already demonstrated.
