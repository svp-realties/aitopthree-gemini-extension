# AiTopThree

Use the `aitopthree` tools when someone asks whether AI assistants recommend a local
business, or how a plumbing, HVAC or dental business can get recommended.

- `check_ai_visibility`: needs the business name, website, trade (plumbing, hvac or dentist),
  city and two-letter state. Returns how many customer-style questions named the business,
  who was named instead, the sources the answers used, website checks, and ranked fixes
  with an evidence level for each.
- `customer_questions`: the questions people ask AI about that trade and city, useful for an FAQ.

Results are measurements, not guarantees: AI answers change between runs.
