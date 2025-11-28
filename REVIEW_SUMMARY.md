# Statistical Review: Intervention Moderation Analysis

## Executive Summary
The analysis aimed to test whether Intervention Type (Naturalistic vs. EIBI) moderates the relationship between Baseline Joint Attention (JA) and Wave 5 Language Outcomes (Receptive and Expressive).

**Conclusion:** There is **no evidence of a significant interaction**, suggesting the relationship between Joint Attention and language outcomes does not differ significantly between intervention groups. However, this conclusion is limited by **severe baseline imbalances** and **extremely low statistical power**.

---

## 1. Primary Analysis: Interaction Effects
The interaction term (`JA_W1_c:TREATMENT_BROADEIBI`) was **not significant** for either outcome.

| Outcome | Interaction Beta | p-value | Interpretation |
| :--- | :--- | :--- | :--- |
| **Receptive Language** | 0.009 | 0.964 | No significant moderation |
| **Expressive Language** | 0.127 | 0.655 | No significant moderation |

Model comparison confirmed that adding the interaction term did not improve model fit (AIC increased by ~2 points for both models), favoring the simpler "Main Effects" model.

## 2. Simple Slopes (Effect of JA within groups)
While the interaction was not significant, looking at the slopes within each group provides context:

*   **Naturalistic Group**:
    *   **Receptive**: Significant positive association ($\beta=0.277, p < .001$).
    *   **Expressive**: Significant positive association ($\beta=0.081, p = .021$).
*   **EIBI Group**:
    *   **Receptive**: Marginally significant positive association ($\beta=0.286, p = .084$).
    *   **Expressive**: Non-significant positive association ($\beta=0.208, p = .334$).

**Key Insight:** The magnitudes of the slopes for Receptive language are nearly identical (0.277 vs 0.286), strongly supporting the lack of interaction. For Expressive language, the EIBI slope appears steeper (0.208 vs 0.081) but has a much larger standard error, rendering the difference non-significant.

## 3. Critical Limitations

### A. Severe Baseline Imbalance
The groups are not comparable at baseline (`01_baseline_equivalence.csv`), confounding the results:
*   **Age**: EIBI children are ~12 months older ($d = -0.93$).
*   **Baseline Language**: EIBI children have much lower scores ($d > 0.6$).
*   **Autism Severity**: EIBI children have higher symptom severity.

### B. Low Statistical Power
Post-hoc power analysis (`02e_power_interaction.csv`) reveals the study was severely underpowered to detect an interaction:
*   **Power for Receptive**: 0.05
*   **Power for Expressive**: 0.08
*   **Sample Size**: Effective N dropped to ~80 due to missing data.
*   **Implication**: The "non-significant" finding might be a Type II error (false negative).

## 4. Sensitivity Analyses
*   **Propensity Score Weighting**: Confirmed no significant interaction ($p > .30$).
*   **Age-Matched Sample**: Confirmed no significant interaction ($p > .40$).
    *   *Note*: These analyses help adjust for the imbalances but result in further reduced effective sample sizes.

## Recommendations for Reporting
1.  **State clearly that no significant moderation was found.** The effect of Joint Attention on language appears similar across intervention types.
2.  **Report the simple slopes.** Highlight that JA significantly predicts language in the Naturalistic group, with a similar but noisier trend in the EIBI group.
3.  **Must acknowledge limitations.** Explicitly state that the non-random assignment and severe baseline differences make causal inference impossible. Mention the low power as a caveat to the null interaction finding.
