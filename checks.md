# The checks

Each prompt asks Claude to state how many records it read. Compare that number with your own count first, then do that prompt's check below before the answer goes to anyone.

| Prompt | What you check | Why |
|---|---|---|
| Pipeline review prep | The count of deals read matches your view, two or three what-changed cells match the deal's history, and the deals you know changed are on the list | A count can match while a close date is wrong |
| CRM cleanup | Every row in your first three batches. If none was wrong, five rows per batch after that, and every row again after any batch you reject | Approving a batch writes every row into your CRM |
| Forecast roll-up | The listed moves add up to the change in the commit total. If they don't, compare last week's roll-up with this week's export by record ID to find the missing or wrong deal | Your head of sales takes that number into the forecast call |
| Handoff | Each promise on the second list, opened at its source; then the account executive adds anything missing | Opening each item doesn't show that Claude found every promise |

We haven't tested the batch rule yet, so treat it as a starting point. If even one proposed value is wrong, reject the whole batch and tell Claude why, because the same mistake can sit in rows you didn't open. If that's too many rows to open, lower the [25] in the prompt.
