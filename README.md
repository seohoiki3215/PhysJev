<div align="center">

# PhysJev

### System One Models Are Efficient Physical World Learners

🚧 **Code and data are coming soon.** 🚧

</div>

---

## Overview

Humans handle most physical situations with fast, intuitive judgments rather than slow, deliberate reasoning.
**PhysJev** brings this idea to multimodal models: it is a **System One model** that chooses among candidate
options directly in latent space instead of generating text, so it answers every question in a single forward pass.

We find that multimodal LLMs already encode substantial physical understanding in their hidden states,
but lose part of it when they turn their decision into text. Deciding directly in latent space keeps this
understanding to the last layer, and makes representations react more strongly to state changes and remember them longer.

## Highlights

- **4B System One model** with bidirectional attention and distance-aware soft labels
- **313K video questions** from 99 sources across five domains (robot manipulation, general video, physical events, human activities, driving), with labels from physical signals and matched controls
- **15 physical understanding benchmarks**: matches or surpasses larger multimodal LLMs, while running up to **1,782× faster** than reasoning models
- **4 goal-conditioned planning tasks**: highest average success rate, above JEPA-based world models and MLLM baselines

## Release Plan

- [ ] Paper
- [ ] Training data construction code
- [ ] Training code
- [ ] Evaluation and planning code
- [ ] Model checkpoints

Watch or star this repository to get notified when the code is released.

## Citation

Citation information will be added when the paper is public.
