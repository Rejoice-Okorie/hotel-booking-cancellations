# Why do hotel bookings get cancelled?

A Python data analysis of about 119,000 bookings from two hotels in Portugal (arrivals July 2015 to August 2017).

**Tools:** pandas, Matplotlib, seaborn, scikit-learn, Jupyter

## Key findings
- **37% of bookings were cancelled.** The city hotel (42%) was higher than the resort hotel (28%).
- **Earlier bookings cancel more:** 10% when booked within a week, 68% when booked over a year ahead.
- **Group bookings** cancel most (61%); direct bookings much less (15%).
- **Non-refundable bookings show a 99% cancellation rate.** This is counter-intuitive and probably reflects how bookings were recorded, so it needs checking before anyone acts on it.

![Cancellation rate by lead time](images/lead_time.png)

## Prediction
Models were trained on 2015-2016 arrivals and tested on 2017 arrivals.

| Model | Accuracy | Precision | Recall | ROC AUC |
|---|---|---|---|---|
| Baseline (nobody cancels) | 0.61 | 0.00 | 0.00 | 0.50 |
| Logistic regression | 0.76 | 0.80 | 0.50 | 0.81 |
| Random forest | 0.76 | 0.79 | 0.54 | 0.83 |

The random forest catches about half of cancellations, and about 8 in 10 of its warnings are correct.

## Recommendations to test
1. Send reconfirmation reminders for bookings made months in advance.
2. Review deposit and confirmation terms for group bookings.
3. Audit how non-refundable bookings are recorded.

## Limitations
- The data has about 32,000 identical rows and no booking ID. Without them, the cancellation rate falls to 28%, the lead-time effect is much weaker (8% to 41%) and ROC AUC drops to 0.77.
- Some values, such as special requests and daily rate, may have changed after booking, which could make the model look better than it would be in real use.
- Two hotels in one country, so results may not apply elsewhere. These are associations, not proof of cause.

## Run it
```
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Data source
Antonio, Almeida and Nunes (2019), *Hotel booking demand datasets*, Data in Brief 22. Downloaded from the [TidyTuesday repository](https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11).

## Business dashboard
`dashboard.html` shows bookings, revenue, cancelled value and market segments, with filters for hotel and year. Download it and open it in a browser.
