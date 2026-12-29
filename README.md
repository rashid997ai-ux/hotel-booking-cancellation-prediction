# Hotel Booking Cancellation Prediction

Binary classification: will a hotel booking be cancelled (or be a no-show)? Predicted **just after the booking is made**.

## Results (untouched test set, 23,861 bookings)
| Model | PR-AUC | ROC-AUC | Precision | Recall | F1 | Accuracy |
|---|---|---|---|---|---|---|
| Dummy baseline | 0.371 | 0.500 | 0.000 | 0.000 | 0.000 | 0.629 |
| HistGradientBoosting, tuned (threshold 0.375) | 0.839 | 0.870 | 0.679 | 0.781 | 0.727 | 0.782 |

On later arrivals (temporal check) PR-AUC is 0.775.

## Data
`hotel_booking.csv`: 119,390 rows, 36 columns. It is **not** included in this repository because it contains name, email, phone and card columns. Those columns are dropped on load.

## Method
- Leakage control: outcome and post-booking columns removed
- Group-aware stratified split, so identical feature rows never cross train and test
- `Pipeline` + `ColumnTransformer`; 3-fold cross-validation and tuning on training data only
- Dummy, Logistic Regression, Decision Tree, Random Forest, HistGradientBoosting
- Threshold chosen from out-of-fold training predictions

## Run
1. Install Python 3.12, then `pip install -r requirements.txt`
2. Put `hotel_booking.csv` next to the notebook
3. Open `Hotel_Booking_Cancellation_Prediction.ipynb` and choose **Restart & Run All**

## Files
- `models/cancellation_model.joblib`: fitted pipeline and threshold. It uses the notebook's `prepare_features` function, so load it after running that cell. Only load joblib files you trust.
- `reports/model_evaluation_report.md`
- `docs/technical_documentation.md`

## Limitations
The data is a later snapshot, so some booking-time values cannot be verified. The model relies strongly on `deposit_type`. Performance drops on later time periods.
