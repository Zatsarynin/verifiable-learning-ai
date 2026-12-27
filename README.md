# Verifiable Learning AI

**Independent research portfolio | Reinforcement learning, game theory, and reproducible model evaluation**

Maintainer: [Dmytro Zatsatynin](https://github.com/zatsarynin), independent AI developer.

We are investigating how AI learns sequential decisions under uncertainty, and how to verify that an apparent training improvement is real. Poker is an initial imperfect-information research environment. The planned product is an offline educational hand-history analyzer for adult learners and coaches, not real-time assistance or automated wagering.

## Research tracks

| Track | Purpose | Current independently reviewed status |
|---|---|---|
| [VRPO](docs/VRPO.md) | Search-free self-play reinforcement learning | Working CPU/GPU training proof of concept; 12,300 iterations on the retained candidate lineage |
| [Gravel](docs/GRAVEL.md) | Public-belief-state search and range-conditioned reasoning | Author supplement reviewed; CPU-only validation; GPU end-to-end training pending |
| [ReBeL](docs/REBEL.md) | Historical reference for belief-based search and self-play | Research reference and prior experimental reconstruction, not the original trained Hold’em system |

These are separate research tracks, not interchangeable models or a single tested product. The papers and their algorithms belong to their respective authors; the portfolio documents our independent implementation, validation and engineering work.

## Verified technical milestones (December 2026)

- **1,574,400** simulated heads-up hands on the retained VRPO candidate lineage (12,300 iterations × 128).
- **5,399,298** trainable parameters across Actor and Q-Critic, excluding the moving-average Actor.
- **6.77%** measured end-to-end throughput improvement from a numerically equivalent Q-advantage calculation change in a controlled four-block comparison.
- **60.22** hands/s after replay warm-up on one RTX 3070 in the subsequent sustained validation run.
- **736/736** verified model/optimizer/EMA state records upon checkpoint reload.
- Independent mirrored-deal evaluation and confidence intervals; no claim that our current strategy equals author-reported strength, reaches Nash equilibrium or generalizes to six players.

[Measurement and evaluation methodology](docs/VALIDATION.md) · [Roadmap and compute needs](docs/ROADMAP.md) · [Sources](docs/REFERENCES.md)

## Product vision

An offline educational workflow that reconstructs completed game states, evaluates supported decisions using a validated model or reference solver, presents uncertainty and recurring patterns to learners and coaches, and expressly rejects unsupported scenarios. The initial prototype is heads-up; range-conditioned and six-max analysis require independent work.

## Open to Collaboration & Research Support

I welcome collaboration with researchers, engineers and partners interested in advancing reproducible AI learning and offline poker analytics. GPU compute access, technical expertise, and research funding are particularly valuable in accelerating independent experiments and validation. If you share this vision, let’s connect.

[Start a discussion on GitHub](https://github.com/Zatsarynin/verifiable-learning-ai/issues)

## Scope of this repository

This is a documentation and research portfolio; it is **not a distribution of the trained model or third-party source**. No weights, checkpoints, raw hand histories, secrets, or author archives are included. Results are summarized from local validated experiment reports, not a fully reproducible public training package. The numerical summaries are not substitutes for raw evidence or independent replication.
