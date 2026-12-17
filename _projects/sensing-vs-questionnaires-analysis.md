---
layout: page
title: Can Passive Sensing Match Personality Questionnaires for Predicting Mental Health Symptoms?
description: Between-person comparison across two primary U.S. university cohorts (NetHealth, GLOBEM) plus a pilot (StudentLife) benchmarking four passive sensing domains against brief personality questionnaires
# img: assets/img/sensing-vs-questionnaires.jpg
importance: 2
category: ai-health
toc:
  sidebar: left
---

> **Status**: Manuscript under review at *IEEE Journal of Biomedical and Health Informatics* (JBHI).

## Overview

A systematic **between-person** head-to-head benchmark comparing brief personality questionnaires (BFI-44 / BFI-10, 1–5 minutes) against weeks of continuous passive sensing across four widely studied behavioral domains (activity, sleep, location, and phone/communication logs) in two primary U.S. university cohorts — **NetHealth** (Study 2, matched N = 363–365; GPA N = 135) and **GLOBEM** (Study 3, matched N = 588–594) — plus a small pilot cohort (**StudentLife**, Study 1, matched N = 27) reported descriptively.

The central finding: **personality outperformed level-based passive sensing on all 10 primary mental-health outcomes**, and adding level-based sensing produced no reliable cross-validated gain beyond personality. Neither modality predicted registrar-recorded GPA out-of-fold. Tuned nonlinear models and masked daily deep sequence models did not recover level-based sensing signal, whereas night-to-night **sleep dispersion** recovered modest depression variance in GLOBEM (R² = .06) with no significant gain over personality and did not replicate in NetHealth.

## Research Questions

1. **Between-person head-to-head**: How does a brief personality questionnaire compare against weeks of level-based passive sensing in predicting mental-health symptoms and GPA?
2. **Incremental validity**: Does adding level-based passive sensing provide reliable cross-validated predictive value beyond personality?
3. **Richer representations & expressive models**: Do high-dimensional raw features, dispersion/rhythm indices, fold-internal tuned nonlinear models, or masked daily deep sequence models recover between-person signal missed by linear level-based composites?

## Cohorts

| | Study 1: StudentLife (Pilot) | Study 2: NetHealth (Primary) | Study 3: GLOBEM (Primary) |
|---|---|---|---|
| **University** | Dartmouth (2013) | Notre Dame (2015–16, W1) | U. Washington (2018–21, 4 cohorts) |
| **Dataset N** | 48 enrolled (46 survey, 28 w/ GPA) | 722 enrolled (719 BFI) | 809 survey person-yr (497 unique) |
| **Matched N** | 27 (descriptive only) | 363–365 (GPA 135) | 588–594 |
| **Personality** | BFI-44 (α .71–.86) | BFI-44 (α .78–.87) | BFI-10 |
| **Sensing** | Phone (8 composites, 31 raw) | Fitbit + Phone (3 composites, 17 raw) | Fitbit + Phone + GPS (5 composites, 19 raw; 1,258 RAPIDS) |
| **Outcomes** | PHQ-9, PSS-10, UCLA, GPA | CES-D, STAI-Trait, BAI, SELSA, Self-Esteem, GPA | BDI-II, STAI-State, PSS-10, CES-D (9-item), UCLA |

## Key Results

### Between-person prediction & incremental validity

- **All 10 primary mental-health outcomes**: personality outperformed level-based sensing across Studies 2 and 3 (personality cross-validated R² = .07–.54 vs. sensing R² ≤ .01; 95% Nadeau–Bengio CIs of all differences excluded 0). Neither modality predicted registrar-recorded GPA out-of-fold in Study 2 (personality R² = .01, sensing −.03, raw .04).
- **No reliable incremental gain**: across all 11 primary outcomes, adding level-based sensing to personality yielded cross-validated ΔR² = −.013 to +.010 (all Nadeau–Bengio p > .06); 95% upper bounds exclude level-based sensing gains above .037 across mental-health outcomes (> .053 for GPA).
- **Symptom-cutoff classification**: across 5 established cutoffs (unified logistic regression, 10 × 10 repeated stratified CV, fold-internal PCA and inner-5-fold Youden thresholds, 2,000 stratified bootstraps), personality alone achieved mean AUC = .74 (range .66–.87) versus sensing alone mean AUC = .56 (range .53–.58). Adding sensing produced 0/5 paired DeLong AUC improvements (and slightly lowered Study 2 STAI-Trait ≥ 45 AUC by .008, p<sub>BH</sub> = .023).

### Sensitivity & mechanism checks

- **Content overlap & Neuroticism**: personality's advantage persisted after removing semantically overlapping BFI-44 items in Study 2 (P − S = +.15 to +.44) and when predicting outcomes collected *after* the sensing window (Study 2 Wave 2 and Study 3 post-term: P R² = .08–.34, S −.03 to +.03, all incremental p ≥ .149), though the advantage depended largely on Neuroticism.
- **High-dimensional, nonlinear, and deep sequence models**: tuned Ridge on 1,258 RAPIDS features (R² = −.05 to +.02), fold-internal tuned nonlinear models (Random Forest, SVR, Gradient Boosting: sensing R² = −.07 to +.01), masked daily 1D-CNN (R² = −.04 to +.03), inference-mode frozen MOMENT embeddings with tuned Ridge (R² = −.02 to −.01), and daily Fitbit heart-rate summaries in Study 2 (ΔR² = −.015 to +.012, all p ≥ .079) did not recover level-based sensing signal.
- **Dispersion & rhythm indices**: night-to-night sleep dispersion recovered modest depressive-symptom variance in Study 3 (BDI-II R² = .060, 9-item CES-D R² = .056; sleep-duration SD r = .27–.28), with non-significant incremental gain over personality (ΔR² = +.035, p = .137; +.048, p = .115), and did not replicate in Study 2 (all R² ≤ 0).
- **Within-person check**: in Study 3's weekly PHQ-4 panel, forward temporal holdout forecasts (N = 294, 835 forecasts) did not reliably exceed the within-person permutation null (14.3% vs. 11.7% null, median skill −1.09), and pooled fixed-effects within-person R² was .011 (N = 455, 3,658 person-weeks).
- **Selection bias**: in Study 2, students with complete sensing were systematically higher in Conscientiousness (SMD = +.41) and Self-Esteem (+.29) and lower in Neuroticism (−.23) than excluded peers (p ≤ .002); Study 3 showed no clear differences (\|SMD\| ≤ .16).

## Methodology

- **Strict fold-internal preprocessing**: per-modality PCA composites, regularization (α), nonlinear hyperparameters, and classification thresholds (Youden's J) are fit strictly inside training folds.
- **Primary regression**: nested Ridge pipeline (5 × 5 repeated CV for Studies 2–3; 3 × 3 CV for descriptive Study 1) with variance-corrected Nadeau–Bengio resampled t-tests.
- **Classification**: unified logistic regression (10 × 10 repeated stratified CV) with stratified participant bootstrap CIs and Benjamini–Hochberg FDR across paired DeLong tests.
- **Sensitivity suite**: 9 targeted checks covering high-dimensional RAPIDS, nonlinear models, masked daily 1D-CNN & MOMENT, dispersion/rhythm features, content overlap & Neuroticism ablation, post-sensing outcomes, daily heart rate, within-person prediction, and analytic power.

## Scope & Limitations

- Findings apply strictly to **between-person** prediction in subclinical U.S. university cohorts using four behavioral sensing domains (activity, sleep, location, phone/communication logs, plus daily heart rate in Study 2).
- They do not generalize to speech, natural-language/social-media streams, or continuous high-frequency physiological sensing (e.g., continuous PPG/EDA/ECG), nor do they rule out within-person utility in denser clinical cohorts.
- Cross-validated upper bounds exclude level-based sensing gains above roughly 4% of variance rather than proving an exact zero effect.

## Authors

Yanuo Zhou (first and co-corresponding author) and Cyrus Su Hui Ho (co-corresponding author), Department of Psychological Medicine, Yong Loo Lin School of Medicine, National University of Singapore.

## Code Availability

The analysis code repository is prepared and will be made public upon revision / publication release.

## Timeline

**Duration**: November 2025 – Present. Manuscript submitted to *IEEE JBHI* (April 2026); currently under review.
