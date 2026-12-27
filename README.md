# LLM complaint classifier: evaluation and AI risk assessment

How accurately can a large language model sort customer complaints into categories, and is the more expensive model worth paying for? This project tests two Claude model tiers against human labels on 409 airline complaint tweets. It reports the results with confidence intervals and a significance test, and adds a one-page AI risk assessment.

## Key findings

- **The cheaper model did better on this task.** Claude Haiku 5.5 reached a macro-F1 of 0.816, against 0.780 for Claude Sonnet 5.6. The difference is statistically significant (McNemar's exact test, p = 0.011).
- **It cost about 13 times less:** $0.07 per 1,000 tweets against $0.94.
- **Category definitions drove more error than model choice.** Both models put about half of the flight attendant complaints under Customer Service Issue, which became a catch-all: its precision was 0.52 for Haiku and 0.46 for Sonnet. The prompt described that category as covering "staff", which overlaps with flight attendants. Haiku's one invalid reply shows the reasoning: it settled on Customer Service Issue "since it concerns staff behavior and support".
- **On the evidence here, the classifier is fit to suggest labels for a person to check, not to route complaints automatically.** See the [risk assessment](RISK_ASSESSMENT.md).

These results hold for this prompt and dataset. They don't show that Haiku outperforms Sonnet in general.

## Results

| Model | Macro-F1 (95% CI) | Accuracy | Invalid replies | Cost per 1,000 tweets |
|---|---|---|---|---|
| Claude Haiku 5.5 | 0.816 (0.779 to 0.849) | 81.4% | 1 | $0.070 |
| Claude Sonnet 5.6 | 0.780 (0.740 to 0.817) | 77.8% | 0 | $0.941 |

Difference in macro-F1 (Haiku minus Sonnet): 95% CI 0.010 to 0.064. Of the tweets where only one model was right, Haiku was right on 23 and Sonnet on 8.

**F1 by category**

| Category | Tweets | Haiku 5.5 | Sonnet 5.6 |
|---|---|---|---|
| Bad Flight | 50 | 0.872 | 0.870 |
| Cancelled Flight | 50 | 0.941 | 0.938 |
| Customer Service Issue | 50 | 0.667 | 0.628 |
| Damaged Luggage | 29 | 0.964 | 0.945 |
| Flight Attendant Complaints | 50 | 0.485 | 0.438 |
| Flight Booking Problems | 50 | 0.854 | 0.804 |
| Late Flight | 50 | 0.833 | 0.783 |
| Lost Luggage | 50 | 0.922 | 0.891 |
| longlines | 30 | 0.808 | 0.723 |

Haiku scored at or above Sonnet in every category. With 29 to 50 tweets per category the intervals are wide, so the comparison is made overall, not category by category. Intervals for each category are in `per_category_metrics.csv`.

![Confusion matrices for both models](confusion_matrices.png)

The most common errors, for both models, were flight attendant complaints labelled Customer Service Issue (25 of 50 for Haiku, 28 of 50 for Sonnet), booking problems labelled Customer Service Issue, and Bad Flight or long-queue tweets labelled Late Flight.

## Method

1. **Data:** the [Twitter US Airline Sentiment](https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment) dataset: 14,640 tweets about six US airlines from February 2015, labelled by crowd workers. Negative tweets carry a complaint reason and a confidence score.
2. **Ground truth:** negative tweets with reason confidence of 0.7 or above (3,752). "Can't Tell" (263 tweets) was excluded because it has no usable label.
3. **Sample:** stratified, up to 50 tweets per category with a fixed random seed, keeping all of the two small categories: 409 tweets across 9 categories. Because the sample is balanced, macro-F1 is the headline metric; accuracy does not reflect the real mix of complaints.
4. **Classification:** each model was given the same prompt listing the 9 categories with short descriptions, and asked to reply with one category name. The prompt was frozen after a 10-tweet format check and not changed after seeing results. A reply that wasn't exactly one category name counted as wrong.
5. **Evaluation:** per-category precision, recall and F1; macro-F1 with bootstrap 95% confidence intervals (2,000 resamples); McNemar's exact test between the two models; cost from the actual token counts at published API prices (December 2026).

## Limitations

- The prompt's format was checked on Haiku only, which may favour it.
- "Correct" means agreeing with crowd labels. The categories overlap, so some disagreements may be defensible.
- One prompt, one run, one dataset: short US tweets from 2015.
- Results by airline can't be tested reliably: Virgin America has only 6 tweets in the sample.

## Next steps

- Rewrite the category definitions so they don't overlap, and test the revised prompt on a fresh labelled sample, not this one.
- Format-check every model tier equally.
- Test whether disagreement between the two tiers is a useful flag for sending a tweet to human review.

## Files

| File | What it is |
|---|---|
| `llm_complaint_classifier_eval.ipynb` | The notebook: data preparation, the prompt, classification and evaluation |
| `RISK_ASSESSMENT.md` | One-page AI risk assessment using ISO/IEC 23894 and ISO/IEC 42001 concepts |
| `predictions_no_text.csv` | Tweet IDs, human labels and both models' answers (tweet text removed) |
| `per_category_metrics.csv` | Precision, recall, F1 and F1 confidence intervals by category and model |
| `cost_comparison.csv` | Macro-F1 and cost by model |
| `confusion_matrices.png` | Confusion matrices for both models |

## Reproducing it

Download `Tweets.csv` from the Kaggle link above and open the notebook in Google Colab. Running the classification cells needs an Anthropic API key, stored as a Colab secret named `ANTHROPIC_API_KEY`; the full run cost about $0.41. The evaluation cells (steps 8 and 9) need only the labels, so they run without an API key: upload `predictions_no_text.csv` and change the file name in `pd.read_csv` to match. To see the tweet text, join `predictions_no_text.csv` to `Tweets.csv` on `tweet_id`.

## Data and licence

The dataset was published by Crowdflower under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The data files in this repository are derived from it and are shared under the same licence, for non-commercial use with attribution. Tweet text is not republished.

Built in Google Colab with AI-assisted coding, by Mohammad Ghumman.
