# Gravel — range-conditioned search research track

Reference: Mohammadpour et al., *A Regularization-Based Approach to Public Belief State Search for Adversarial Games*, NeurIPS 2026. [Author project page](https://sobhan.info/gravel/) · [OpenReview](https://openreview.net/forum?id=RIlBGF1FLf).

Gravel is a regularization-based approach to public belief state search. It is a distinct architecture from VRPO. We study its search machinery in order to investigate explicit range-conditioned decision evaluation on completed hands.

## Independent status

- The author supplementary archive and its 116 source files were inventoried and verified locally.
- An independent candidate Linux build and CPU review confirmed 21/21 author C++ tests and 54/54 additional CPU checks.
- A CPU-only synthetic-solver training, optimizer, checkpoint and resume workflow passed scoped verification.
- GPU-dependent tests, CUDA kernels on real RTX 3070 hardware, actual integrated GPU training and model strength remain unverified.
- The supplied archive did not include trained neural-network weights. A discrepancy in HUNL gradient-step configuration (32 versus 64 in the paper-derived interpretation) remains unresolved.

The current candidate is kept separate from historical experimental code. It is not a production solver. We will not claim the result of the published Gravel model as our own result, nor ship the author's archive or weights through this portfolio.

The authors' separately published performance optimization work on entropy-regularized subgame solving is also a reference for our review. [ScaleOPT 2025 paper](https://openreview.net/pdf/6a889daca23f6fc6be6221db62cfe98252612bb9.pdf).
