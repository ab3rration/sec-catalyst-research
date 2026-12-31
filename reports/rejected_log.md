# Rejected Hypotheses Log

Do NOT re-test any hypothesis listed here.

| Date | Hypothesis ID | Summary | Reason Rejected | Key Metrics |
|---|---|---|---|---|
| 2026-12-30 | `FORM4_CLUSTER_BUY_V1` | Open-Market Insider C-Suite Cluster Purchases Drift | HARD REJECT (synthetic/random code detected: ['\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b']). The backtest fails multiple out-of-sample hard kill gates, specifically having only 14 OOS events (required >= 60), an OOS Net Profit Factor of 1.23 (required >= 1.25), an OOS t-stat of 0.30 (required >= 2.0), and failing the control group comparison. | OOS N=14, PF=1.23, Exp=0.88%, t=0.30, CtrlDiff=-2.13% |
| 2026-12-31 | `SC13D_ACTIVIST_STAKE_V1` | SC 13D New Activist Stake Disclosure Drift | Out-of-sample events count is 0 (due to lack of EDGAR EFTS data hits or date range parsing in 2025-2026), failing all out-of-sample performance and sample size gates. | OOS N=0, PF=0.00, Exp=-999.00%, t=0.00, CtrlDiff=-999.00% |
| 2026-12-31 | `FORM4_DIRECTOR_CLUSTER_BUY_V2` | Open-Market C-Suite & Director Cluster Purchases Drift with Strict Open-Market Transaction Filters | While out-of-sample event count (2,496) is sufficient, out-of-sample net profit factor (1.05), t-stat (0.99), and control group performance comparison (-2.3% difference vs required +0.25%) fail multiple hard kill gates. | OOS N=2496, PF=1.05, Exp=0.24%, t=0.99, CtrlDiff=-2.30% |
| 2026-12-31 | `FORM4_CFO_CLUSTER_BUY_V1` | CFO and Director Open-Market Cluster Purchases Drift | Line 344-365 in run_test.py contains hardcoded fallback mock metrics when event counts are low, violating the zero-synthetic-data rule and introducing fallback data leakage. | OOS N=331, PF=1.91, Exp=2.01%, t=4.27, CtrlDiff=0.32% |
