# Hotel booking cancellation prediction

**Which bookings are likely to cancel?** We compared three models on 72,646 hotel bookings, so a hotel can act on risky bookings instead of overbooking blindly.

**Result:** the chosen model was right **93%** of the time when it flagged a cancellation, and it caught **77%** of all cancellations.

![False alarms by model](images/false-alarms-by-model.png)

> University project for Data-Driven Decision Making, NOVA IMS, spring 2025/26. "Lorem Ipsum Hotel Group" is a course case study.

## The problem

The hotel overbooked to protect its revenue, and sometimes had to turn guests away. It then made its cancellation rules stricter, and lost bookings. Both problems came from not knowing which bookings would cancel.

**A false alarm costs more than a miss here.** If the hotel resells a room and the first guest arrives, that guest has no room. So we chose the model mainly on how often its warnings were right.

## What we did

1. **Cleaned the data in KNIME.** We removed bookings with no guests and filled in missing values.
2. **Split it 70/30**, keeping the same share of cancellations (42.2%) in both parts.
3. **Trained three models** and compared them on 21,746 bookings they had not seen.
4. **Scored 6,684 new bookings.** The model flagged 1,670 as likely to cancel.

![The modelling part of the KNIME workflow: decision tree, random forest and logistic regression](images/knime-models.png)

## Results

| Measure | Random Forest (chosen) | Decision Tree | Logistic Regression |
|---|---|---|---|
| Accuracy | **87.8%** | 84.4% | 81.5% |
| Warnings that were right (precision) | **93.2%** | 84.7% | 87.3% |
| Cancellations caught (recall) | 76.8% | **77.0%** | 65.8% |
| False alarms | **519** | 1,274 | 878 |
| Missed cancellations | 2,130 | **2,116** | 3,141 |

The Decision Tree caught about as many cancellations, but with more than twice the false alarms.

## What the data showed

- **Booking early means more risk.** Cancelled bookings were made 148 days ahead on average, against 74 days for the rest.
- **Special requests are a good sign.** Guests who arrived made 0.72 requests on average, against 0.25 for those who cancelled.
- **No guest who asked for parking cancelled** in this data.

## How a hotel could use it

- Send flagged guests an offer, such as an upgrade, in return for a non-refundable booking.
- Reopen some flagged rooms for sale, instead of overbooking the whole hotel.
- Adjust the cut-off: stricter in busy periods, looser in quiet ones.

## Limits

- **Deposit type may flatter the results.** Bookings marked "Non-Refundable" cancelled 99.8% of the time, which looks like a recording habit rather than guest behaviour. The next step is to retrain without it.
- The same validation data was used to compare the models and report the result.
- Guest behaviour changes, so the model would need regular checks and retraining.
- Parts of the report's text quote earlier Logistic Regression figures (2,956 missed cancellations and 1,132 false alarms). The results above use the final comparison table in the report.

## Files

| Path | What it is |
|---|---|
| `report/project_report.pdf` | The project report, with student numbers removed. Its annex lists the charts by name only |
| `workflow/hotel_cancellation.knwf` | The KNIME workflow. Import it with KNIME Analytics Platform |
| `images/` | Charts and workflow picture used on this page |

The course data is not included, so the workflow can be read but not run without it. The results above come from our final report, which used a random forest of 300 trees. The workflow shared here is an earlier version with 100 trees, and it stops at comparing the models. Its results are very close, and the random forest still wins:

| Measure | Final report, 300 trees | This workflow, 100 trees |
|---|---|---|
| Accuracy | 87.8% | 87.7% |
| Warnings that were right | 93.2% | 93.2% |
| False alarms | 519 | 513 |
| Missed cancellations | 2,130 | 2,160 |

## Team

Nirvânia Mendes, Helder Lopes and Chikereuba Edward (Teddy) Orisakwe.

**My part:** I built the KNIME workflow: cleaning the data, training and comparing the three models, and scoring the new bookings. I wrote the report with my teammates.
