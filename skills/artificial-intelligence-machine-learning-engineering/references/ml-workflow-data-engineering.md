# ML Workflow and Data Engineering

## Problem formulation

Translate a business or scientific objective into a prediction or decision task. Define the unit of analysis, prediction time, target, prediction horizon, available features at prediction time, and the action that follows the prediction. Confirm that the target is observable and that the task is not merely a proxy for a different outcome.

Write acceptance criteria before selecting a model. Include quality, latency, resource, fairness, privacy, and operating constraints where relevant.

## Data provenance and governance

For every dataset, record:
- Source, owner, collection method, collection period, and geographic or operational scope.
- Permission, license, consent or other legal basis, and allowed purposes.
- Schema, units, label definitions, known collection biases, and quality checks.
- Personal or sensitive fields, retention rules, access controls, and deletion process.
- Version, checksum or immutable identifier, and transformation history.

Do not assume that publicly accessible data is unrestricted for every use. Minimize collected fields and avoid retaining raw personal data without a justified need.

## Data quality checks

Inspect:
- Missingness, duplicates, invalid values, impossible ranges, inconsistent units, and timestamp problems.
- Label noise, annotation disagreement, class imbalance, and ambiguous classes.
- Sampling bias, class coverage, rare operating conditions, and changes over time.
- Train/serve skew and differences between training and production preprocessing.

Document exclusions and transformations. Avoid silently deleting inconvenient observations.

## Splitting and leakage

Choose splits that simulate the real generalization target:
- Random stratified splits can suit independent, identically distributed examples.
- Group splits are needed when multiple rows belong to the same person, customer, patient, asset, site, or recording.
- Time-based splits are needed for forecasting and future prediction.
- Geographic or site-based splits can test transfer to new locations.
- Nested validation may be useful when model selection itself needs an unbiased estimate.

Leakage can enter through identifiers, post-outcome features, duplicated records, preprocessing fit on all data, future timestamps, labels encoded in filenames, or augmentation performed before splitting. Fit imputers, scalers, encoders, feature selection, and other learned transformations on training data only.

Keep validation data for selection and threshold tuning. Reserve the final test set for a limited final evaluation after decisions are frozen.

## Baselines and feature engineering

Build a baseline before optimizing. Candidates include a constant predictor, simple statistical model, transparent rule, or existing process. Compare the ML approach to the current operational solution, not only to another model.

Feature engineering must respect information available at inference time. Document units, aggregation windows, categorical handling, and missing-value behavior. Avoid target leakage disguised as feature engineering.

## Imbalance and sampling

Choose stratification, class weights, resampling, or threshold adjustment based on the task and data. Perform resampling only within training folds. Report per-class results and the effect on precision, recall, calibration, and operational error costs.

## Reproducible data pipelines

A pipeline should make these stages explicit:
1. Acquire or load a versioned dataset.
2. Validate schema and constraints.
3. Clean and transform using training-fitted parameters.
4. Split according to the deployment scenario.
5. Produce features and labels.
6. Record lineage and quality statistics.
7. Export artifacts with versioned metadata.

A reproducible experiment should identify data version, code revision, configuration, environment, random seeds where meaningful, and output artifact. Seeds do not guarantee bitwise determinism across hardware or library versions; state this limitation when relevant.

## Review questions

- Would the same feature exist at the exact moment a production prediction is requested?
- Can related records cross the train/test boundary?
- Is the test set representative of the intended deployment population?
- Are labels consistent and independently verified?
- Does the baseline already meet the requirement more safely or cheaply?
- Are data rights, retention, and privacy controls documented?
