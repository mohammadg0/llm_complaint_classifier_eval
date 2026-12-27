# AI risk assessment: LLM complaint classifier

A one-page assessment of the classifier evaluated in this repository. It uses the risk process in ISO/IEC 23894 (context, identification, analysis, evaluation, treatment, monitoring) and the ISO/IEC 42001 ideas of intended use, impact assessment and human oversight. It is a portfolio exercise on public data, not a certified assessment.

## 1. Context and intended use

**System:** a large language model labels a negative customer tweet with one of nine complaint reasons (for example Late Flight, Lost Luggage, Customer Service Issue).

**Assumed use:** a hypothetical airline customer-care team uses the label to suggest which team should pick up the complaint and to report complaint trends. People still read and answer every complaint.

**Out of scope:** replying to customers, deciding compensation, and anything involving safety, injury or discrimination claims. These always go to a person.

**Evidence base:** 409 tweets from the Twitter US Airline Sentiment dataset (February 2015), with crowd labels at confidence 0.7 or above. Two model tiers were tested: Claude Haiku 5.5 (macro-F1 0.816) and Claude Sonnet 5.6 (macro-F1 0.780; McNemar p = 0.011).

**Risk criteria:** likelihood and consequence each rated Low, Medium or High. A risk rated High on either, with the other at least Medium, needs treatment before use.

## 2. Risk register

| # | Risk | Evidence | Likelihood | Consequence | Rating | Treatment |
|---|---|---|---|---|---|---|
| R1 | **Overlapping categories cause misrouting.** Flight attendant complaints are labelled Customer Service Issue, so they miss the cabin crew team and distort trend reports | 25 of 50 flight attendant tweets (Haiku) and 28 of 50 (Sonnet) went to Customer Service Issue, whose precision fell to 0.52 and 0.46. The prompt described that category as covering "staff", and Haiku's one invalid reply chose it "since it concerns staff behavior and support" | High (observed) | Medium | **High** | Rewrite the category definitions so they don't overlap; test the revised prompt on a fresh labelled sample, not this one; send crew-related tweets predicted as Customer Service Issue to review |
| R2 | **Personal data sent to a third-party model.** Live tweets carry usernames and may carry booking references | Not tested here: public dataset only | Medium | High | **High** | Data protection impact assessment and a processing agreement before use; strip handles and reference numbers before sending; keep no prompts or outputs longer than needed |
| R3 | **Scores overstate real-world performance.** "Correct" means agreeing with crowd labels on 2015 US tweets in a balanced sample | Labels are crowd-sourced; short texts; one prompt, one run | Medium | Medium | **Medium** | Re-test on the organisation's own labelled complaints before use; report confidence intervals, not single scores |
| R4 | **Uneven performance across customer groups.** Accuracy may differ by airline, route or writing style | Not testable here: Virgin America had only 6 tweets in the sample | Medium | Medium | **Medium** | Evaluate by segment, with enough examples in each, before use |
| R5 | **Drift.** New complaint types, changing language or a model version change lower accuracy over time | Model versions are retired on a published schedule | Medium | Medium | **Medium** | Pin the model version; re-run this evaluation on any change; monthly audit (see section 4) |
| R6 | **Unusable output.** The model replies in a format the system can't read | 1 of 409 Haiku replies (correct label plus extra text); 0 for Sonnet | Low | Low | **Low** | Strict exact-match check; anything that fails goes to the human queue |
| R7 | **Choosing the expensive tier without evidence.** A stronger model is assumed better and costs more for no gain | Sonnet cost about 13 times as much ($0.94 against $0.07 per 1,000 tweets) and scored lower here | Medium | Low | **Low** | Pick the tier from evaluation results, and repeat the comparison when either model changes |
| R8 | **Biased comparison.** The prompt's format was checked on Haiku only, which may favour it | 10-tweet format test run on Haiku only | Medium | Low | **Low** | Format-test every tier equally in the next version; state this limitation in the results |

## 3. Human oversight

A person reviews a complaint when:
- the reply fails the format check (R6)
- the two model tiers give different labels (a possible ambiguity flag, not yet tested)
- the tweet mentions safety, injury or discrimination, whatever label it gets
- the predicted label is Customer Service Issue and the tweet mentions crew (until R1 is treated)

## 4. Monitoring and review

| Measure | Threshold that triggers a review |
|---|---|
| Accuracy on a monthly random audit of 200 human-labelled complaints | More than 5 points below the baseline set at launch |
| Macro-F1 on a fresh labelled sample of about 400 (quarterly) | Falls below 0.75 |
| Invalid replies | Above 1% |
| Flight attendant tweets labelled Customer Service Issue | Above 20% after treatment |
| Cost per 1,000 complaints | Rises by more than 25% |
| Model version | Any change: re-run the full evaluation |

## 5. Decision

The classifier is suitable for **decision support** (suggested labels that a person checks) but not for **automatic routing** until R1 and R2 are treated and the system has been re-tested on the organisation's own data. On the evidence here, the cheaper tier is the better choice for this task.
