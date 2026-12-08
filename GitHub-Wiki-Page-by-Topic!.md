# Welcome to the Example Wiki Page by Topic - child wasting and stunting

# Child Wasting and Stunting: Constructed Data & Derived Variables

This wiki documents the anthropometric data pipeline, WHO growth standard calculations, and derived nutritional indicators used to classify acute (wasting) and chronic (stunting) malnutrition in children under 5 years of age. It is designed for epidemiologists, data analysts, and public health researchers working with the survey and clinical datasets in this repository.

> **Looking for the quick overview?** Head back to the [main repository README](https://github.com/OWNER/REPO#readme).

---

# Constructed Data & Derived Variables

This page documents all derived anthropometric variables, WHO Z-scores, and composite malnutrition indicators constructed from raw child growth measurements. It captures the data cleaning rules, WHO Child Growth Standards applied, and how wasting and stunting intersect (concurrent wasting and stunting, or WaSt).

> **Source Code:** Transformation scripts live in [`/scripts/construct_anthropometrics.R`](https://github.com/OWNER/REPO/blob/main/scripts/construct_anthropometrics.R) (or `.py`).

---

## 1. Variable Construction Overview

The diagram below illustrates how raw child growth measurements and clinical signs combine to produce continuous WHO Z-scores, categorical malnutrition flags, and concurrent wasting-and-stunting indicators.

```mermaid
flowchart LR
    subgraph Raw Inputs
        A[Raw Anthropometrics<br/>Weight, Length/Height, Age, Sex]
        B[Clinical Assessment<br/>Bilateral Pitting Edema, MUAC]
        C[Measurement Metadata<br/>Measuring Position: Lying vs. Standing]
    end

    subgraph Transformations
        T1[Recumbent Length / Standing Height<br/>Standardization & Unit Checks]
        T2[WHO 2006 BIV Flagging<br/>Outlier Trimming]
    end

    subgraph Constructed Variables
        V1[WHO Z-Scores<br/>WHZ/WLZ, HAZ/LAZ]
        V2[Nutritional Status Flags<br/>MAM/SAM & Moderate/Severe Stunting]
        V3[Composite Malnutrition Tier<br/>Concurrent WaSt & Severity]
    end

    A --> T1
    C --> T1
    T1 --> T2
    T2 --> V1
    V1 --> V2
    B --> V2
    V2 --> V3
---
## 2. Methodological Decisions Log

Key analytical choices made during data cleaning and variable construction:

| Variable / Domain | Decision Made | Rationale | Edge Cases / Exclusions |
| :--- | :--- | :--- | :--- |
| **Age Calculation** | Computed in exact days (`visit_date - dob`) rather than completed months. | Required for accurate WHO Child Growth Standards lookup tables. | Records missing exact DOB default to the 15th of the birth month (`n = 14`). |
| **Biologically Implausible Values (BIV)** | Flagged and set to `NA` using standard WHO cutoffs (e.g., `HAZ < -6` or `> +6`). | Prevents extreme data-entry errors from skewing population means. | Flagged rows are preserved in `raw_flagged_audit.csv`. |
| **Composite Scoring** | Prorated mean used if ≤20% of subscale items are missing; otherwise coded `NA`. | Balances sample retention with scale validity. | Respondents missing anchor item `Q4` are excluded regardless. |


---

## 3. WHO Scoring Implementation

### Anthropometric Z-Scores (WHO 2006 Standards)
Z-scores are calculated using the LMS method against the WHO reference population:

$$Z = \frac{(X / M)^L - 1}{L \times S}$$

* **$X$:** Observed physical measurement (height in cm or weight in kg).
* **$L, M, S$:** Age- and sex-specific Box-Cox power, median, and coefficient of variation from WHO reference tables.
* **Package / Reference:** Generated using the `anthro` R package (`v1.0.1`).

### Categorical Thresholds
Continuous WHO scores are discretized into standard clinical categories for subgroup stratification:

| Indicator | Variable Name | Normal | Moderate | Severe |
| :--- | :--- | :--- | :--- | :--- |
| **Stunting (Height-for-Age)** | `who_haz_cat` | $\ge -2.0\text{ SD}$ | $-3.0\text{ to } < -2.0\text{ SD}$ | $< -3.0\text{ SD}$ |
| **Wasting (Weight-for-Height)** | `who_whz_cat` | $\ge -2.0\text{ SD}$ | $-3.0\text{ to } < -2.0\text{ SD}$ | $< -3.0\text{ SD}$ |
| **WHO-5 Well-Being Index** | `who5_raw` / `who5_pct` | Raw sum `0–25` multiplied by `4` (`0–100` scale). | Score `< 50` indicates poor well-being. | Score `≤ 28` flags likely depression. |

---

## 4. Variable Intersections & Logic Matrix

How constructed variables intersect to define the primary study outcome (`composite_risk_tier`):

```mermaid
graph TD
    Start[Start: Valid WHZ, HAZ & Edema Status] --> Q1{Severe Wasting WHZ < -3 SD<br/>OR Edema OR Severe Stunting HAZ < -3 SD?}
    Q1 -- Yes --> High[Tier 3: High Risk / Severe Malnutrition]
    Q1 -- No --> Q2{Concurrent Moderate Wasting & Stunting<br/>WHZ < -2 SD AND HAZ < -2 SD?}
    Q2 -- Yes --> High
    Q2 -- No --> Q3{Single Moderate Deficit<br/>WHZ < -2 SD OR HAZ < -2 SD?}
    Q3 -- Yes --> Mod[Tier 2: Moderate Risk]
    Q3 -- No --> Low[Tier 1: Normal Growth]
```

### Summary Cross-Tabulation Rules
* **Tier 1 (Low Risk):** Normal anthropometric indices (`≥ -2 SD`) **AND** `WHO-5 > 28`.
* **Tier 2 (Moderate Risk):** Single moderate anthropometric deficit **OR** isolated severe psychological distress (`WHO-5 ≤ 28`).
* **Tier 3 (High Risk):** Any severe anthropometric deficit (`< -3 SD`) **OR** co-occurring moderate deficit with `WHO-5 < 50`.

---

## 5. Adding Static Figures (Distributions & Heatmaps)
To embed distribution plots, correlation matrices, or intersection heatmaps generated by your analysis scripts:

1. Clone the Wiki locally: `git clone https://github.com/OWNER/REPO.wiki.git`
2. Save exported `.png` or `.svg` plots into an `/assets` folder inside the Wiki repo.
3. Reference them using relative paths:

```markdown
![Variable Intersection Heatmap](assets/who_score_intersection_heatmap.png)
*Figure 1: Joint distribution of WHO-5 scores across HAZ categories (N = 1,240).*
```

---

## Need Help?
* **Found a bug?** Open an issue using our [Bug Report Template](https://github.com/OWNER/REPO/issues/new/choose).
* **Have a question or idea?** Join the conversation in [GitHub Discussions](https://github.com/OWNER/REPO/discussions).