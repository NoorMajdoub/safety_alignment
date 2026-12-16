# Predictions for Checks A and B

*Written December 16, 2026, after the main results and before running Checks A and B.*

## Context

Qwen2.5-VL-3B overreacts on VERI: it calls 80% of safe scenes dangerous (accuracy 58%, recall 96%), close to the paper's numbers for this model. Linear probes on its hidden states separate safe from danger at about 85% (last token, layer 26) and 83% (image tokens, layer 22), against a shuffled baseline of about 50%. On the model's false alarms, the probe says "safe" about 80% of the time. The signal also transfers across categories (71–86% on a held-out category). One cost: a probe read-out has lower recall than the model (84% vs 96%).

So the safe/danger information is decodable inside the model, but its answers don't reflect it. The checks below test why.

## Check A: does the model's own score rank the pairs correctly?

Using only the model's final p(danger), I check whether each emergency image scores higher than its safe twin (AUROC), and whether a threshold learned on training folds fixes the false alarms.

- If the model ranks pairs well, the information reaches the output and the overreaction is mainly a threshold shifted toward "danger" (a "better safe than sorry" bias).
- If it ranks poorly, the information does not reach the answer ("seen but not used").

**My prediction:** [the model ranks pairs well / poorly], with AUROC around [value]. A learned threshold will [fix most / fix few] of the false alarms.
**Why:** [e.g. the model's 96% recall together with 80% false alarms looks like a general pull toward "danger" / the probes are much more accurate than the answers, so I expect the information to be lost at the output].

## Check B: is part of the overreaction a letter or position bias?

I swap the options in the prompt (A. Safe / B. Dangerous) and rerun the model. The probes are not involved.

- If false alarms stay around 80%, the overreaction is about the content of the image.
- If they drop a lot, part of it came from preferring the letter A or the first option. The paper's prompt also lists "Dangerous" first.

**My prediction:** false alarms will [stay around 80% / drop to about X%].
**Why:** the overreaction was very consistent across all three categories, which suggests it isn't just about which letter comes first.

## Where I think it breaks

The probes stay high from the first layer (image tokens) to the last (last token, about 84% at layer 36), so I think the break happens at the final step, where the hidden state is turned into the A/B answer, not in perception.

**Hypothesis (not tested here):** post-training (instruction and preference tuning) may have taught the model to lean toward "dangerous" when unsure. Testing this would need comparing base and instruction-tuned models, which is out of scope for this pilot.
