# EduEval AI

## A Modular Educational Evaluation, Analytics and Predictive Modelling Framework

**Author:** Anand Mohan Jha

**Generated:** 2026-12-02T06:41:52.567953+00:00

---

# 1. Abstract

EduEval AI is a modular educational evaluation and analytics
prototype developed to demonstrate an integrated workflow
covering assessment data processing, scoring, statistical
analysis, natural language processing, machine learning,
deep learning, simulation, and API engineering.

The project explores how multiple assessment dimensions
can be analysed and combined, how scoring weights influence
rankings, and how predictive and simulation-based methods
can be implemented in an educational evaluation context.

Synthetic student assessment data and synthetic feedback
examples are used throughout the prototype.

# 2. Research Problem

Educational assessment may involve multiple dimensions,
including quizzes, assignments, conceptual understanding,
and participation.

A computational evaluation framework can help investigate
how these dimensions are processed, aggregated, compared,
and analysed.

EduEval AI demonstrates a modular technical approach
to exploring these questions through data analysis,
statistical methods, predictive modelling, and simulation.

# 3. Research Objectives

1. Develop a structured assessment data workflow.
2. Inspect and preprocess assessment data.
3. Explore assessment distributions and relationships.
4. Implement a weighted assessment scoring framework.
5. Examine sensitivity to alternative scoring weights.
6. Explore statistical reliability and evaluator agreement.
7. Analyse synthetic feedback using NLP.
8. Engineer and select predictive features.
9. Develop and benchmark machine-learning models.
10. Implement a PyTorch neural network.
11. Compare scoring strategies using simulation.
12. Develop API endpoints for assessment evaluation and prediction.

# 4. Complete Project Architecture

| Phase | Module | Description |
| --- | --- | --- |
| Phase 1: Data Foundation and Assessment Framework | 1.1 | Project Foundation and Configuration |
| Phase 1: Data Foundation and Assessment Framework | 1.2 | Synthetic Student Dataset Generation |
| Phase 1: Data Foundation and Assessment Framework | 1.3 | Dataset Inspection |
| Phase 1: Data Foundation and Assessment Framework | 1.4 | Data Quality Assessment |
| Phase 1: Data Foundation and Assessment Framework | 1.5 | Data Cleaning and Preprocessing |
| Phase 1: Data Foundation and Assessment Framework | 1.6 | Exploratory Data Analysis (EDA) |
| Phase 1: Data Foundation and Assessment Framework | 1.7 | Statistical Analysis and Student Performance Profiling |
| Phase 1: Data Foundation and Assessment Framework | 1.8 | Weighted Assessment Scoring Framework |
| Phase 1: Data Foundation and Assessment Framework | 1.9 | Scoring Sensitivity Analysis |
| Phase 2: Statistical Reliability and NLP | 10 | Statistical Reliability and Agreement Analysis |
| Phase 2: Statistical Reliability and NLP | 11 | Natural Language Processing Feedback Analysis |
| Phase 3: Machine Learning and Predictive Modelling | 12 | Feature Engineering and Feature Selection |
| Phase 3: Machine Learning and Predictive Modelling | 13 | Scikit-learn Machine Learning Pipeline |
| Phase 3: Machine Learning and Predictive Modelling | 14 | Model Evaluation and Benchmarking |
| Phase 3: Machine Learning and Predictive Modelling | 15 | PyTorch Deep Learning Implementation |
| Phase 4: Simulation and API Engineering | 16 | Student Simulation Engine and Monte Carlo Experiments |
| Phase 4: Simulation and API Engineering | 17 | FastAPI Integration and Model Serving |
| Phase 5: Research Documentation | 18 | Final Research Report and GitHub Preparation |

# 5. Technology Stack

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Scikit-learn
- PyTorch
- TF-IDF
- Logistic Regression
- FastAPI
- Pydantic
- Google Colab

# 6. Research Methodology

## Data Generation

Synthetic student assessment records were generated for controlled experimentation.

## Data Inspection

Dataset structure, variable types, descriptive statistics, and data quality were inspected.

## Data Preprocessing

Data cleaning and preprocessing were performed before downstream analysis.

## Exploratory Analysis

Exploratory data analysis and statistical profiling were used to examine assessment patterns.

## Assessment Scoring

A weighted scoring framework combined quiz, assignment, concept, and participation scores.

## Sensitivity Analysis

Alternative scoring weights were explored to examine their effect on student scores and rankings.

## Reliability Analysis

Internal consistency, split-half reliability, percentage agreement, Cohen's Kappa, and rank correlation were examined.

## Nlp Analysis

Text preprocessing, token analysis, TF-IDF features, and Logistic Regression were used to demonstrate feedback classification.

## Feature Engineering

Assessment-derived features were created and evaluated using mutual information and F-regression.

## Machine Learning

Scikit-learn regression pipelines were compared using cross-validation and held-out test evaluation.

## Deep Learning

A feed-forward neural network was implemented using PyTorch, with validation-based early stopping.

## Simulation

A synthetic student population was used to compare scoring strategies through repeated Monte Carlo runs and measurement-noise experiments.

## Api Engineering

FastAPI endpoints were implemented and tested using TestClient inside Google Colab.


# 7. Experimental Findings

The findings below are derived from saved notebook
outputs. They are specific to the synthetic experiments
and should not be interpreted as real-world validation.


- Module 10 — Cronbach's Alpha: 0.222298152996119.

- Module 10 — Split-Half Correlation: 0.1020404952819738.

- Module 10 — Spearman-Brown Reliability: 0.1851846564964298.

- Module 10 — Percentage Agreement: 94.0.

- Module 10 — Cohen's Kappa: 0.8051948051948052.

- Module 10 — Spearman Rank Correlation: 0.1143619498098183.

- Module 11 — NLP accuracy: 0.0.

- Module 11 — NLP macro F1: 0.0.

- Module 13 — Lowest recorded cross-validation RMSE: Linear Regression (6.2679).

- Module 14 — Model benchmarking was performed using held-out test data and baseline comparisons.

- Module 15 — A PyTorch feed-forward neural network was trained and evaluated independently.

- Module 16 — Monte Carlo experiments were performed to compare alternative synthetic scoring strategies.

- Module 16 — Measurement noise experiments examined ranking stability under different synthetic noise conditions.


## 7.1 Statistical Reliability Results — Module 10

| Metric | Result |
| --- | --- |
| Cronbach's Alpha | 0.222298152996119 |
| Split-Half Correlation | 0.1020404952819738 |
| Spearman-Brown Reliability | 0.1851846564964298 |
| Percentage Agreement | 94.0 |
| Cohen's Kappa | 0.8051948051948052 |
| Spearman Rank Correlation | 0.1143619498098183 |

### Correlation Matrix

| Unnamed: 0 | quiz_score | assignment_score | concept_score | participation_score |
| --- | --- | --- | --- | --- |
| quiz_score | 1.0 | 0.1559370498887166 | 0.0630107639513471 | -0.0256849380897479 |
| assignment_score | 0.1559370498887166 | 1.0 | 0.0636517094540806 | 0.1375745303331564 |
| concept_score | 0.0630107639513471 | 0.0636517094540806 | 1.0 | 0.0450282444656211 |
| participation_score | -0.0256849380897479 | 0.1375745303331564 | 0.0450282444656211 | 1.0 |

### Evaluator Agreement Matrix

| Evaluator A | Below Threshold | Meets Threshold |
| --- | --- | --- |
| Below Threshold | 16 | 4 |
| Meets Threshold | 2 | 78 |

The evaluator comparison uses simulated evaluator outputs.
The reported agreement metrics do not establish agreement
between independent human evaluators.

The low Cronbach's Alpha and split-half correlation require
careful interpretation. Assessment components may represent
different constructs, and internal consistency alone does not
establish validity or overall assessment quality.

## 7.2 NLP Feedback Analysis — Module 11

**Recorded NLP metrics:**

```json
{
  "accuracy": 0.0,
  "macro_precision": 0.0,
  "macro_recall": 0.0,
  "macro_f1": 0.0,
  "training_samples": 22,
  "testing_samples": 8
}
```

The experiment used a small synthetic feedback dataset.
The recorded test accuracy and macro F1 were both zero.

This result indicates that the classifier did not correctly
classify the examples in its small held-out test set.
It is not sufficient to conclude that TF-IDF or Logistic
Regression is generally ineffective for educational feedback.

The dataset size, vocabulary overlap, split composition,
and limited number of test examples constrain interpretation.

### Feedback Dataset Preview

| feedback | label | cleaned_feedback | tokens | filtered_tokens | stemmed_tokens | lemmatized_tokens |
| --- | --- | --- | --- | --- | --- | --- |
| The lessons are clear and the examples are helpful. | positive | the lessons are clear and the examples are helpful | ['the', 'lessons', 'are', 'clear', 'and', 'the', 'examples', 'are', 'helpful'] | ['lessons', 'clear', 'examples', 'helpful'] | ['lesson', 'clear', 'exampl', 'help'] | ['lesson', 'clear', 'example', 'helpful'] |
| I understand the concepts and enjoy the activities. | positive | i understand the concepts and enjoy the activities | ['i', 'understand', 'the', 'concepts', 'and', 'enjoy', 'the', 'activities'] | ['understand', 'concepts', 'enjoy', 'activities'] | ['understand', 'concept', 'enjoy', 'activ'] | ['understand', 'concept', 'enjoy', 'activity'] |
| The assignments helped me improve my knowledge. | positive | the assignments helped me improve my knowledge | ['the', 'assignments', 'helped', 'me', 'improve', 'my', 'knowledge'] | ['assignments', 'helped', 'improve', 'knowledge'] | ['assign', 'help', 'improv', 'knowledg'] | ['assignment', 'helped', 'improve', 'knowledge'] |
| The teacher explains the topic very clearly. | positive | the teacher explains the topic very clearly | ['the', 'teacher', 'explains', 'the', 'topic', 'very', 'clearly'] | ['teacher', 'explains', 'topic', 'very', 'clearly'] | ['teacher', 'explain', 'topic', 'veri', 'clearli'] | ['teacher', 'explains', 'topic', 'very', 'clearly'] |
| I feel confident about solving these questions. | positive | i feel confident about solving these questions | ['i', 'feel', 'confident', 'about', 'solving', 'these', 'questions'] | ['feel', 'confident', 'about', 'solving', 'these', 'questions'] | ['feel', 'confid', 'about', 'solv', 'these', 'question'] | ['feel', 'confident', 'about', 'solving', 'these', 'question'] |
| The learning material is useful and interesting. | positive | the learning material is useful and interesting | ['the', 'learning', 'material', 'is', 'useful', 'and', 'interesting'] | ['learning', 'material', 'useful', 'interesting'] | ['learn', 'materi', 'use', 'interest'] | ['learning', 'material', 'useful', 'interesting'] |
| The examples make learning easier. | positive | the examples make learning easier | ['the', 'examples', 'make', 'learning', 'easier'] | ['examples', 'make', 'learning', 'easier'] | ['exampl', 'make', 'learn', 'easier'] | ['example', 'make', 'learning', 'easier'] |
| I am happy with the teaching approach. | positive | i am happy with the teaching approach | ['i', 'am', 'happy', 'with', 'the', 'teaching', 'approach'] | ['happy', 'teaching', 'approach'] | ['happi', 'teach', 'approach'] | ['happy', 'teaching', 'approach'] |
| The exercises helped me understand the chapter. | positive | the exercises helped me understand the chapter | ['the', 'exercises', 'helped', 'me', 'understand', 'the', 'chapter'] | ['exercises', 'helped', 'understand', 'chapter'] | ['exercis', 'help', 'understand', 'chapter'] | ['exercise', 'helped', 'understand', 'chapter'] |
| The course is well organized and informative. | positive | the course is well organized and informative | ['the', 'course', 'is', 'well', 'organized', 'and', 'informative'] | ['course', 'well', 'organized', 'informative'] | ['cours', 'well', 'organ', 'inform'] | ['course', 'well', 'organized', 'informative'] |

### Word Frequency Analysis

| word | frequency |
| --- | --- |
| understand | 6 |
| learning | 5 |
| need | 5 |
| examples | 4 |
| concepts | 4 |
| difficult | 4 |
| more | 4 |
| lessons | 3 |
| assignments | 3 |
| topic | 3 |
| questions | 3 |
| useful | 3 |
| additional | 3 |
| clear | 2 |
| helped | 2 |

### Bigram Analysis

| bigram | frequency |
| --- | --- |
| understand concepts | 3 |
| learning material | 2 |
| need additional | 2 |
| additional learning | 1 |
| additional guidance | 1 |
| assignments helped | 1 |
| assignments useful | 1 |
| basic questions | 1 |
| benefit additional | 1 |
| clear confusing | 1 |
| additional time | 1 |
| advanced ones | 1 |
| assignments difficult | 1 |
| confident solving | 1 |
| concepts enjoy | 1 |

## 7.3 Feature Selection — Module 12

### Mutual Information Ranking

| feature | mutual_information_score |
| --- | --- |
| mean_assessment_score | 0.6193513936915713 |
| academic_average | 0.3904974768401552 |
| highest_assessment_score | 0.2705774875241125 |
| lowest_assessment_score | 0.2691218934649249 |
| participation_score | 0.1324851093334675 |
| concept_score | 0.1230212467805635 |
| engagement_score | 0.1085594317501814 |
| quiz_score | 0.0753836658504445 |
| concept_deviation | 0.0476972942531017 |
| assessment_score_std | 0.0449525396388885 |
| quiz_deviation | 0.0071341364400621 |
| assignment_score | 0.0045737142877309 |
| score_range | 0.0 |
| assignment_deviation | 0.0 |

### F-Regression Ranking

| feature | f_regression_score | p_value |
| --- | --- | --- |
| mean_assessment_score | 221.0909850195193 | 1.7930060255979105e-24 |
| academic_average | 122.16302434606295 | 1.2475002603445145e-17 |
| highest_assessment_score | 52.58500444615803 | 2.6070470168039305e-10 |
| lowest_assessment_score | 44.10122833995055 | 3.767998872336884e-09 |
| concept_score | 41.307758306543526 | 9.4778587066188e-09 |
| quiz_score | 17.307737289086198 | 8.107042964169362e-05 |
| participation_score | 15.570201836333643 | 0.0001727075014395 |
| engagement_score | 15.570201836333643 | 0.0001727075014395 |
| assignment_score | 15.335093758762309 | 0.000191581595671 |
| concept_deviation | 5.348237242572521 | 0.0233808599895222 |
| assignment_deviation | 2.6064498848526982 | 0.1104681717108771 |
| score_range | 0.1906499207739937 | 0.6635825641711286 |
| assessment_score_std | 0.1230423604369219 | 0.726703556191211 |
| quiz_deviation | 0.1105039235053109 | 0.7404628744419758 |

Feature selection was performed against a synthetically
generated target. The rankings demonstrate the methods,
but should not be interpreted as evidence of feature
importance for real student outcomes.

## 7.4 Machine Learning — Module 13

### Cross-validation Results

| model | cv_mae | cv_rmse | cv_r2 |
| --- | --- | --- | --- |
| Linear Regression | 5.394346248659325 | 6.267918136080249 | 0.6962916417747078 |
| Gradient Boosting | 6.024722721461961 | 7.157753946889605 | 0.6058544808808837 |
| Random Forest | 6.1595556690616 | 7.279965892996529 | 0.5905124238021401 |

The recorded cross-validation comparison selected
Linear Regression based on the lowest mean RMSE.

## 7.5 Model Benchmarking — Module 14

### Held-out Evaluation Results

| model | MAE | MSE | RMSE | R2 | Median Absolute Error | Explained Variance |
| --- | --- | --- | --- | --- | --- | --- |
| Linear Regression | 5.796435057044073 | 54.82547500904419 | 7.40442266547799 | 0.7133260339995137 | 3.89760622651157 | 0.7284030918763058 |
| Mean Baseline | 12.571078343064878 | 216.47845079545044 | 14.713206679560049 | -0.1319324827178516 | 11.625321681893674 | -2.220446049250313e-16 |
| Median Baseline | 12.825803457135208 | 232.155817420664 | 15.236660310601664 | -0.2139070185728029 | 12.135584676875542 | -2.220446049250313e-16 |

### Prediction Error Analysis

| actual_score_band | student_count | mean_actual_score | mean_predicted_score | mean_absolute_error | maximum_absolute_error |
| --- | --- | --- | --- | --- | --- |
| Below 40 | 0 |  |  |  |  |
| 40 to 60 | 5 | 56.11975485536804 | 61.69983933935938 | 6.247632317501553 | 15.18958610428362 |
| 60 to 80 | 9 | 70.64412587272388 | 68.18909106245722 | 4.991560796850105 | 9.658420990213417 |
| Above 80 | 6 | 89.78790475153276 | 83.16015602124564 | 6.627748730287124 | 18.880474727135063 |

The recorded Linear Regression test results were:

- MAE: 5.7964
- MSE: 54.8255
- RMSE: 7.4044
- R-squared: 0.7133

These values describe performance on the synthetic
target and held-out sample used in this experiment.

## 7.6 PyTorch Deep Learning — Module 15

The recorded neural-network test results were:

- MAE: 8.9291
- RMSE: 10.9496
- R-squared: 0.3731

The recorded PyTorch model did not outperform the
selected Linear Regression model on the held-out
synthetic test data.

This comparison illustrates why model complexity
should not be assumed to guarantee better performance.

## 7.7 Monte Carlo Simulation — Module 16

### Monte Carlo Results

| scenario | average_score | average_score_std | average_ranking_correlation | ranking_correlation_std |
| --- | --- | --- | --- | --- |
| Academic Focus | 63.16876264397453 | 12.791458664614863 | 1.0 | 0.0 |
| Engagement Focus | 62.20088404162691 | 12.087440311290964 | 0.921348604068604 | 0.0034187175926257 |
| Equal Weight | 62.68482334280072 | 12.225720369334162 | 0.981068695868696 | 0.0009142551174484 |

### Measurement Noise Experiment

| noise_level | mean_ranking_correlation | ranking_correlation_std |
| --- | --- | --- |
| 0.0 | 1.0 | 0.0 |
| 2.0 | 0.996265555865556 | 0.0002025197407886 |
| 5.0 | 0.9781356025356028 | 0.0012308898320523 |
| 8.0 | 0.9469728713728716 | 0.0023876146587859 |
| 12.0 | 0.8918109554109556 | 0.0058781211091621 |
| 16.0 | 0.8291412591412592 | 0.0072695997254525 |
| 20.0 | 0.7620905733656479 | 0.0110331227388544 |

The simulation used 1,000 virtual students and
100 Monte Carlo runs.

The measurement-noise experiment examined ranking
correlation under different levels of synthetic noise.

These findings depend on the assumptions used to generate
the simulated population and do not establish fairness
or real-world student-ranking stability.

## 7.8 API Engineering — Module 17

The FastAPI prototype includes:

- GET /
- GET /health
- POST /evaluate
- POST /predict
- GET /data/summary
- GET /model/info

The recorded endpoint tests returned HTTP 200 for
the normal test requests and HTTP 422 for invalid
score and weight inputs.

The API was tested locally using FastAPI TestClient
inside Google Colab. It was not publicly deployed.

# 8. Ethical Considerations

Any future educational evaluation system should consider:

- Student privacy and data protection.
- Informed consent and appropriate data governance.
- Transparent assessment criteria.
- Bias and fairness evaluation.
- Human oversight of consequential decisions.
- Appropriate interpretation of uncertainty.

Automated scores and predictions should not be used
as the sole basis for high-impact educational decisions.

# 9. Research Limitations


- The student assessment dataset is synthetic.

- The prediction target is generated using an artificial formula and random noise, rather than observed future outcomes.

- Predictive metrics on this synthetic target do not establish generalization to real student populations.

- The NLP feedback corpus contains only 30 synthetic examples.

- The recorded NLP test accuracy and macro F1 are both zero; the small test set makes performance estimates highly uncertain.

- The evaluator outputs in Module 10 are simulated and do not represent independent human raters.

- Low internal consistency requires interpretation in light of the assessment components and intended constructs.

- The PyTorch model did not outperform the selected Scikit-learn model in the recorded test experiment.

- The simulation uses assumed latent ability and engagement variables rather than observed classroom behaviour.

- Ranking stability does not independently establish fairness.

- The API was tested locally using TestClient and was not publicly deployed or production-hardened.


# 10. Future Research Directions


- Evaluate the scoring framework using appropriately governed real educational assessment datasets.

- Validate assessment rubrics with education-domain experts.

- Conduct inter-rater reliability studies using independent human evaluators.

- Build a larger, diverse, independently labelled feedback corpus.

- Evaluate NLP models using stratified evaluation and appropriate baselines.

- Validate predictive models against genuinely observed future student outcomes.

- Perform external and temporal validation.

- Investigate fairness using clearly defined metrics and appropriate data.

- Extend the simulation engine to examine learning trajectories and interventions.

- Strengthen API security, authentication, persistence, monitoring, and deployment.


# 11. Conclusion

EduEval AI demonstrates a modular technical workflow
for educational evaluation research and engineering.

The project integrates data processing, assessment scoring,
statistical analysis, NLP, machine learning, deep learning,
simulation, and API development.

The experiments provide a practical demonstration of
method implementation and evaluation on synthetic data.

Further empirical investigation using appropriately
governed real educational data, expert-reviewed assessment
rubrics, and independent validation is necessary before
drawing conclusions about actual student outcomes.

# 12. Reproducibility

The project was developed as sequential modules in
Google Colab.

To reproduce the workflow:

1. Open the complete notebook in Google Colab.
2. Execute the notebook sequentially from the beginning.
3. Review the generated experiment outputs.
4. Inspect the saved research report.
5. Compare reported metrics with the corresponding
   CSV and JSON files.

---

**Project:** EduEval AI

**Author:** Anand Mohan Jha

**Status:** Research and engineering prototype
