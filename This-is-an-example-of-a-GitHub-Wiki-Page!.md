# Welcome to the Example Wiki PAge

[Here we would write a one-to-two sentence summary of what the project does and who it is for.]

> **Looking for the quick overview?** Head back to the [main repository README](https://github.com/OWNER/REPO#readme).

---

# Constructed Data & Derived Variables

This page documents all derived variables, composite scores, and analytical transformations constructed from raw survey/clinical inputs. It captures the methodological decisions, WHO scoring standards applied, and how core variables intersect.

> **Source Code:** Transformation scripts live in [`/scripts/construct_variables.R`](https://github.com/OWNER/REPO/blob/main/scripts/construct_variables.R) (or `.py`).

---

## 1. Variable Construction Overview

The diagram below illustrates how raw input fields combine to produce our primary analytical indicators and composite WHO scores.

```mermaid
flowchart LR
    subgraph Raw Inputs
        A[Raw Anthropometrics<br/>Weight, Height, Age, Sex]
        B[Questionnaire Items<br/>Q1–Q12 Responses]
        C[Clinical Lab Values<br/>Biomarker A & B]
    end

    subgraph Transformations
        T1[Outlier Trimming &<br/>Unit Standardization]
        T2[Missing Data Imputation<br/>Rule: ≥80% items answered]
    end

    subgraph Constructed Variables
        V1[**WHO Z-Scores**<br/>HAZ, WAZ, WHZ]
        V2[**Composite Index**<br/>0–100 Scaled Score]
        V3[**Risk Stratification**<br/>Low / Moderate / High]
    end

    A --> T1 --> V1
    B --> T2 --> V2
    V1 & V2 & C --> V3

graph TD
    Start[Start: Valid WHO Z-Score & WHO-5 Score] --> Q1{Any Severe WHO<br/>Z-Score < -3 SD?}
    Q1 -- Yes --> High[Tier 3: High Risk]
    Q1 -- No --> Q2{Moderate Z-Score<br/>-3 to -2 SD?}
    Q2 -- Yes --> Q3{WHO-5 Score < 50?}
    Q2 -- No --> Q4{WHO-5 Score ≤ 28?}
    Q3 -- Yes --> High
    Q3 -- No --> Mod[Tier 2: Moderate Risk]
    Q4 -- Yes --> Mod
    Q4 -- No --> Low[Tier 1: Low Risk]

![Variable Intersection Heatmap](assets/who_score_intersection_heatmap.png)
*Figure 1: Joint distribution of WHO-5 scores across HAZ categories (N = 1,240).*

---

### `_Sidebar.md` Addition
Add the new page under your methodology or reference section in `_Sidebar.md`:

```markdown
### Data & Methodology
* [Data Dictionary](Data-Dictionary)
* **[Constructed Data & WHO Scoring](Constructed-Data)**
* [Analysis Pipeline](Analysis-Pipeline)

---

## Need Help?
* **Found a bug?** Open an issue using our [Bug Report Template](https://github.com/OWNER/REPO/issues/new/choose).
* **Have a question or idea?** Join the conversation in [GitHub Discussions](https://github.com/OWNER/REPO/discussions).