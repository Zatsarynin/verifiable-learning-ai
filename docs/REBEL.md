# ReBeL — historical research and foundation

Reference: Brown et al., *Combining Deep Reinforcement Learning and Search for Imperfect-Information Games*, NeurIPS 2020. [Paper](https://arxiv.org/abs/2007.13544) · [Meta research](https://ai.meta.com/research/publications/combining-deep-reinforcement-learning-and-search-for-imperfect-information-games/) · [Official repository](https://github.com/facebookresearch/rebel).

ReBeL introduced a framework combining public-belief-state reasoning, search and self-play learning in two-player zero-sum games. It was an important reference in our earlier exploration of poker AI.

## Our historical work

Before obtaining the later author releases, we investigated and reconstructed experimental components inspired by this family of methods, including public-belief-state transitions, range conditioning, Value/Policy training contracts and solver/data consistency. This was an exploration and audit of an independent experimental implementation, not a verified reproduction of Meta's complete poker system.

The official ReBeL repository exposes an implementation for Liar's Dice only, not the complete trained Hold'em implementation. We therefore do not claim to possess or distribute that original poker solver or its trained models.

## Why we separated the tracks

The availability of the authors' VRPO and Gravel supplementary implementations enabled more direct reproducibility work. ReBeL remains a scientific reference and historical learning path. Gravel is the distinct range-conditioned search candidate; VRPO is the currently validated self-play training track.

No historical code, weights or private records are included in this repository.
