# human-narrative

human-narrative audits writing for AI-elevated narrative patterns and guides structural rewrites to make it read as human-authored.

## Source

All 30 core features come from Russell et al. (2026), *StoryScope: Investigating idiosyncrasies in
AI fiction*, COLM 2026, arXiv:2604.03136v6.

Table 14 lists the 20 AI-characterizing features. Table 15 lists the 13 human-characterizing
features. That sums to 33 rows over 30 distinct features, because **Reference Explicitness**,
**Subplot Integration**, and **Dominant Emotional Expression** each appear on both sides with
a different option value elevated. Table 16 reproduces all of them with means and gaps.

## Corpus and detection results

- **Corpus.** 10,272 human-written short stories extracted from Books3 short-story
  anthologies — published literary fiction — each paired with five LLM retellings of the same
  prompt (Claude, DeepSeek, Gemini, GPT, Kimi). 61,608 stories, **~5,000 words each** (mean
  target 6,242 / median 5,000), 304 extracted features per story.
- **Detection.** The full 257-feature narrative model reaches **93.2% macro-F1**. The **30
  core features this skill uses reach 84.8%** — slightly below style-only features (85.8%)
  and well below raw-text baselines (TF-IDF+XGBoost 99.7%, ModernBERT 99.9%). The core set's
  contribution is interpretability and edit-robustness, not raw detection power.
- **Robustness (§4.2).** After LAMP span-level artifact rewriting on 278 Gemini stories, the
  narrative model still detects them at **93.9% macro-F1 vs 95.5% unedited — a 1.6-point
  drop.** This is the result that justifies a structural skill separate from `humanizer`.
- **Feature tables.** Table 14 (20 AI-characterizing features), Table 15 (13
  human-characterizing), Table 16 (all 30 with human/AI means and gaps).

## Means and gaps (Table 16)

**Gap = Human − AI throughout.** Negative gaps are AI-elevated. The AI column averages
across all five models. Scales: `%` prevalence, `L` 1–5 Likert mean, `o` ordinal mean over
integer codes. ○ marks the eight features the skill uses as corroborators only.

### AI-elevated: Thematic over-determination — cluster A

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Thematic Explicitness & Moralizing | L | 3.28 | 3.94 | −0.65 |
| Moral / Philosophical Weighting | L | 3.26 | 3.68 | −0.42 |
| Thematic Unity | L | 4.41 | 4.74 | −0.33 |
| Narratorial Thematic Commentary → yes | % | 52% | 77% | −25 |
| Dialogue Function → philosophical debate | % | 34% | 59% | −25 |
| Reference Explicitness → implicit echoes | % | 50% | 72% | −22 |

### AI-elevated: Sensory and embodied performativity — cluster B

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Dominant Emotional Expression → embodied | % | 38% | 81% | **−42** |
| Setting as Psychological Mirror | L | 3.58 | 4.07 | −0.49 |
| Environmental & Ecological Emphasis | L | 2.83 | 3.21 | −0.38 |
| Sensory Modalities → olfactory | % | 57% | 82% | −26 |
| Sensory Density | L | 3.66 | 3.93 | −0.26 |
| Depth of Interior Access | L | 3.67 | 3.93 | −0.26 |

### AI-elevated: Structural streamlining — cluster C

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Causal Chain Continuity | L | 3.92 | 4.20 | −0.28 |
| Spatial Granularity Level ○ | o | 2.27 | 2.53 | −0.26 |
| Agency in Resolution → protagonist choice | % | 46% | 69% | −23 |
| Character Introduction → external description | % | 30% | 52% | −22 |
| Subplot Integration → no subplots | % | 57% | 79% | −22 |
| Mode of Resolution → internal understanding | % | 27% | 47% | −21 |
| Pre-Threat Character Investment ○ | L | 2.76 | 2.99 | −0.23 |
| Opening Spatial Grounding ○ | o | 2.12 | 2.33 | −0.20 |

### Human-elevated: Intertextual richness — cluster F

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Intertextual Strategy → explicit named reference | % | 47% | 24% | +23 |
| Reference Explicitness → balanced mix | % | 37% | 16% | +21 |

### Human-elevated: Reader engagement — cluster E

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Fourth-Wall Permeability | o | 0.67 | 0.39 | +0.28 |
| Frequency of Direct Reader Address | o | 0.28 | 0.07 | +0.21 |

See "How the reader engagement features were measured" below.

### Human-elevated: Temporal complexity — cluster D

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Depth of Recontextualization After Surprise | L | 3.28 | 2.95 | +0.34 |
| Degree of Chronological Discontinuity | L | 2.40 | 2.12 | +0.28 |
| Nonlinear Framing for Delayed Disclosure | L | 1.96 | 1.68 | +0.28 |
| Anachrony Intensity | L | 2.58 | 2.31 | +0.27 |

### Human-elevated: Narrative diversity — cluster G

| Feature | Scale | Human | AI | Gap |
|---|---|---|---|---|
| Location Variety Scope | o | 1.34 | 1.08 | +0.26 |
| Dialogue-to-Narration Proportion | L | 2.95 | 2.70 | +0.24 |
| Subplot Integration → thematically parallel | % | 42% | 21% | +22 |
| Moral Polarity Toward Protagonist → ambivalent/mixed | % | 59% | 38% | +21 |
| Dominant Emotional Expression → explicit labels | % | 29% | 8% | +21 |

## How the reader engagement features were measured

Table 16 prints Fourth-Wall Permeability as 0.67 / 0.39 and Direct Reader Address as
0.28 / 0.07, both marked as ordinal means over integer codes. Table 15 gives the response
options as 1–4 for fourth-wall permeability and never / occasional asides / frequent-structural
for direct address, so the codes must be zero-based. The paper's own prose (§4.1) states the
same two comparisons as "67% vs. 39%" and "28% vs. 7%". The table values and the prose values
are therefore the same measurement described two ways, and the source does not fully
disambiguate which presentation is canonical.

## Effect sizes

- **Thematic Explicitness & Moralizing** carries the largest gap in cluster A (−0.65).
- −42pp (Dominant Emotional Expression → embodied) is the largest gap in the taxonomy.
- **Temporal complexity (cluster D).** Every gap in this cluster is ≤0.34 on a 1–5 scale. The
  paper's abstract highlights temporal complexity as a headline human signal, and the effect
  sizes are the smallest in the table. Both things are true; the skill resolves them by
  ranking D mid-list.
- **Per-model fingerprints.** The paper's per-model fingerprints come from a separate
  101-feature Core+FP model at 91.1% macro-F1. They are not in the core 30, and the skill
  does not use them.
