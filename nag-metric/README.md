# Nag Metric Skill

A Claude Code skill for scoring how much a screen interrupts users with calls to action — before a single line of analytics data exists.

---

## What is the Nag Score?

The skill is inspired by the **Nag Score framework** by [Julie Zhuo](https://lg.substack.com/p/the-nag-metric) (former VP of Design at Facebook). Her core idea: every time a product shows a user a CTA that benefits the company instead of the user, it makes a small withdrawal from an "attention trust account." Enough withdrawals and users start ignoring everything — or they leave.

The Nag Score measures how much a screen interrupts users with calls to action. Each CTA has a **raw visual weight** (how much space it takes × how attention-grabbing it is) and a **context adjustment** (does it make sense to show it here?). The final score is the sum of all adjusted scores.

---

## The Formula

### 1. Raw weight
```
nag_score = pixel_pct × attention_multiplier
```

### 2. Adjusted score
```
adjusted = pixel_pct × attention_multiplier × context_multiplier
```

### 3. Total screen score
```
total = Σ adjusted_nag_score (all CTAs on the screen)
```

---

## Variables

### `pixel_pct`
Percentage of the viewport occupied by the CTA, including visual padding.

> A 480×340 px modal on a 1280×800 viewport = **15.9%**

### `attention_multiplier`
How visually attention-grabbing the CTA is. Scale from 0 (invisible) to 5 (full-screen takeover).

| Value | Component type |
|-------|---------------|
| 4.0 | Blocking modal (with overlay) |
| 3.0 | Full-width interstitial |
| 2.0 | Subtle banner |
| 1.5 | Inline card |
| 1.0 | Badge or pip |
| 0.5 | Passive text link |

### `context_multiplier`
Penalizes CTAs that are off-topic, rewards those that align with what the user is already doing.

| Value | Context | When to use |
|-------|---------|-------------|
| ×1.5 | `off_path` | CTA interrupts an unrelated task |
| ×1.0 | `ambient` | Neutral — doesn't interrupt or help |
| ×0.5 | `on_path` | CTA aligns with what the user is doing |
| ×1.0 | `critical` | Legitimate operational alert |

> The same CTA can have a very different score depending on *where* it appears.
> An upsell modal shown on the billing page (on_path) = **31.9** · shown on the activity feed (off_path) = **95.6**

---

## CTA Table Columns

When the skill analyzes a screen, it produces a table with these columns:

| Column | What it measures | Possible values |
|--------|-----------------|-----------------|
| `cta` | Unique identifier for the element. Prefix comes from the promoted feature, not the UI component. Useful for cross-referencing adoption data. | `upgrade_modal`, `new_feature_banner` |
| `type` | UI component type. Helps understand the format before looking at the screenshot. | `modal` `banner` `badge` `button` `other` |
| `blocking?` | Does the CTA block all interaction until the user dismisses it? A blocking modal has far greater impact than one that can be ignored. | yes / no |
| `context` | Does it make sense to show this CTA on this page? The most important factor in the framework. | `on_path ×0.5` `ambient ×1.0` `off_path ×1.5` `critical ×1.0` |
| `intent` | Why does this CTA exist? Distinguishes between the platform wanting to sell something vs. the user needing to act. | `promotional` `feature_discovery` `guided_growth` `operational` |
| `serves` | Who primarily benefits from this CTA? Together with `intent`, this is the heart of the framework. A `promotional + platform` CTA is pure nag. An `operational + user` one is a legitimate interruption. | `platform` `both` `user` |
| `adjusted` | The final score for this CTA: `pixel_pct × attention_multiplier × context_multiplier` | 0.10 → 97.65 |

---

## Worked Example — upsell modal shown on the activity feed

| Step | Calculation | Value |
|------|------------|-------|
| Viewport | 1280 × 800 px | 1,024,000 px |
| Modal size | 480 × 340 px | 163,200 px |
| `pixel_pct` | 163,200 ÷ 1,024,000 × 100 | **15.94%** |
| `attention_multiplier` | Blocking modal with overlay | **4.0** |
| Raw nag score | 15.94 × 4.0 | **63.75** |
| Context | off_path (upsell shown during unrelated task) | **×1.5** |
| `adjusted_nag_score` | 63.75 × 1.5 | **95.63** |

---

## Rating Scale

| Score | Rating |
|-------|--------|
| 0–5 | 🟢 Excellent |
| 6–15 | 🟡 Good |
| 16–40 | 🟠 Moderate |
| 41–80 | 🔴 High |
| 80+ | ⛔ Critical |

The score is the **sum of all adjusted_nag_scores** on the screen. In practice, a single dominant element usually explains 80–90% of the total.

---

## Installation

1. Copy `nag-metric.md` into your Claude Code commands directory:

```bash
cp nag-metric/nag-metric.md ~/.claude/commands/nag-metric.md
```

2. In any Claude Code session, attach a screenshot of the screen you want to analyze and run:

```
/nag-metric
```

---

## What the skill does

Given a screenshot of a product screen, the skill will:

1. **Identify every CTA** on the screen (modals, banners, badges, buttons, inline cards)
2. **Estimate `pixel_pct`** for each element relative to the visible viewport
3. **Assign `attention_multiplier`** based on component type and visual dominance
4. **Assign `context_multiplier`** based on whether the CTA aligns with the user's likely task on that page
5. **Produce the CTA table** with `intent`, `serves`, and `adjusted` score columns
6. **Calculate the total Nag Score** and apply the rating scale
7. **Give 3–5 design recommendations** for reducing the score without removing value

---

## When to use it

- **Design reviews** — score a screen before shipping to flag attention overload
- **Audit existing flows** — find which pages have the highest interruption density
- **Prioritize cleanup** — rank screens by Nag Score to decide what to fix first
- **Before/after comparisons** — measure whether a redesign actually reduces interruption
- **Stakeholder alignment** — turn a "this feels naggy" gut feeling into a number

---

## Reference

- Original framework: [The Nag Metric by Julie Zhuo](https://lg.substack.com/p/the-nag-metric)
