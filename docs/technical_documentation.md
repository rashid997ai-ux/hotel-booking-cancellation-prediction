# Technical documentation

## Data flow
CSV → drop personal columns → verify target → remove 180 zero-guest rows (119,210 left) → group-aware stratified split (95,349 train / 23,861 test) → pipeline.

## Pipeline
| Step | Component | Learns from data? |
|---|---|---|
| features | `FunctionTransformer(prepare_features)`: meal mapping, agent as category, `has_company`, invalid `adr` to missing, `total_nights`, `total_guests` | No |
| preprocess | `ColumnTransformer`: median imputer + `StandardScaler` (15 numeric); `OneHotEncoder(min_frequency=100)` (9 categorical); 142 output columns | Yes, training rows only |
| model | `HistGradientBoostingClassifier(learning_rate=0.1, max_iter=100, max_leaf_nodes=127, l2_regularization=1.0)` | Yes |

## Input contract
The 22 raw columns listed in `BASE` in the notebook. Unknown categories are handled by the encoder.

## Design decisions
| Decision | Reason |
|---|---|
| Prediction point = just after booking | Gives the hotel time to act |
| PR-AUC as selection metric | Positive class is the minority (37%) |
| Group split | 31,994 rows repeat another row once personal columns are removed |
| Duplicates kept | They can be genuine group bookings; there is no booking ID to prove otherwise |
| Outliers kept | Mostly real bookings |
| `class_weight` instead of resampling | Simple; compared on Logistic Regression and in the Random Forest search |
| 3 folds, 4 search candidates | Compute limit |
