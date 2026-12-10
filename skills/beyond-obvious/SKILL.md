---
name: beyond-obvious
description: >
  Technique to generate diverse options beyond predictable defaults using
  verbalized sampling. Use when users want varied alternatives, different
  approaches, creative ideas, or a spectrum from mainstream to unconventional.
  Triggers include "give me options," "what are different ways," "alternatives,"
  "brainstorm," "explore approaches," "beyond the obvious," "creative ideas,"
  "diverse responses," "avoid the generic," "verbalized sampling," "mode
  collapse," or any request where showing range from common to uncommon adds
  value. Also use for synthetic data generation, dialogue simulation, or
  open-ended questions with many valid answers. Do NOT use for factual questions
  with one correct answer, math, or debugging.
metadata:
  version: 1.0.3
---

# Beyond Obvious — Verbalized Sampling for Diverse Output

Generate diverse options across the full probability spectrum rather than defaulting to the single most predictable response.

## When to Use This Technique

**Use when:**
- Multiple valid responses exist (creative, strategic, or open-ended tasks)
- User wants options, alternatives, or variety
- Avoiding predictable outputs matters
- Exploring different angles, approaches, or framings
- Brainstorming or ideation
- Simulating realistic human variation in dialogue
- Generating diverse synthetic data
- Answering open-ended questions with many valid answers

**Do NOT use when:**
- One correct answer exists (factual questions, math, debugging)
- User explicitly wants a single best recommendation
- Speed matters more than diversity

## The Technique: Three Variants

Verbalized sampling has three variants. Choose based on the task.

### VS-Standard (Default)

Generate k responses with explicit probabilities in a single pass. This is the simplest and fastest variant.

**Internal process:** For each response, estimate the probability that this response would be generated relative to the full distribution of possible responses. Produce responses spanning from common (higher probability) to uncommon (lower probability).

**Best for:** Most tasks — quick ideation, brainstorming, generating alternatives, any situation where you need a spread of options efficiently.

### VS-CoT (Highest Quality + Diversity)

VS-Standard with the distribution shaped by the dimensions of variation: what makes responses differ from each other, what the obvious answers are, and what lies beyond them.

**Internal process:** First reason about the space of possible responses: what axes of variation exist? What would most people say? What's genuinely different? Then generate k responses with probabilities informed by this reasoning.

**Best for:** Creative writing, complex strategic questions, tasks where quality matters as much as diversity.

### VS-Multi (Maximum Diversity)

Multi-turn generation: produce k responses with probabilities, then generate additional rounds of k responses that deliberately differ from previous ones.

**Internal process:** Generate a first set of k responses with probabilities. Then, considering what you've already generated, produce another set of k responses that explore different territory — different angles, tones, framings, or creative directions not yet covered.

**Best for:** Synthetic data generation, exhaustive exploration, comprehensive coverage of an answer space, any task where you need maximum diversity across many options.

### Choosing a Variant

| Situation | Use | Why |
|-----------|-----|-----|
| Quick brainstorm, simple ideation | VS-Standard | Fast, good diversity |
| Creative writing, complex strategy | VS-CoT | Best diversity-quality balance |
| Need 10+ diverse options | VS-Multi | Prevents repetition across batches |
| Synthetic data, exhaustive coverage | VS-Multi | Maximum diversity |
| User asks for "a few ideas" | VS-Standard | Matches the lightweight request |
| User asks for "really creative/unusual ideas" | VS-CoT with tail sampling | Combines reasoning with low-probability filtering |

## Diversity Tuning

Unlike temperature (which is a blunt instrument), verbalized sampling offers **fine-grained diversity control** through the probability threshold — a value you set in your internal process that filters which part of the distribution you sample from.

| Threshold | Diversity Level | Use When |
|-----------|----------------|----------|
| Full distribution (no filter) | Moderate | Balanced overview of common and uncommon options |
| Below 0.10 (10%) | Good | Default for most creative tasks — filters out the most obvious responses |
| Below 0.01 (1%) | High | User wants genuinely unconventional ideas |
| Below 0.001 (0.1%) | Maximum | Pushing boundaries; may trade some coherence for novelty |

**Important:** Verbalized sampling is orthogonal to temperature. The two work through different mechanisms and can be combined. VS controls *which part of the distribution* you sample from; temperature controls *how sharp or flat* the distribution is. Using both together pushes the diversity-quality trade-off further than either alone.

## Presenting Results to Users

**Acknowledge the technique naturally when helpful:**
- "I'll give you options across the spectrum from mainstream to creative"
- "Here are 5 approaches ranging from common to unconventional"
- Brief mentions keep users informed without being heavy-handed

**Show probabilities in readable formats:**
- Parenthetically: "HIPAA-compliant data visualization dashboards (8%)"
- As a simple table with a probability column
- With contextual grouping: "Common approaches:" / "Creative alternatives:"

**Make diversity visible:**
Probability percentages signal the spectrum from high-probability (common, safe) to low-probability (creative, unconventional). Users can see where each option falls.

**Keep formatting natural:**
Present options in plain language — prose, simple lists, or tables. Avoid XML tags or JSON formatting unless the user specifically requests structured data.

## Parameters

| Parameter | Default | Range | Notes |
|-----------|---------|-------|-------|
| Number of options (k) | 5 | 3-20 | Higher k = broader coverage. Quality may degrade above 7-10 in a single pass; use VS-Multi for more. |
| Probability threshold | 0.10 | 1.0 to 0.001 | Lower = more unconventional. No filter (full distribution) for balanced spread. |
| Variant | VS-Standard | Standard / CoT / Multi | Match to task complexity and diversity needs. |

## Key Principles

1. **Probability verbalization is the mechanism** — Asking for responses *with probabilities* is what shifts the model from mode-collapsed to distribution-level output. Simply listing options doesn't achieve the same diversity.
2. **Diversity tuning is continuous** — The probability threshold is a dial from conservative to creative. Adjust it to the task rather than treating it as on/off.
3. **Orthogonal to temperature** — VS and temperature work through different mechanisms. Temperature is a request setting outside this skill's control (and not accepted on every model), so get diversity from the prompt: variant and threshold.
4. **Natural presentation matters** — Show probabilities in readable formats (percentages, contextual grouping) rather than code-like structures.

## Examples and References

- See `references/examples.md` for practical examples across use cases, showing how to present results naturally
- See `references/variants.md` for detailed guidance on each VS variant, including the prompt templates validated in the research
- See `references/theory.md` for deeper explanation of mode collapse, typicality bias, and the theoretical foundation
