# Model evaluation report

## Cross-validation (training data only)

| name | accuracy | precision | recall | f1 | roc_auc | pr_auc | pr_auc_std | train_pr_auc | pr_auc_gain_vs_dummy |
|---|---|---|---|---|---|---|---|---|---|
| HistGradientBoosting (tuned) | 0.7927 | 0.7971 | 0.5915 | 0.679 | 0.8576 | 0.8267 | 0.0026 | 0.914 | 0.456 |
| HistGradientBoosting | 0.7915 | 0.8178 | 0.563 | 0.6668 | 0.8564 | 0.825 | 0.0008 | 0.8601 | 0.4543 |
| Random Forest (tuned) | 0.7926 | 0.8001 | 0.5873 | 0.6774 | 0.8554 | 0.824 | 0.0005 | 0.9288 | 0.4533 |
| Random Forest | 0.79 | 0.8211 | 0.5544 | 0.6618 | 0.8549 | 0.8228 | 0.0001 | 0.9153 | 0.452 |
| Logistic Regression | 0.7778 | 0.8416 | 0.494 | 0.6224 | 0.8268 | 0.7955 | 0.0012 | 0.8035 | 0.4247 |
| Logistic Regression (balanced) | 0.759 | 0.6619 | 0.7156 | 0.6877 | 0.8268 | 0.7949 | 0.0014 | 0.8032 | 0.4241 |
| Decision Tree | 0.7766 | 0.8115 | 0.5278 | 0.6351 | 0.8327 | 0.7803 | 0.0042 | 0.8006 | 0.4096 |
| Dummy (stratified) | 0.5397 | 0.3788 | 0.3774 | 0.3781 | 0.5064 | 0.3738 | 0.001 | 0.3688 | 0.0031 |
| Dummy (most frequent) | 0.6293 | 0.0 | 0.0 | 0.0 | 0.5 | 0.3707 | 0.0 | 0.3707 | 0.0 |

## Untouched test set

| name | accuracy | precision | recall | f1 | roc_auc | pr_auc |
|---|---|---|---|---|---|---|
| Dummy baseline | 0.6291 | 0.0 | 0.0 | 0.0 | 0.5 | 0.3709 |
| Final @ 0.5 | 0.8001 | 0.8096 | 0.6026 | 0.6909 | 0.8704 | 0.8393 |
| Final @ 0.375 | 0.782 | 0.6793 | 0.7809 | 0.7266 | 0.8704 | 0.8393 |

Selected model: HistGradientBoosting (tuned). Threshold: 0.375. Confusion matrix: TN=11748, FP=3263, FN=1939, TP=6911.

## Sensitivity (training CV PR-AUC)

| name | CV PR-AUC |
|---|---|
| Chosen feature set | 0.8267 |
| Without deposit_type | 0.8124 |
| Plus total_of_special_requests | 0.8585 |
| Plus post-booking columns (LEAKY) | 0.9121 |

## Temporal check

| name | accuracy | precision | recall | f1 | roc_auc | pr_auc |
|---|---|---|---|---|---|---|
| later arrivals | 0.7271 | 0.6306 | 0.7695 | 0.6931 | 0.8128 | 0.7746 |

## Permutation importance

| name | pr_auc_drop |
|---|---|
| deposit_type | 0.3052 |
| previous_cancellations | 0.0679 |
| lead_time | 0.0595 |
| market_segment | 0.0491 |
| customer_type | 0.0428 |
| agent | 0.0276 |
| adr | 0.0167 |
| previous_bookings_not_canceled | 0.0088 |
| stays_in_week_nights | 0.0082 |
| arrival_date_week_number | 0.0068 |
| meal | 0.0057 |
| adults | 0.0044 |