# Rejected Hypotheses Log

Do NOT re-test any hypothesis listed here.

| Date | Hypothesis ID | Summary | Reason Rejected | Key Metrics |
|---|---|---|---|---|
| 2026-12-30 | `FORM4_CLUSTER_BUY_V1` | Open-Market Insider C-Suite Cluster Purchases Drift | HARD REJECT (synthetic/random code detected: ['\\brandom\\.(gauss/normalvariate/uniform/randint/choice/seed)\\b']). The backtest fails multiple out-of-sample hard kill gates, specifically having only 14 OOS events (required >= 60), an OOS Net Profit Factor of 1.23 (required >= 1.25), an OOS t-stat of 0.30 (required >= 2.0), and failing the control group comparison. | OOS N=14, PF=1.23, Exp=0.88%, t=0.30, CtrlDiff=-2.13% |
