# NII UX Insight Tools

> Internal tooling for APEX UX analysis — keep this repository **private**.

Self-contained, browser-based tools for analysing the UX of the APEX **NII unified journey**. Each is a single HTML file that runs entirely in the browser — **no server, no data upload**.

## Tools

| File | What it does |
|---|---|
| `NII_Journey_Insight_Analyzer.html` | Per-step behaviour data + overall UX metrics → combined user insights (pain points, opportunities, strengths), mapped to the **CASTLE** framework. |
| `体验数据一键分析.html` | Paste any flow's per-step data → funnel + pain / highlight / opportunity report. |
| `UX指标评估工具.html` | Enter summary UX metrics → benchmark scorecard (Task Success, SUS, NPS, CSAT…), with built-in SUS & NPS calculators. |

## Usage

1. Double-click any file to open it in a browser (Chrome, Edge, Safari).
2. Click **Load sample** to see it work, then replace with your own numbers.
3. **Print / Save PDF** to share the result.

## Privacy

All computation runs **locally in the browser**. No data is sent to any server — safe for internal/sensitive numbers.

## Reference

Metrics and benchmarks are based on UX Pilot's *UX Metrics* article (HEART / GSM / CASTLE frameworks). CASTLE is Nielsen Norman Group's framework for enterprise / mandatory-use software; for APEX, prioritise **Task Efficiency** and **Errors**.
