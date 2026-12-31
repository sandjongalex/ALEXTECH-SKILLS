# Deep Learning and Model Training

## Model families

Select architecture according to data structure and task:
- Multilayer perceptrons for suitable fixed-size feature vectors.
- Convolutional networks for spatially local image or signal patterns.
- Recurrent networks or temporal convolution for sequence tasks where appropriate.
- Transformers for sequence, language, vision, and multimodal tasks when their compute and data requirements are justified.
- Autoencoders and related methods for representation learning or selected anomaly-detection tasks.

Architecture names do not establish suitability. Compare against a simpler baseline and the actual deployment constraints.

## Training loop

A sound training process includes:
1. Validate dataset and batch shapes, dtypes, label ranges, and preprocessing.
2. Initialize model and optimizer explicitly.
3. Compute predictions and a task-appropriate loss.
4. Backpropagate gradients and update parameters.
5. Track training and validation metrics separately.
6. Save checkpoints and experiment metadata.
7. Select checkpoints using validation criteria.
8. Evaluate once on the held-out test set after decisions are finalized.

Check tensor dimensions, device placement, numerical stability, gradient flow, and data-loader behavior. A decreasing training loss does not prove useful generalization.

## Optimization concepts

Explain the role of:
- Loss functions and their assumptions.
- Gradient descent and optimizers.
- Learning rate and scheduling.
- Batch size and gradient accumulation.
- Initialization and normalization.
- Regularization, weight decay, dropout, and augmentation.
- Early stopping and checkpoint selection.

Do not prescribe hyperparameters as universal constants. Establish a baseline configuration and tune systematically.

## Diagnose training behavior

| Observation | Possible causes | Investigation |
|---|---|---|
| Training and validation loss remain high | Underfitting, poor features, incorrect labels, optimization failure | Inspect data, baseline, capacity, gradients, and learning rate |
| Training improves but validation worsens | Overfitting, leakage in validation, distribution mismatch | Review split, regularization, data volume, and validation representativeness |
| Both losses fluctuate sharply | Learning rate, small/noisy batches, unstable normalization | Inspect learning rate, batch composition, gradients, and numerical ranges |
| Very high metrics immediately | Leakage, duplicate samples, target contamination, evaluation bug | Audit split, features, labels, and metric implementation |
| NaN or infinite loss | Invalid inputs, unstable operations, overflow, invalid labels | Check data ranges, precision, loss inputs, and gradients |

Use learning curves and controlled experiments to distinguish causes. Avoid changing many variables at once.

## Transfer learning and fine-tuning

Verify source model license, permitted use, architecture, input preprocessing, label mapping, and checkpoint provenance. Freeze or unfreeze layers based on dataset size and task similarity, then validate the choice empirically. Prevent validation/test examples from entering training through pretraining or data augmentation pipelines where the evaluation requires independence.

## Class imbalance and calibration

A model's raw score is not automatically a calibrated probability. Evaluate calibration when probability interpretation matters. Threshold selection should reflect the costs of false positives and false negatives and must use validation data, not the final test set.

## Compute and reproducibility

Record hardware, accelerator, software versions, precision mode, batch size, training duration, memory, and checkpoint-selection rule. Mixed precision, distributed training, and compilation can affect numerical behavior and compatibility. Verify current framework documentation for supported configurations.

## Responsible reporting

Report failed runs and relevant uncertainty. Avoid claiming a model is state-of-the-art or production-ready from a single metric or small benchmark. Include dataset limitations, known failure modes, and the conditions under which results were obtained.
