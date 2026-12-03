# A/B Test Conversion Analysis (BigQuery SQL & Python)

**Stack:** Google BigQuery SQL · Python (pandas, NumPy) · statsmodels · two-proportion z-test · Tableau

## 1. Business Problem & Objective
Did the tested change to the purchase funnel improve conversion enough to justify a full rollout?

The project compares control (`test_group = 1`) and treatment (`test_group = 2`) groups across four key conversion metrics in four separate experiments (`Test 1`–`Test 4`), measuring relative uplift and testing statistical significance with a two-proportion z-test ($\alpha = 0.05$).

**Business questions:**
- Did the test group convert significantly better than the control group?
- Which funnel steps changed the most?
- Are the differences statistically significant or likely random?
- Should the business implement the change?

## 2. Dataset & Scope
- **Source:** BigQuery training dataset `data-analytics-mate.DA` (`ab_test`, `session`, `session_params`, `order`, `event_params`, `account_session`).
- **Prepared input:** `data/prepared_data.csv` — session-level data with `ga_session_id`, `test` (`1`–`4`), `test_group` (`1` = control, `2` = test), and conversion flags.
- **Output:** `data/ab_testing_results_corrected.csv` — conversion rates, relative change (`%`), z-statistics, p-values, and significance flags across all 16 test–metric pairs.
- **Grain:** `1` row = `1` session (`ga_session_id`).
- **Sample size:** **542,136** sessions across 4 experiments:
  - **Test 1:** 90,555 sessions (`45,362` control / `45,193` test)
  - **Test 2:** 100,881 sessions (`50,637` control / `50,244` test)
  - **Test 3:** 140,486 sessions (`70,047` control / `70,439` test)
  - **Test 4:** 210,220 sessions (`105,079` control / `105,141` test)

> Note: Raw and prepared CSV files are excluded from version control; the full SQL extraction query is documented in `sql_ab_testing_tool.md`, and the interactive visualization is published on [Tableau Public](https://public.tableau.com/app/profile/andrii.chaplynskyi/viz/ABTESTHW/ABtest?publish=yes).

## 3. Methodology
1. **SQL extraction (`sql_ab_testing_tool.md`):** joins test assignment with session parameters (`country`, `device`, `continent`, `channel`) and aggregates sessions, orders, funnel events, and new accounts via `UNION ALL`.
2. **Metrics** (each divided by sessions):
   - `add_payment_info / session`
   - `add_shipping_info / session`
   - `begin_checkout / session`
   - `new_accounts / session`
3. **Comparison:** relative uplift of test vs. control (`((CR_test - CR_control) / CR_control) * 100`) for every test and metric.
4. **Significance:** `statsmodels.stats.proportion.proportions_ztest`, $\alpha = 0.05$.
5. **Decision:** rollout recommendation based on statistically significant results.

## 4. Key Findings

| Test | Metric | Control | Test | Uplift | p-value | Significant? |
| :--- | :--- | ---: | ---: | ---: | ---: | :---: |
| Test 1 | `add_payment_info / session` | 2.13% | 2.18% | +2.35% | 0.6041 | No |
| Test 1 | `add_shipping_info / session` | 4.10% | 4.41% | **+7.50%** | **0.0219** | **Yes** |
| Test 1 | `begin_checkout / session` | 4.10% | 4.41% | **+7.38%** | **0.0239** | **Yes** |
| Test 1 | `new_accounts / session` | 8.43% | 8.15% | -3.35% | 0.1229 | No |
| Test 2 | `add_payment_info / session` | 2.16% | 2.24% | +3.45% | 0.4192 | No |
| Test 2 | `add_shipping_info / session` | 4.33% | 4.25% | -1.88% | 0.5229 | No |
| Test 2 | `begin_checkout / session` | 4.33% | 4.25% | -1.88% | 0.5230 | No |
| Test 2 | `new_accounts / session` | 8.23% | 8.33% | +1.24% | 0.5560 | No |
| Test 3 | `add_payment_info / session` | 2.53% | 2.54% | +0.40% | 0.9045 | No |
| Test 3 | `add_shipping_info / session` | 4.16% | 4.10% | -1.44% | 0.5716 | No |
| Test 3 | `begin_checkout / session` | 4.16% | 4.10% | -1.44% | 0.5716 | No |
| Test 3 | `new_accounts / session` | 8.36% | 8.27% | -1.13% | 0.5199 | No |
| Test 4 | `add_payment_info / session` | 1.76% | 1.75% | -0.55% | 0.8669 | No |
| Test 4 | `add_shipping_info / session` | 2.53% | 2.54% | +0.17% | 0.9510 | No |
| Test 4 | `begin_checkout / session` | 2.53% | 2.54% | +0.20% | 0.9399 | No |
| Test 4 | `new_accounts / session` | 8.55% | 8.26% | **-3.36%** | **0.0175** | **Yes** |

- **Test 1:** statistically significant uplift in `add_shipping_info / session` (**+7.50%**, $p = 0.0219$) and `begin_checkout / session` (**+7.38%**, $p = 0.0239$), while `add_payment_info / session` (+2.35%, $p = 0.6041$) and `new_accounts / session` (-3.35%, $p = 0.1229$) did not show statistically significant changes.
- **Test 4:** statistically significant **-3.36%** drop in `new_accounts / session` ($p = 0.0175$), with no statistically significant effects on checkout or payment metrics; **Tests 2 and 3** showed no statistically significant changes across any metric.

## 5. Recommendations & Business Impact
- **Test 1:** Do not roll out blindly—check why the uplift at checkout and shipping entry did not translate into a significant increase in `add_payment_info / session`, and test improvements to the payment step.
- **Tests 2, 3, and 4:** Do not roll out; Test 4 even shows a statistically significant decline in new account creation (`-3.36%`, $p = 0.0175$).

## 6. Caveats & Limitations
- **Training dataset:** results demonstrate the method, not a real business decision.
- **Multiple comparisons:** several tests and metrics are compared at $\alpha = 0.05$ without correction, which raises the chance of false positives.
- **Session-level metrics:** one user can contribute several sessions.

## 7. Repository Structure
- `notebooks/ab_test_conversion_analysis.ipynb`: metric calculation and z-tests.
- `sql_ab_testing_tool.md`: BigQuery SQL used to extract and pre-aggregate the data.
- [Tableau Public Dashboard](https://public.tableau.com/app/profile/andrii.chaplynskyi/viz/ABTESTHW/ABtest?publish=yes): visual summary of the A/B test results.

## 8. How to Run
1. Run the SQL in `sql_ab_testing_tool.md` in BigQuery and save the result as `data/prepared_data.csv`.
2. Install dependencies: `pip install pandas numpy statsmodels`.
3. Run the notebook top to bottom.

## Author
**Andrii Chaplynskyi**, Data Analyst · [GitHub](https://github.com/andrii-chaplynskyi) · [LinkedIn](https://www.linkedin.com/in/andrii-chaplynskyi)
