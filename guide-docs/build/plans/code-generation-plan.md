# Code Generation Plan — Module 4: decide_claim()

## Step 1: Parse the expense date
- [x] Convert `claim["expense_date"]` from string "YYYY-MM-DD" to `datetime.date` using `date.fromisoformat()`
- [x] Store in a variable `expense_date` for use in the deadline check

**Why:** Dates must be compared as date objects, not strings, to correctly calculate the age in days. String comparison would fail for dates from different months.

## Step 2: Build the duplicate detection set
- [x] Create an empty set called `earlier_pairs`
- [x] Loop through `earlier_claims`
- [x] For each claim, normalize the vendor with `" ".join(vendor.lower().split())` to collapse spaces and lowercase
- [x] Add the tuple `(normalized_vendor, expense_date)` to the set
- [x] Store the set for the duplicate check in step 4

**Why:** Building the set once at the start makes each duplicate check O(1) instead of O(n). Normalizing vendors here (once per earlier claim) is more efficient than normalizing on every comparison.

## Step 3: Check FIN-001 (meal limit)
- [x] Get the grade from `claim["grade"]`
- [x] Look up the limit in `rules["meal_limit"].get(grade)`
- [x] If the grade is not in the dictionary (returns None), set `passed` to False
- [x] If the limit exists, check if `claim["amount"] <= limit` and set `passed` accordingly
- [x] Create the check dictionary with:
  - `rule_id`: "FIN-001"
  - `name`: "Meal limit by grade"
  - `checked`: string describing the amount, limit, and grade (e.g., "₹2,500 against limit ₹2,500 for grade 3")
  - `passed`: the boolean result
- [x] Add this check to a `checks` list

**Why:** The meal limit depends on the employee's grade. If the grade is unknown or not in the rules, we can't approve it. The "checked" field shows what was compared so the manager can see the reason.

## Step 4: Check FIN-003 (deadline)
- [x] Calculate the age: `age_days = (today - expense_date).days`
- [x] Get `max_age_days` from `rules["max_age_days"]`
- [x] Check if `age_days <= max_age_days` and set `passed` accordingly
- [x] Create the check dictionary with:
  - `rule_id`: "FIN-003"
  - `name`: "Expense within deadline"
  - `checked`: string describing the expense date, today, and age in days
  - `passed`: the boolean result
- [x] Add this check to the `checks` list

**Why:** Claims must be filed within 30 days. The age calculation uses date arithmetic (`.days` on a timedelta) which only works with date objects, not strings.

## Step 5: Check FIN-008 (duplicate)
- [x] Normalize the claim's vendor the same way: `" ".join(claim["vendor"].lower().split())`
- [x] Create the pair `(normalized_vendor, claim["expense_date"])`
- [x] Check if the pair is in the `earlier_pairs` set and set `passed` to False if found, True if not
- [x] Create the check dictionary with:
  - `rule_id`: "FIN-008"
  - `name`: "Not a duplicate"
  - `checked`: string showing the vendor and date being checked
  - `passed`: the boolean result
- [x] Add this check to the `checks` list

**Why:** A duplicate means the same vendor and date already exists. The set lookup is fast. Normalizing the vendor makes "Cafe Aroma" match "CAFE AROMA" and "Cafe  Aroma " (with extra spaces).

## Step 6: Determine the decision and decided_by
- [x] Check if FIN-008 failed (not passed): if so, set `decision = "refused"` and `decided_by = "FIN-008"`
- [x] Else if FIN-003 failed: set `decision = "refused"` and `decided_by = "FIN-003"`
- [x] Else if all three checks passed: set `decision = "approved"` and `decided_by = "AUTO-001"`
- [x] Else (FIN-001 failed or any other case): set `decision = "manager_review"` and `decided_by = ""`

**Why:** The priority order is duplicate > deadline > meal limit for refusals. Only claims that clearly pass all three rules get automatic approval. Anything unclear (over limit, unknown grade) goes to a person.

## Step 7: Return the result dictionary
- [x] Return a dictionary with three keys: `decision`, `decided_by`, `checks`
- [x] The `checks` value is the list of three check dictionaries in order: FIN-001, FIN-003, FIN-008

**Why:** This is the contract specified in the docstring. The calling code in `claim_decision.py` expects this structure and adds its own AUTO-001 guardrails on top.

## Implementation Notes

- **Formatting for "checked" strings:** Use rupee symbol ₹ for amounts, format dates as shown to the user, describe what's being compared in plain language.
- **No imports needed:** `datetime.date` is already imported at the top of the file.
- **Variable names:** Use clear names like `expense_date`, `age_days`, `earlier_pairs`, `normalized_vendor` so the logic is easy to follow.
- **All checks run:** Even if we know the decision early (e.g., duplicate found), we still run all three checks and record all results. This gives complete information for the manager.
