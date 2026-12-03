# A/B Test Conversion Analysis (BigQuery SQL & Python)

**Stack:** Google BigQuery SQL · Python (pandas, NumPy) · statsmodels · two-proportion z-test

## 1. Business Problem & Objective
Did the tested change to the purchase funnel improve conversion enough to justify a full rollout?

The project compares control and test groups across key funnel steps, measures absolute and relative uplift, and checks statistical significance with a two-proportion z-test.

**Business questions:**
- Did the test group convert better than the control group?
- Which funnel steps changed the most?
- Are the differences statistically significant or likely random?
- Should the business implement the change?

## 2. Dataset & Scope
- **Source:** BigQuery training dataset `data-analytics-mate.DA` (tables: `ab_test`, `session`, `session_params`, `order`, plus event data).
- **Prepared input:** `data/prepared_data.csv`, session-level data with `test`, `test_group` (`1` = control, `2` = test) and conversion flags.
- **Output:** `data/ab_testing_results_corrected.csv`, metrics and significance per test and metric.
- **Grain:** `1` row = `1` session (`ga_session_id`).
- **Size / period:** `[insert number of sessions and date range]`

> Note: the `data/` folder is referenced in the notebook but is not committed to this repository. `[add data/ files or a download note]`

## 3. Methodology
1. **SQL extraction (`sql_ab_testing_tool.md`):** joins test assignment with session parameters (`country`, `device`, `continent`, `channel`) and aggregates sessions, orders, funnel events and new accounts by test group.
2. **Metrics** (each divided by sessions):
   - `add_payment_info / session`
   - `add_shipping_info / session`
   - `begin_checkout / session`
   - `new_accounts / session`
3. **Comparison:** absolute difference and relative uplift of test vs. control for every test and metric.
4. **Significance:** `statsmodels.stats.proportion.proportions_ztest`, α = `0.05`.
5. **Decision:** rollout recommendation based on significant results only.

## 4. Key Findings
| Test | Metric | Control | Test | Uplift | p-value | Significant? |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| `[insert]` | `[insert metric]` | `[insert]` | `[insert]` | `[insert]` | `[insert]` | `[yes/no]` |

- `[Finding 1: insert exact metric]`
- `[Finding 2: insert exact metric]`

## 5. Recommendations & Business Impact
- `[Roll out / do not roll out / extend the test]` based on the significant metrics above.
- `[Insert any follow-up test idea]`

## 6. Caveats & Limitations
- **Training dataset:** results demonstrate the method, not a real business decision.
- **Multiple comparisons:** several tests and metrics are compared at α = 0.05 without correction, which raises the chance of false positives.
- **Session-level metrics:** one user can contribute several sessions.

## 7. Repository Structure
- `notebooks/ab_test_conversion_analysis.ipynb`: metric calculation and z-tests.
- `sql_ab_testing_tool.md`: BigQuery SQL used to extract and pre-aggregate the data.

## 8. How to Run
1. Run the SQL in `sql_ab_testing_tool.md` in BigQuery and save the result as `data/prepared_data.csv`.
2. Install dependencies: `pip install pandas numpy statsmodels`.
3. Run the notebook top to bottom.

## Author
**Andrii Chaplynskyi**, Data Analyst · [GitHub](https://github.com/andrii-chaplynskyi) · [LinkedIn](https://www.linkedin.com/in/andrii-chaplynskyi)
