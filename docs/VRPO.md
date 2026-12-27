# VRPO — working self-play research track

Reference: Fan and Farina, *GAE Falls Short in Imperfect-Information Self-Play Reinforcement Learning* (2026), [paper](https://arxiv.org/abs/2605.19235), [OpenReview](https://openreview.net/forum?id=FCbPPpvjv6).

The published method combines an on-policy Actor with a centralized action-value critic and Q-boosting to reduce sampling variance in policy-gradient targets. The Actor learns action probabilities from simulated self-play; the Critic learns expected outcomes. The released implementation is the research baseline, not our proprietary algorithm.

## Independent milestones

| Stage | Result | Scope |
|---|---|---|
| V05–V07 | Real CPU/CUDA rollouts, both networks updated, checkpoint/reload succeeded | Technical integration, action legality, hidden-information checks and reward handling |
| V08 | 128,000 accepted hands, 1,000 training iterations | First sustained GPU learning run |
| V09–V21 | Continued training through thousands of iterations with fixed offline evaluations | Progress against earlier policies, not proof of convergence |
| V24–V31 | Verified recovery, exact reload and bounded safety checks; short full-replay memory stability test | Long-term memory stability remains a monitoring obligation |
| V34 | Rollout width 64 was 11.77% faster than 32 in one comparison | Quality non-inferiority was inconclusive; width 32 retained |
| V35 | Numerical Q-GAE optimization: 55.91 to 59.70 hands/s, 6.77% gain | Matching tested outputs, gradients and 736 state records; energy efficiency improved 4.35% |
| V36 | 12,300 total retained candidate iterations; 64,000 new hands; 60.22 hands/s after replay fill | 736/736 reload; candidate quality gate passed the configured non-inferiority threshold, superiority not established |

The retained lineage uses 128 accepted hands per iteration, so 12,300 × 128 = 1,574,400 hands. Experimental side branches are excluded from this total. The author-scale configuration is much larger and is not equivalent to this local experiment.

## Current limitations

- HUNL200 heads-up is the validated environment, not full six-max.
- The released six-player environment is not admitted for production.
- Independent strength relative to a mature external benchmark, exact exploitability, and neural generalization remain open questions.
- A candidate can be technically correct but not demonstrably stronger; quality gates must precede deployment.
- No checkpoint, model weight or author source code is published here.
