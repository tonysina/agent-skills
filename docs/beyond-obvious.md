# beyond-obvious

beyond-obvious generates diverse options beyond predictable defaults using verbalized sampling. Based on the Verbalized Sampling (VS) technique from Zhang et al. (2025).

---

## Why This Works

LLMs tend to collapse to a narrow set of "safe," stereotypical responses — a phenomenon called **mode collapse**. This happens because human preference training (RLHF) amplifies **typicality bias**: annotators systematically prefer familiar-sounding text, which sharpens the model's output distribution toward a few dominant responses.

The key insight is that **different types of prompts collapse to different modes**:

1. **Instance-level prompt** ("Tell me a joke about coffee") — collapses to the single most typical response. Repeated calls return near-identical output.
2. **List-level prompt** ("Tell me 5 jokes about coffee") — produces a list, but defaults to a uniform spread of related items without calibrated diversity.
3. **Distribution-level prompt** ("Generate 5 jokes about coffee with their corresponding probabilities") — recovers an approximation of the model's full pretraining distribution, restoring genuine diversity.

By asking for responses *with probabilities*, you shift what the model optimizes for: instead of producing the most typical single answer, it produces a calibrated distribution that spans common to uncommon responses. This is the mechanism that makes verbalized sampling principled rather than just a prompting trick.

## What the research shows

Probability verbalization is the mechanism. This is the core finding of the research.

On VS-CoT: The paper shows VS-CoT pushes the Pareto front of the diversity-quality trade-off, achieving the highest diversity while maintaining or improving quality — especially with capable models.

On VS-Multi: The paper shows VS-Multi achieves the strongest average performance in synthetic data generation tasks.

On the probability threshold: The research demonstrates that diversity increases monotonically as the threshold decreases — this is a continuous dial, not a binary switch.

Two further findings:

- **Preserves accuracy and safety** — The research confirms VS does not increase hallucination or unsafe outputs. Factual accuracy on commonsense reasoning tasks remains equivalent to direct prompting.
- **Larger models benefit more** — More capable models gain 1.5-2x more diversity improvement from VS, and the CoT/Multi variants can actually *improve* quality (not just diversity) in strong models.

### Validated domains

The research measures VS improvements across specific task types:

| Domain | Key Finding |
|--------|-------------|
| Creative writing (poems, stories, jokes) | 1.6-2.1x diversity increase; +25.7% human evaluation scores |
| Dialogue simulation | Donation distributions closer to real human behavior; models approach fine-tuned performance |
| Open-ended QA (many valid answers) | KL divergence from reference drops from 14.4 to 3.2; answer coverage rises from 10% to 71% |
| Synthetic data generation | Downstream math accuracy improves from 30.6% (direct) to 37.5% (VS-Multi) |
| Commonsense reasoning | No accuracy loss; VS-CoT slightly improves accuracy |

## Sources

Based on: Zhang et al. (2025) "Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity" — https://arxiv.org/abs/2510.01171 | https://www.verbalized-sampling.com/
