
F26-04 — PHASE 4 EVALUATION DELIVERABLES
========================================

CONTENTS
--------
This package contains standardized query-level predictions, evaluation
metrics, DPA ablation results, validation results, and figures.

1. STANDARDIZED PREDICTIONS
---------------------------
The four available query-level prediction files are:

- resnet18_standardized_predictions.csv
- matching_style_standardized_predictions.csv
- ridge_official_predictions.csv
- relation_network_reconstructed_predictions.csv

Each uses the following seven-column schema:

query_id, true_label, predicted_label, model_name, shot,
episode_id, split

The official Split A evaluation contains:
- 600 episodes per shot setting
- 60 queries per episode
- 36,000 prediction rows per shot
- 108,000 rows per model across 1-, 5-, and 10-shot
- 2,500 unique query images

Repeated query IDs across episodes are expected.

For matching predictions across models, use:
split, shot, episode_id, query_id

2. IMPORTANT METHOD CAVEATS
---------------------------

RIDGE:
The supplied Ridge query-level predictions are a reconstruction using
ResNet-18 embeddings and sklearn RidgeClassifier(alpha=1.0).
The original Ridge implementation and alpha were not recovered.
The historical aggregate Ridge results in consolidated_results.csv
are preserved separately and must not be silently replaced by the
reconstructed results.

RELATION NETWORK:
The supplied Relation Network predictions are reconstructed using
the available checkpoint. The architecture dimensions were inferred
from checkpoint weights. ReLU and sigmoid activations and mean
support-prototype aggregation were assumed because the original
implementation was unavailable.
These are reconstructed results, not verified original outputs.

FEW-SHOT FINE-TUNING:
Only historical aggregate accuracies are available:
1-shot: 44.863891%
5-shot: 65.711115%
10-shot: 72.305560%

The original training code, checkpoint, and query-level predictions
were not found. Therefore, no standardized fine-tuning prediction
file is included.

3. DPA ABLATION AND BASE VALIDATION
-----------------------------------
DPA ablation uses a separate custom evaluation sampler:
600 episodes, seed 42, 10 support and 15 query images per class.

These results must NOT be treated as directly comparable to the
official Split A main comparison.

The component validation results are from base-class validation,
not novel-class testing.

4. LABELS
---------
All standardized prediction files preserve original dataset labels.
The novel classes are original labels 1, 3, 4, and 6.
They are not remapped episodic labels 0, 1, 2, and 3.

5. STATISTICAL INTERPRETATION
-----------------------------
Do not claim statistical significance from these results.
No paired formal significance tests were performed.

END
