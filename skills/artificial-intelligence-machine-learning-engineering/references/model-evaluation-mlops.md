# Model Evaluation and MLOps

## Metrics by task

Choose metrics according to the target and the cost of errors.

| Task | Candidate metrics | Important caveats |
|---|---|---|
| Binary classification | Precision, recall, F1, ROC-AUC, PR-AUC, calibration | Report threshold and class prevalence; PR-AUC is often informative for rare positives |
| Multiclass classification | Per-class precision/recall/F1, macro/micro averages, confusion matrix | Weighted averages can hide poor minority-class performance |
| Regression | MAE, RMSE, median absolute error, R² | RMSE penalizes large errors; compare to a meaningful baseline |
| Ranking | NDCG, MAP, MRR, precision/recall at k | Define relevance labels and query-level aggregation |
| Forecasting | MAE, RMSE, MASE, task-specific interval coverage | Use temporal backtesting and avoid random shuffling |
| Object detection | AP/mAP, precision, recall, IoU | State IoU range, class averaging, image size, and confidence settings |
| Segmentation | IoU, Dice, per-class metrics | State class weighting and background treatment |
| Retrieval | Recall@k, precision@k, MRR, nDCG | Evaluate retrieval independently of generated responses |

No metric is universally best. Include the operational threshold and error costs where decisions are made.

## Evaluation design

- Use splits that reflect deployment, including temporal, grouped, geographic, or device-based splits when appropriate.
- Tune models and thresholds on validation data.
- Keep a final test set separate until the evaluation protocol is fixed.
- Report sample counts, class prevalence, dataset period, and known limitations.
- Include confidence intervals or repeated-run variability when the sample size or stochastic training warrants it.
- Perform slice analysis only where lawful, meaningful, and supported by adequate sample sizes.
- Investigate failures rather than hiding them in an aggregate score.

## Model cards and experiment records

For each release, record intended use, prohibited or unsupported use, training/evaluation data summary, model architecture, version, metrics, limitations, ethical considerations, hardware/software environment, and contact/ownership. Preserve experiment configuration, source revision, data identifier, preprocessing version, and artifact checksum.

## Deployment patterns

Choose batch, synchronous API, asynchronous queue, streaming, or on-device inference based on throughput, latency, availability, and connectivity. Define typed input/output contracts, validation, authentication, authorization, rate limits, timeouts, retries, and failure semantics.

Use staged rollout where practical:
- Offline validation.
- Shadow or replay evaluation.
- Canary release.
- Monitored rollout.
- Rollback to a known-good model and preprocessing package.

Do not silently change labels, units, score semantics, or response schemas between model versions.

## Monitoring

Monitor both software and model behavior:
- Service availability, errors, timeouts, throughput, and latency percentiles.
- CPU/GPU, memory, storage, and energy where relevant.
- Input schema violations, missingness, and data drift.
- Output distributions, confidence, class prevalence, and alert volume.
- Ground-truth quality and delayed performance metrics when labels become available.
- Cost, quota, and dependency/provider changes.

Input drift is not proof of performance degradation; stable input distributions do not prove stable quality. Use validated monitoring signals and investigate changes before retraining.

## Retraining and lifecycle

Define retraining triggers, approval, validation gates, artifact registration, deployment, rollback, and retirement. Avoid automatic retraining on unreviewed or poisoned data. Preserve lineage between dataset, code, configuration, model, and deployment.

## Incident response

Document how to disable or degrade gracefully, revert a release, protect affected users, preserve diagnostic evidence, communicate incidents, and recover service. For high-impact applications, define human review and escalation before launch.
