Slide 1 — Title & Introduction
This opening slide introduces the Production ICEDQ Failure Monitoring & Resolution Framework, presented by the LMI Data Ninjas / Data Engineering Team. It sets the stage by defining the context (ensuring data integrity across financial staging pipelines), the scope (DealCloud, WSO Security Master, Aladdin Holdings, and CDST private credit reconciliations), and the key outcome: a standardized triage lifecycle with clear ownership between Technical Rules (TR) and Business Rules (BR), supported by a daily Jira operational cadence.

Slide 2 — Objectives & Strategic Value
This slide explains why a standardized ICEDQ triage framework is needed. It highlights four strategic benefits: eliminating silent failures by ensuring 100% of production warnings are tracked to closure; creating a clear ownership split between Data Engineering (TR) and Product Owners/Data Stewards (BR); reducing Mean Time to Resolution (MTTR) through systematic backtracing in Snowflake; and enabling cross-functional transparency via daily structured updates shared across engineering, support, and business teams.

Slide 3 — 5-Stage Operational Lifecycle
This slide presents the end-to-end triage workflow as a five-stage lifecycle. It begins with Alert Detection, moves into Debugging & Backtracing, reaches a Decision Gate where failures are classified as either TR or BR, then branches into two action paths — engineering resolution for TR issues or vendor/PO escalation for BR issues — and closes with a Daily Jira Cadence to track status until the next run is confirmed green.

Slide 4 — Stage 1: Alert Detection & Notification Channels
This slide details how production alerts are captured through three channels: Outlook email rules (which automatically route ICEDQ alerts from the production sender into a dedicated folder), a Microsoft Teams real-time channel ("iCEDQ Failures"), and the ICEDQ Portal's morning execution reports. Alerts fire automatically at approximately 8:30 AM post-batch, and the on-call engineer is expected to review all three channels before the 9:30 AM standup.

Slide 5 — Stage 2: Root-Cause Investigation (Debugging & Backtracing)
This slide explains the three-layer backtracing methodology used to investigate failures. First, the engineer pulls the failure extract from the ICEDQ Portal to identify specific keys (Asset IDs, CUSIPs, Loan IDs). Second, Snowflake staging is queried to check for audit vs. business date discrepancies, duplicate batch ingestion (BATCH_COUNT > 1 flags a Technical Rule), schema drift, or unexpected NULLs. Third, AI-assisted diagnostic analysis is used to detect recurring patterns across multiple tables.

Slide 6 — Action Path: Technical Rule (TR) Resolution
When a failure is classified as a Technical Rule (caused by a pipeline, orchestration, DDL, or staging script defect), this four-step engineering workflow applies. The Data Engineer creates a Jira subtask under the ICEDQ Support parent ticket, reproduces the failure in staging, implements the fix (such as deduplication filters or orchestration adjustments), and deploys through CI/CD before the next batch run. The subtask is only closed after the next morning's ICEDQ portal confirms a green execution.

Slide 7 — Action Path: Business Rule (BR) Escalation
When a failure is classified as a Business Rule (caused by upstream data quality or vendor feed issues), a four-step escalation process is followed. The engineer isolates the exact offending records, notifies the Product Owner and Data Stewards with a clear impact statement (source system, missing fields, date range), the PO coordinates with the upstream vendor for source data remediation, and if the failure is a known or expected edge case, it is documented as "Deprioritized / Known Issue" to prevent repeated future investigation.

Slide 8 — Stage 5: Daily Jira Cadence & Standard Table Format
This slide defines the standardized 4-column reporting format used for all daily Jira and Teams updates. Every failing rule is logged as one row in a table containing: Workflow Name, Rule Name, Status, and Owner/Action. Three example rows illustrate the format — a BR upstream feed issue, a TR duplicate batch pipeline defect, and a known/deprioritized exception. This table is posted daily on the Jira Support ticket and cross-posted to the Teams channel until the run is verified green.

Slide 9 — Communication & Meeting Cadence
This slide maps out the daily operational rhythm. At 8:30 AM, the on-call engineer checks alerts and runs Snowflake backtracing queries. At 9:30 AM, findings are posted to Teams and the Jira ticket, with Product Owners tagged for BRs and subtasks assigned for TRs. At 4:30 PM, the Jira comment is updated with PR links and PO feedback. The following morning at 8:30 AM, the next batch run is verified, and subtasks are closed only upon confirmed green status. This loop repeats every business day.

Slide 10 — Best Practices & Summary
The closing content slide distills four key takeaways: (1) Zero unacknowledged failures — every warning is logged and triaged daily; (2) strict TR vs. BR separation with clear ownership paths; (3) always use the standardized 4-column Markdown table for all communications; and (4) a task is only closed after the subsequent production batch confirms zero warnings.

Slide 11 — Appendix & Useful Links
The final slide serves as a reference appendix, listing the key tools and resources used in the framework: the ICEDQ Production Portal (for execution reports and failure extracts), the Snowflake Staging Catalog, the Jira ICEDQ Support Board (parent ticket and TR subtasks), and the Teams "iCEDQ Failures" channel. It closes with a thank-you from the Data Engineering / LMI Data Ninjas team and opens the floor for questions.