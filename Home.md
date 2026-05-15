"Hey everyone, thanks for joining. I'll keep this quick — about five minutes — to walk you through our iCEDQ Private Market Day-over-Day Changes rule

"So first, the problem."

"We hold Private Market positions in CDST IBOR Holdings, sourced from WSO. Now, what happens sometimes is backdated transactions come in and cause big unexpected swings in position values. If we don't catch those early, they flow into downstream reports, create confusion, and people start asking questions we don't have answers to yet."

"So we built this rule to catch that automatically — any position where Market Value, Current Face, or Commitment jumps by more than 20 million dollars in a single day gets flagged immediately."
so We built logic to compare today's position snapshot against yesterday's. We do this using Snowflake Time Travel, which lets us query the data as it existed exactly 24 hours ago. No separate history table needed. We use a full outer join, so even brand new positions or positions that disappeared entirely get caught."

 we check if the absolute change in any of the three measures exceeds 20 million. Each measure gets its own pass-fail status, so you immediately know which one triggered the alert."

 The rule looks at WSO staging data and checks whether the change came from a backdated transaction file. These files have a specific naming pattern with T-minus-N in the filename, so we can identify them programmatically."

we apply exclusions and exceptions are filtered out, and we only evaluate positions that actually exist in WSO."

"The exception report gives you everything in one row — the CUSIP, portfolio, business date, mandate, IBU, yesterday's values, today's values, the difference, the WSO source file name, whether it was a backdated file, and the overall pass-fail. An analyst picks it up and has everything they need .


"It's fully automated. ActiveBatch triggers it daily as part of our regression pack. When exceptions are found, emails go out automatically to Tech Support and the Private Credit team. No one has to remember to run it — it just works."