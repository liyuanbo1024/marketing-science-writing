---
name: marketing-science-writing
description: Use when writing or revising marketing science papers targeting Marketing Science, JMR, JM, JCR, JAMS, IJRM, QME, or Marketing Letters. Covers structural modeling, consumer utility specification, discrete choice models, identification strategy, field experiments, conjoint analysis, demand estimation, and the full Problem-Model-Identification-Estimation-Counterfactual-Implications pipeline.
---

# Marketing Science Paper Writing

## Overview

Marketing Science papers follow a distinct pipeline: **Substantive Problem → Consumer + Firm Model → Identification Strategy → Estimation/Experiment → Counterfactual Analysis → Marketing Implications**. Unlike MS&E papers that prioritize analytical derivation, marketing papers are judged on the **credibility of the empirical identification** and the **managerial actionability of the counterfactual**.

This skill provides journal-specific guidance for 8 flagship marketing journals, covering structural modeling, causal inference, field experiments, and consumer analytics.

**Core Principle**: A marketing paper is an **empirical argument about consumer or firm behavior with testable implications**. Every model, regression, and experiment must answer: "What should a marketer do differently because of this?"

---

## When to Use This Skill

- Drafting a paper targeting Marketing Science, JMR, JM, JCR, or any marketing journal
- Designing a structural model of consumer demand or firm pricing/advertising
- Planning identification strategy (IV, DID, RDD, field experiment)
- Writing up conjoint analysis, discrete choice, or demand estimation results
- Conducting counterfactual policy simulations
- Formulating substantive marketing implications from empirical results

---

## Journal Selection Quick Reference

### Tier 1: Top Marketing Journals

| Journal | Core Identity | Ideal Paper Profile |
|---------|--------------|---------------------|
| **Marketing Science** (MktSci) | Quantitative, model-driven, structural | Structural model + novel data + counterfactual showing substantive impact |
| **Journal of Marketing Research** (JMR) | Empirical rigor, managerial relevance | Well-identified empirical study (experiment or quasi-experiment) with clear managerial recommendations |
| **Journal of Marketing** (JM) | Broad strategy, managerial impact | Conceptual framework + multi-method empirical validation; strong on strategy |
| **Journal of Consumer Research** (JCR) | Consumer psychology, behavioral | Lab/field experiments testing psychological mechanisms; theory-driven |

### Tier 2: Strong Field Journals

| Journal | Core Identity |
|---------|--------------|
| **Journal of the Academy of Marketing Science** (JAMS) | Broad scope, conceptual + empirical, review papers |
| **International Journal of Research in Marketing** (IJRM) | European tradition, diverse methods, special issues |
| **Quantitative Marketing & Economics** (QME) | Structural IO approach, rigorous econometrics |
| **Marketing Letters** | Short, sharp empirical papers; replications welcome |

### Decision Flowchart

```
What is your primary method?
├── Structural econometric model → Marketing Science, QME
├── Field experiment → JMR, Marketing Science
├── Lab experiment (psychological mechanism) → JCR, JMR
├── Multi-method empirical (survey + secondary data) → JM, JAMS
├── Conceptual/theoretical → JM, JAMS, JCR
└── Short empirical note → Marketing Letters
```

---

## The Marketing Paper Structure

| Section | Typical Pages | Key Content |
|---------|--------------|-------------|
| Abstract | 150-200 words | Problem, method, key finding, substantive implication |
| S1 Introduction | 2-3 pages | Substantive problem → Literature gap → Approach → Contributions |
| S2 Conceptual Framework / Model | 3-6 pages | Consumer utility, firm objective, equilibrium concept |
| S3 Data & Identification | 4-8 pages | Data description, identification strategy, institutional details |
| S4 Estimation / Experiment Design | 3-6 pages | Estimator, specification, experimental protocol, results |
| S5 Counterfactual / Robustness | 3-5 pages | Policy simulations, alternative specifications, placebo tests |
| S6 Discussion & Implications | 1-2 pages | What should marketers DO differently? |

---

## Methodology Guide by Approach

### Structural Modeling

See [references/structural-modeling.md](references/structural-modeling.md). Key elements:
- **Consumer utility specification**: Indirect utility $u_{ijt} = \alpha_i p_{jt} + \beta_i x_{jt} + \xi_{jt} + \varepsilon_{ijt}$
- **Firm behavior**: Bertrand-Nash pricing, first-order conditions with markups
- **Equilibrium**: BLP (Berry-Levinsohn-Pakes) for aggregate data; demand inversion
- **Estimation**: GMM with instruments (cost shifters, Hausman instruments, BLP instruments)
- **Identification**: Price endogeneity addressed via instruments; heterogeneity from second-choice data or micro-moments

### Causal Inference / Reduced-Form

See [references/causal-inference.md](references/causal-inference.md). Key designs:
- **Difference-in-Differences (DID)**: Parallel trends, staggered adoption (Callaway-Sant'Anna, Sun-Abraham)
- **Regression Discontinuity (RDD)**: Geographic, temporal, or eligibility thresholds
- **Instrumental Variables (IV)**: Relevance, excludability, monotonicity (LATE interpretation)
- **Synthetic Control**: For single treated unit; Abadie-Diamond-Hainmueller
- **Matching + DID**: Propensity score matching followed by DID on matched sample

### Field Experiments

See [references/field-experiments.md](references/field-experiments.md). Key elements:
- **Design**: Randomization unit (individual, store, market), stratification, power analysis
- **Analysis**: Intent-to-treat (ITT), treatment-on-the-treated (TOT), heterogeneous treatment effects
- **Reporting**: CONSORT-style flow diagram, balance table, pre-registration
- **External validity**: Discussion of generalizability beyond experimental context

### Conjoint Analysis

See [references/conjoint-analysis.md](references/conjoint-analysis.md). Key elements:
- **Design**: Fractional factorial, random designs, incentive-aligned (BDM mechanism)
- **Estimation**: Hierarchical Bayes multinomial logit, WTP calculation
- **Validation**: Holdout prediction accuracy, face validity of part-worths
- **Reporting**: Attribute importance, WTP distributions, heterogeneity analysis

---

## Identification Strategy: The Core of Marketing Papers

Marketing Science and JMR reviewers prioritize identification credibility above all else. A paper without a clearly articulated identification strategy will be desk-rejected.

### The Identification Narrative

Every marketing paper must answer:
1. **What is the causal relationship of interest?** (e.g., "Does display advertising increase sales?")
2. **What is the source of endogenous variation?** (e.g., "Advertisers target high-demand periods")
3. **What is the source of exogenous variation?** (e.g., "Ad platform algorithm creates quasi-random variation in ad delivery")
4. **What are the identifying assumptions?** (e.g., "Ad delivery is independent of potential outcomes after conditioning on hour-of-day fixed effects")
5. **How are assumptions tested?** (e.g., "Balance test on pre-treatment covariates", "Placebo test on pre-treatment outcomes")

### Identification Checklist

- [ ] Source of exogenous variation is clearly described
- [ ] First-stage is strong (F > 10 for IV; visual evidence for RDD)
- [ ] Parallel trends are shown visually (for DID)
- [ ] Balance table compares treatment and control on observables
- [ ] Placebo/falsification tests are conducted where possible
- [ ] Robustness to alternative specifications is shown
- [ ] Threats to identification are explicitly discussed, not swept under the rug

---

## Common Rejection Reasons in Marketing Journals

| Reason | Frequency | Prevention |
|--------|-----------|------------|
| Weak identification / unconvincing instruments | Very High | Show first-stage, discuss excludability, use multiple instruments |
| Endogeneity not adequately addressed | Very High | Explicit identification strategy section; don't just add firm FE |
| "So what?" — no substantive marketing implication | High | Concrete counterfactual showing what changes in practice |
| Incremental over existing literature | High | Clear differentiation table; novel data or context |
| Model not connected to data | Medium | Model should motivate the empirical specification |
| Mechanical application of method without insight | Medium | The method serves the question, not vice versa |

---

## 0-to-Draft Pipeline: Five Stages

### Stage 1: Problem Framing & Positioning

- Identify a substantive marketing problem (pricing, advertising, product, distribution, digital)
- Search literature for the closest papers
- Build gap table with explicit differentiation
- Draft contribution statement: "We [method] to study [problem] and find [insight]. This matters because [marketing implication]."

### Stage 2: Model & Identification Design

- Specify consumer utility / firm behavior model
- Articulate identification strategy
- Describe data sources and institutional context
- Draft §2 (Model) and §3 (Data & Identification)

### Stage 3: Estimation & Results

- Implement estimator (structural or reduced-form)
- Present results with diagnostic tests
- Discuss economic significance alongside statistical significance
- Draft §4 (Estimation / Results)

### Stage 4: Counterfactuals & Robustness

- Conduct policy simulations (structural) or heterogeneity analysis (reduced-form)
- Robustness: alternative specifications, samples, functional forms
- Draft §5 (Counterfactual / Robustness)

### Stage 5: Writing & Implications

- Write introduction with motivating example
- Write literature review organized by substantive domain
- Draft substantive implications: what should a CMO do differently?
- Format for target journal

---

## References

- [references/journal-characteristics.md](references/journal-characteristics.md): Detailed per-journal profiles, editorial philosophy, reviewer expectations
- [references/structural-modeling.md](references/structural-modeling.md): BLP, demand estimation, supply-side modeling, counterfactuals
- [references/causal-inference.md](references/causal-inference.md): DID, RDD, IV, synthetic control, matching methods
- [references/field-experiments.md](references/field-experiments.md): Design, analysis, pre-registration, reporting standards
- [references/conjoint-analysis.md](references/conjoint-analysis.md): Design, HB estimation, WTP, attribute importance
