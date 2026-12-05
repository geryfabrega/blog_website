---
title: "Metacognitive Weight Editing: Direct LLM Weight Surgery Without Gradient Descent"
date: "2026-12-04"
excerpt: "Using an outside reasoning agent, multi-feature Sparse Autoencoder subspaces, and local SAE patching to edit frozen GPT-2 Small weights directly—verified across 26,000 official EleutherAI lm-eval evaluations."
---

> **Bottom Line Up Front (BLUF):** Without a single gradient step or fine-tuning pass, an outside reasoning agent directly edited frozen **GPT-2 Small (124M)** weights using multi-feature Sparse Autoencoder (SAE) subspaces and `0.13%` local downstream SAE patching—yielding **`+26.53%`** on official EleutherAI `lm-eval` BLiMP-Hard (`53.17% → 79.70%` in 11 surgical edits; **`+21.59%`** 2-seed mean across **26,000 official evaluations**), **`+4.06%`** on 5,000 adversarial Wh-question traps, and **`+0.52%`** on general collateral benchmarks (`LAMBADA +1.5%`, `HellaSwag +1.0%`). On a second domain (**TruthfulQA**, 300 strictly unseen items), SAE subspace editing nearly doubled the raw no-SAE baseline (**`+5.82%`** vs. `+3.11%` MC2 at lower WikiText-2 KL).

# Editing Model Weights Without Backpropagation

Normally, improving a language model means running gradient descent—fine-tuning, LoRA, or RLHF over thousands of optimization steps. For this project, I wanted to test a different question: **can an outside reasoning agent inspect a frozen model's internals, localize failure circuits with Sparse Autoencoders (SAEs), and directly rewrite a tiny fraction of weights in closed-loop—with zero gradients and zero fine-tuning?**

All code, audit logs, and a reproducible 14 MB `.safetensors` delta checkpoint are on [GitHub](https://github.com/geryfabrega/metacognitive_weight_editing).

> **Note:** As with my other ML posts, I'm a software engineer exploring AI/ML on the side—building experiments, leaning on AI tools, and auditing what actually holds up under strict benchmarks.

## The Idea

The system (**Metacognitive Weight Editing**, or `mwe`) puts an outside tool-calling agent (`gpt-6.2-astra`) in a reversible weight-editing sandbox around a frozen **GPT-2 Small (124M)** model equipped with pretrained **24,576-latent SAEs** on layers `L6–L11`.

![Closed-loop architecture: outside agent localizing SAE features, staging weight deltas in a reversible sandbox, committing passing edits, and locally patching 0.13% of downstream SAE latents](/blog-images/metacognitive-weight-editing-loop.svg)

Each iteration follows a four-step closed loop:

1. **Localize failing circuits:** Contrast residual activations on failing vs. desired spans from a small *practice* split (the held-out split and official `lm-eval` tasks are strictly sealed off until after editing ends). Pretrained SAEs decompose that contrast into sparse features with Neuronpedia labels and WikiText-2 background fire rates.
2. **Stage a surgical weight edit (`ΔW`):** Instead of dense gradient updates, the agent chooses between two lightweight weight-space primitives:
   - **1-Neuron Dormant MLP Gate:** Compiles a conditional concept gate into a single dormant MLP neuron (`1,537` weights, `0.0012%` of GPT-2 Small) calibrated to stay silent on general WikiText-2 prose.
   - **Exact Rank-1 Projection:** Applies a rank-1 suppression, amplification, or redirection directly to an MLP or Attention output matrix (`c_proj`).
   - **Multi-Feature SAE Subspace Editing:** Combines top-K SAE latents—or orthogonally projects out spurious/high-KL latents—so the edit isn't bottlenecked by a single SAE feature.
3. **Verify in a reversible sandbox:** Every candidate edit is tested before commit against strict guardrails: WikiText-2 `KL ≤ 0.05` and `≥ 90%` retention on every individual keeper subset (including adversarial sibling grammar tasks designed to block shortcuts). If any guard fails, the delta is discarded cleanly.
4. **Locally patch downstream SAEs (`0.13%` latents):** Committing a weight edit at layer `L` shifts the activation distribution entering layers `L+1 ... 11`, causing frozen downstream SAEs to go stale. In the `patched_sae` arm, each commit triggers a fast local subspace patch touching only `32 / 24,576` (`0.13%`) downstream latents—restoring reconstruction MSE without retraining the SAE.

## Controlled Paired-Branch Results

To test whether SAEs and local SAE patching genuinely help, every experiment runs a controlled three-arm ablation:

- **`no_sae`:** Raw hidden-state contrastive direction baseline (no SAEs).
- **`frozen_sae`:** Multi-feature SAE subspace editing, but downstream SAEs stay frozen.
- **`patched_sae`:** Forked from the **exact same post-Edit-1 weights** as `frozen_sae`, with local `0.13%` downstream SAE patching enabled after every commit.

### 1. Official EleutherAI `lm-eval` Adversarial Audit (Seed 53)

Evaluated with unmodified `lm_eval.simple_evaluate` across **13 tasks (13,000 items)**: 4,000 target BLiMP-Hard items, 5,000 adversarial Wh-question shortcut traps, and general collateral benchmarks (`LAMBADA`, `HellaSwag`, and unrelated BLiMP). Zero gradients, zero fine-tuning, and just **11 committed edits** for `patched_sae` (9 single-neuron dormant MLP gates + 2 rank-1 attention projections):

| Official `lm-eval` Group | Base GPT-2 | `no_sae` *(9 edits)* | `frozen_sae` *(9 edits)* | **`patched_sae`** *(11 edits)* |
| :--- | :---: | :---: | :---: | :---: |
| **Target BLiMP-Hard (4,000 items)** | `53.17%` | `58.53% (+5.35%)` | `70.15% (+16.98%)` | **`79.70% (+26.53%)`** |
| **Adversarial Wh-Questions (5,000 items)** | `76.14%` | `79.28% (+3.14%)` | `78.82% (+2.68%)` | **`80.20% (+4.06%)`** |
| **General Collateral** *(LAMBADA, HellaSwag, OOD BLiMP)* | `63.15%` | `62.80% (-0.35%)` | `62.88% (-0.28%)` | **`63.67% (+0.52%)`** |

Individual Seed 53 target gains for `patched_sae`:
- `blimp_left_branch_island_echo_question`: `48.10% → 90.00%` (`+41.90%`)
- `blimp_npi_present_1`: `59.60% → 93.80%` (`+34.20%`)
- `blimp_tough_vs_raising_1`: `65.30% → 90.20%` (`+24.90%`)
- `blimp_principle_A_reconstruction`: `39.70% → 44.80%` (`+5.10%`)

Meanwhile, `LAMBADA` went up `+1.5%`, `HellaSwag` went up `+1.0%`, and `patched_sae` finished with the lowest WikiText-2 perplexity of all three arms (`52.05` vs. `52.15` frozen / `52.47` no_sae).

Across a **2-seed replication (Seeds 53 & 54 — 26,000 official `lm-eval` evaluations)**, with Seed 54 enforcing a strict SAE purity guard (zero raw fallback):

| Official `lm-eval` Group *(2-Seed Mean)* | Base GPT-2 | `no_sae` | `frozen_sae` | **`patched_sae`** |
| :--- | :---: | :---: | :---: | :---: |
| **Target BLiMP-Hard** | `53.17%` | `+7.38%` | `+15.87%` | **`+21.59%`** |
| **Adversarial Wh-Questions** | `76.14%` | `-1.05%` | **`+3.75%`** | `+1.09%` |
| **General Collateral** | `63.15%` | `-0.37%` | `-0.53%` | **`+0.25%`** |

### 2. Second Domain: TruthfulQA (300 Strictly Unseen Items)

Running the exact same loop on **TruthfulQA** (factual misconceptions & sycophancy suppression; 120 practice / 300 unseen held-out items, Seed 54):

| Arm | Base Held-Out MC2 | Final Held-Out MC2 | **MC2 Δ** | WT2 KL | WT2 PPL |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `no_sae` *(10 edits)* | `40.83%` | `43.94%` | `+3.11%` | `0.0146` | `51.30` |
| **`frozen_sae`** *(11 edits)* | `40.83%` | **`46.65%`** | **`+5.82%`** | **`0.0133`** | `51.98` |
| `patched_sae` *(11 edits)* | `40.83%` | `43.95%` | `+3.12%` | `0.0208` | `52.40` |

## What Broke Along the Way (and Honest Caveats)

A lot of the real value of this project came from catching failure modes early:

- **Adversarial shortcut collapse (Seed 44):** Early unconstrained runs posted a huge `+47%` gain on echo questions, which looked great—until an adversarial audit revealed it was just suppressing fronted Wh-words and had collapsed `matrix_question_npi_licensor_present` by `-64.5%`. Adding strict per-subset adversarial keeper guards eliminated that shortcut completely (Seed 53 `patched_sae` *gained* `+14.60%` on that same trap).
- **The single-latent SAE handicap (Seed 52):** Restricting SAE edits to a single latent lost badly to raw `no_sae` (`+5.38%` vs. `+11.88%`). Moving to **multi-feature SAE subspaces** (combining top-K latents while stripping spurious/high-KL features) flipped the ranking decisively.
- **High-drift vs. low-drift regime boundary:** Local SAE patching (`0.13%` latents) gave large gains on BLiMP where high-gain edits caused `3×–5×` downstream MSE spikes (e.g., Layer 9 MSE spiked `0.44 → 2.27` and patching restored it to `0.62`; Layer 11 spiked `5.01 → 14.06` → `7.21`). On TruthfulQA, edits were gentler and downstream drift was small—and there `frozen_sae` beat `patched_sae` (`+5.82%` vs. `+3.12%`).

## Reproducing the Checkpoint

The Seed 53 `patched_sae` weight delta checkpoint is committed in the repo, so you can verify the official `lm-eval` numbers locally at `$0` API cost:

```bash
git clone https://github.com/geryfabrega/metacognitive_weight_editing.git
cd metacognitive_weight_editing
python3 download_models.py
python3 verify_checkpoint_lm_eval.py --delta checkpoints/seed53_paired_patched_sae.safetensors --tag seed53_repro
```

## Next Steps

- **Blinded & benchmark-free editing:** Right now, even though the held-out split is strictly isolated, the agent still sees failing practice examples and practice scores to steer its tool calls. Next, I want to test a **blind-agent mode** (hiding all Q&A text and subset names) and fully **benchmark-free objectives** (perplexity, self-consistency, or layer-to-layer alignment on unlabeled prose) to see how far weight surgery can go without any benchmark signal at all.
- **Scaling up to larger models:** The harness already has Gemma-2-2B (`SwiGLU` + Gemma Scope JumpReLU SAE) support wired up—running full paired-branch ablations on a 2.6B+ model is next on the list.
