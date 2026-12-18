# Seen but not used? Probing VLM overreaction on VERI

This is the pilot study for the AIM Safety Fellowship application (Dec 2026), building on *Better Safe Than Sorry? Overreaction Problem of Vision Language Models in Visual Emergency Recognition* (Choi et al., WACV 2026).

**Question.** When a vision-language model calls a safe scene an emergency (a false alarm), does its own internal state still encode that the scene is safe?

**Setup.** Qwen2.5-VL-3B-Instruct on VERI (200 synthetic images: 100 emergency / safe pairs across 3 categories). The model answers "dangerous or safe? A/B", and its answer is read from the A/B logits. Linear probes are trained on hidden states at every layer (image tokens and last token), with 5-fold cross-validation split by pair.

## Results

| | Value |
|---|---|
| Model (replication) | precision 0.545, recall 0.96, false alarms 80% (paper: 0.510 / 1.000) |
| Best probes | 85% accuracy (last token, layer 26), 83% (image tokens, layer 22); shuffled baseline about 50% |
| Probe on the model's false alarms | says "safe" 82.5% of the time (95% CI 73.5–90%) |
| Probe as a read-out | false alarms 14% vs 80%, recall 0.84 vs 0.96 |
| Check A: model's own score | AUROC 0.78 vs probes 0.91; emergency ranked above its safe twin in 85% of pairs; learned threshold cuts false alarms 80% → 27% |
| Check B: option order swapped | false alarms 80% → 62%; 62 safe scenes flagged in both orders |
| Leave-one-category-out | 71–86% on an unseen category vs 57–59% for the model |

**Takeaway.** The overreaction has three parts: an option-order effect, a decision threshold shifted toward "danger", and safe/danger information in the model's internal states that its answers don't use.

![Probe accuracy by layer](figures/fig1_layer_probes_Qwen2.5-VL-3B-Instruct.png)

## Limitations

This experiment tested one model; 200 synthetic images; the swap changes letter and position together; the best layer is chosen on the same folds; probes and the learned threshold use labels while the model answers zero-shot; the prompt asks for the letter only, unlike the paper.

## How to run

Open `veri_probe_pilot.ipynb` in Google Colab with a T4 GPU and run all cells. Results are written to `results/` and `figures/`. Predictions for the two checks were written beforehand in `PREDICTION.md`.


*Code was developed with AI assistance; the research question, analysis and interpretation are my own*
