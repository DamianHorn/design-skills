# Nag Metric Skill

A Claude Code skill for scoring how much a screen interrupts users with calls to action — before a single line of analytics data exists.

---

## Origin

This skill is built on top of the **Nag Score framework** by [Julie Zhuo](https://lg.substack.com/p/the-nag-metric) (former VP of Design at Facebook). Read her article first — it's short and the thinking behind it is the most important part.

Her core idea: every time a product shows a user a CTA that benefits the company instead of the user, it makes a small withdrawal from an "attention trust account." Enough withdrawals and users start ignoring everything — or they leave.

---

## What comes from Julie's article

The formula, all variables, all column definitions, and the rating scale are Julie's original framework.

### The formula

**1. Raw weight**
```
nag_score = pixel_pct × attention_multiplier
```

**2. Adjusted score**
```
adjusted = pixel_pct × attention_multiplier × context_multiplier
```

**3. Total screen score**
```
total = Σ adjusted_nag_score (all CTAs on the screen)
```

### `pixel_pct`
Percentage of the viewport the CTA occupies, including visual padding.

> A 480×340 px modal on a 1280×800 viewport = **15.9%**

### `attention_multiplier`
How visually attention-grabbing the element is. Julie's reference points:

| Value | Component |
|-------|-----------|
| 4.0 | Blocking modal (with overlay) |
| 2.0 | Subtle banner |
| 1.0 | Badge or pip |

### `context_multiplier`
The most important factor. The same CTA earns a very different score depending on where it appears.

| Value | Context | When to use |
|-------|---------|-------------|
| ×0.5 | `on_path` | CTA aligns with what the user is doing |
| ×1.0 | `ambient` | Neutral — present but not interrupting |
| ×1.5 | `off_path` | CTA interrupts an unrelated task |

> An upsell modal on the billing page (on_path) = **31.9** · same modal on the activity feed (off_path) = **95.6**

### CTA table columns

Julie's framework produces a table with these columns for each CTA on the screen:

| Column | What it measures |
|--------|-----------------|
| `cta` | Unique identifier. Prefix from the promoted feature, not the UI component — useful for cross-referencing with adoption data. |
| `type` | UI component type (`modal`, `banner`, `badge`, `button`, `other`). |
| `blocking?` | Does the CTA block all interaction until dismissed? Blocking elements have far greater impact. |
| `context` | Is it `on_path`, `ambient`, or `off_path`? The multiplier flows from this. |
| `intent` | Why does this CTA exist? `promotional` · `feature_discovery` · `guided_growth` · `operational` |
| `serves` | Who primarily benefits? `platform` · `both` · `user` |
| `adjusted` | Final score: `pixel_pct × attention_multiplier × context_multiplier` |

The `intent` + `serves` combination is the heart of the framework:
- `promotional + platform` = pure nag
- `operational + user` = legitimate interruption

### Rating scale

| Score | Rating |
|-------|--------|
| 0–5 | 🟢 Excellent |
| 6–15 | 🟡 Good |
| 16–40 | 🟠 Moderate |
| 41–80 | 🔴 High |
| 80+ | ⛔ Critical |

The score is the sum of all adjusted scores. In practice, a single dominant element usually explains 80–90% of the total.

---

## What we added on top

### Expanded attention_multiplier reference table

Julie defines three anchor points (modal = 4.0, banner = 2.0, badge = 1.0). We filled in the gaps to cover the full range of common UI patterns:

| Value | Component |
|-------|-----------|
| 4.0 | Blocking modal (with overlay) |
| 3.5 | Full-screen interstitial |
| 3.0 | Full-width top banner (high contrast) |
| 2.0 | Subtle inline banner |
| 1.5 | Inline card within content |
| 1.0 | Badge or notification pip |
| 0.5 | Passive text link or ghost button |

### `critical` context type

We added a fourth context type not in the original article:

| Value | Context | When to use |
|-------|---------|-------------|
| ×1.0 | `critical` | Legitimate operational alert — same weight as `ambient`, but explicitly tagged to distinguish it from promotional noise |

This matters for auditability: a `critical` alert that scores high isn't a design problem, it's intentional. Tagging it separately keeps it from being lumped in with bad nags during prioritization.

### The Claude Code skill

We wrapped the framework into a structured prompt that, given a screenshot, will:

1. Identify every CTA on the screen
2. Estimate `pixel_pct` for each element
3. Assign `attention_multiplier` using the expanded table above
4. Assign `context_multiplier` and tag `intent` + `serves`
5. Produce the full CTA table with `adjusted` score per element
6. Calculate the total and apply the rating scale
7. Give 3–5 actionable recommendations

---

## Worked Example

**Screen:** upsell modal shown on the activity feed

| Step | Calculation | Value |
|------|------------|-------|
| Viewport | 1280 × 800 px | 1,024,000 px |
| Modal size | 480 × 340 px | 163,200 px |
| `pixel_pct` | 163,200 ÷ 1,024,000 × 100 | **15.94%** |
| `attention_multiplier` | Blocking modal with overlay | **4.0** |
| Raw nag score | 15.94 × 4.0 | **63.75** |
| Context | off_path — upsell during unrelated task | **×1.5** |
| `adjusted_nag_score` | 63.75 × 1.5 | **95.63** — ⛔ Critical |

---

## Installation

```bash
cp nag-metric/nag-metric.md ~/.claude/commands/nag-metric.md
```

In any Claude Code session, attach a screenshot and run:

```
/nag-metric
```

---

## When to use it

- **Design reviews** — score a screen before shipping to flag attention overload
- **Hierarchy acid test** — verify that users will see what you want them to see first, in the order you intend
- **Flow audits** — find which pages have the highest interruption density
- **Prioritization** — rank screens by Nag Score to decide what to fix first
- **Before/after** — measure whether a redesign actually reduces interruption
- **Stakeholder alignment** — turn a "this feels naggy" gut feeling into a number

---

## Reference

- Original framework: [The Nag Metric — Julie Zhuo](https://lg.substack.com/p/the-nag-metric)
