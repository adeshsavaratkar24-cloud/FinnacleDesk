# Requirements Verification Questions — Module 4

## Question 1: Duplicate check timing
When FIN-008 finds a duplicate, should the other two rules (FIN-001 meal limit and FIN-003 deadline) still be checked and recorded in the checks list, or should the function stop immediately once a duplicate is found?

**Options:**
- A. Check all three rules and record all results, even though duplicate causes immediate refusal
- B. Stop checking once duplicate is found and return only FIN-008 in checks
- C. Check FIN-003 (deadline) but not FIN-001 (meal limit) when duplicate found
- D. Other (please describe)

**Recommended:** A — The test `test_a_duplicate_wins_over_the_deadline` shows that duplicates take priority for the decision, but recording all checks helps the manager see the full picture.

[Answer]: A

---

## Question 2: Vendor normalization details
For comparing vendor names (ignoring capitals and extra spaces), which approach should be used?

**Options:**
- A. Convert to lowercase and collapse multiple spaces to one: `" ".join(vendor.lower().split())`
- B. Remove all spaces entirely and lowercase: `vendor.lower().replace(" ", "")`
- C. Strip leading/trailing spaces only and lowercase: `vendor.strip().lower()`
- D. Other (please describe)

**Recommended:** A — This matches "Cafe  Aroma " with "CAFE AROMA" by collapsing internal spaces too, which handles OCR errors better.

[Answer]:A

---

## Question 3: Date comparison for FIN-003
The rule says "at most max_age_days old" (30 days passes, 31 fails). If today is 2026-12-09 and max_age_days is 30:
- An expense dated 2026-11-09 is exactly 30 days old — should it pass?
- An expense dated 2026-11-08 is 31 days old — should it fail?

**Options:**
- A. Yes to both (30 passes, 31 fails) using: `(today - expense_date).days <= max_age_days`
- B. Use a strict less-than: `(today - expense_date).days < max_age_days` (so 30 fails)
- C. Include both endpoints differently
- D. Other (please describe)

**Recommended:** A — The test `test_thirty_days_old_passes` and `test_thirty_one_days_old_is_refused_by_fin_003` confirm this.

[Answer]:A

---

## Question 4: Empty or missing grade
If `claim["grade"]` is an empty string `""` or not in the meal_limit dictionary, what should the check record for "checked"?

**Options:**
- A. Record the grade value (even if empty) and show it has no known limit: `"grade 'X' against limits {grade: limit}"`
- B. Record a specific message: `"no limit found for grade 'X'"`
- C. Record just the grade: `"grade: X"`
- D. Other (please describe)

**Recommended:** A — This shows what was compared (the grade) and what it was compared against (the available limits).

[Answer]:A

---

## Assumptions

1. **Rule order matters for refusal priority:** If multiple rules fail, FIN-008 (duplicate) takes precedence over FIN-003 (deadline), which takes precedence over FIN-001 (meal limit). Tests confirm this.

2. **Date strings arrive in ISO format:** The `expense_date` in claim and earlier_claims comes as "YYYY-MM-DD" text that needs converting to `datetime.date` for comparison.

3. **Amount is already a number:** The `claim["amount"]` is a float or int, not a string needing conversion.

4. **All three checks are always recorded:** Even when a claim is refused early, all three checks appear in the result's checks list with their pass/fail status. This gives complete context.

5. **Vendor in earlier_claims uses the same field name:** Each item in `earlier_claims` has `vendor` and `expense_date` keys, matching the structure shown in the test file.

6. **"checked" field content:** Each check's "checked" field should describe what values were compared in plain language, like "₹2,501 against limit ₹2,500 for grade 3" for FIN-001.

Please confirm these assumptions are correct, or let me know what needs adjustment.
