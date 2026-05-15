"Hey everyone, thanks for joining. I'll keep this quick — about five minutes — to walk you through our iCEDQ Private Market Day-over-Day Changes rule

"So first, the problem."

"We hold Private Market positions in CDST IBOR Holdings, sourced from WSO. Now, what happens sometimes is backdated transactions come in and cause big unexpected swings in position values. If we don't catch those early, they flow into downstream reports, create confusion, and people start asking questions we don't have answers to yet."

"So we built this rule to catch that automatically — any position where Market Value, Current Face, or Commitment jumps by more than 20 million dollars in a single day gets flagged immediately."
so We built logic to compare today's position snapshot against yesterday's. We do this using Snowflake Time Travel, which lets us query the data as it existed exactly 24 hours ago. 
----------------------------------------------------------------------------------------------------------
to walk you through our iCEDQ Private Market Day-over-Day Changes rule and show you a real example of it in action."

"So first, the problem."

"We hold Private Market positions in CDST IBOR Holdings, sourced from WSO. Sometimes backdated transactions come in and cause big unexpected swings in position values. If we don't catch those early, they flow into downstream reports, create confusion, and people start asking questions we don't have answers to. So we built this rule to catch that automatically — any position where Market Value, Current Face, or Commitment jumps by more than 20 million dollars in a single day gets flagged."

"Let me show you exactly what that looks like with a real example."

"On June 22nd, 2025, our rule flagged CUSIP 00036YAD5 in portfolio 00100SL under the Syndicated Loans mandate in GCM."

"Here's what happened. The Market Value went from about 4.6 million yesterday to 50 million today — that's a jump of 45.3 million dollars. That's way over our 20 million threshold. So Market Value — FAIL."

"Current Face — same story. It went from about 4.65 million to 50 million — again a 45.3 million dollar swing. Current Face — FAIL."

"Now Commitment — that stayed flat at 4.65 million both days. Zero change. Commitment — PASS."

"So the overall result? FAIL. Two out of three measures breached the threshold."

"Now here's where the traceability kicks in. The rule traced this back to the source file — LoanPositionSummary with Portfolio ID, dated June 23rd, 2025. And the backdated file flag is zero — meaning this was not a backdated transaction file. It was a regular daily file. So this tells the analyst — hey, this isn't a backdated correction, this is a genuine large movement in the current day's file, and it needs investigation."

"Without this rule, that 45 million dollar swing would have silently flowed into downstream dashboards. With this rule, the team got an email alert the same morning, and they could investigate before anyone downstream even noticed.


-----------------------------------------------------------------------------------------------------------------------------------
No separate history table needed. We use a full outer join, so even brand new positions or positions that disappeared entirely get caught."

 we check if the absolute change in any of the three measures exceeds 20 million. Each measure gets its own pass-fail status, so you immediately know which one triggered the alert."

 The rule looks at WSO staging data and checks whether the change came from a backdated transaction file. These files have a specific naming pattern with T-minus-N in the filename, so we can identify them programmatically."

we apply exclusions and exceptions are filtered out, and we only evaluate positions that actually exist in WSO."

"The exception report gives you everything in one row — the CUSIP, portfolio, business date, mandate, IBU, yesterday's values, today's values, the difference, the WSO source file name, whether it was a backdated file, and the overall pass-fail. An analyst picks it up and has everything they need .


"It's fully automated. ActiveBatch triggers it daily as part of our regression pack. When exceptions are found, emails go out automatically to Tech Support and the Private Credit team. No one has to remember to run it — it just works."