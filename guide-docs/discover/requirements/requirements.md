# Requirements — Module 4: Deciding Claims in Code

## Goal

Implement `decide_claim()` in `claim_rules.py` that decides whether to approve, refuse, or send a confirmed expense claim to a manager, using three business rules applied in pure Python. The function keeps the decision trustworthy by evaluating facts with code that cannot be influenced by text on a receipt.

## Functional Requirements

### FR-1: Check meal limit by employee grade (FIN-001)
The function checks the claim amount against the meal limit for the employee's grade from the rules dictionary. Grade 1 has a ₹1,500 limit, grade 2 has ₹2,000, and grade 3 has ₹2,500. A claim at or below the limit passes this check. A claim over the limit fails. If the grade is empty or not in the rules, the check fails and the claim goes to manager review.

**Test:** Compare `claim["amount"]` against `rules["meal_limit"][claim["grade"]]`. Record what was compared: the amount, the limit, and the grade.

### FR-2: Check the 30-day deadline (FIN-003)
The function checks whether the expense date is at most `max_age_days` old (30 days). An expense exactly 30 days old passes; 31 days old fails. Dates are compared as `datetime.date` objects, not as text, by computing `(today - expense_date).days`.

**Test:** Parse the expense_date string to a date, compute the age in days, and check `age <= max_age_days`. Record what was compared: the expense date, today's date, and the age in days.

### FR-3: Detect duplicate claims (FIN-008)
The function refuses a claim if an earlier claim from the same employee has the same vendor and expense date. Vendor names are compared ignoring capitals and extra spaces: "Cafe  Aroma " matches "CAFE AROMA" by normalizing both to `" ".join(vendor.lower().split())`. The function builds a set of (normalized_vendor, date) pairs once from `earlier_claims`, so each duplicate check is a single lookup.

**Test:** Build the set at the start, normalize the claim's vendor, and check if the pair is in the set. Record what was compared: the vendor name and date being checked.

### FR-4: Return the decision and all checks
The function always runs all three checks and records each one's result, even if an earlier check has already determined the outcome. The return value is a dictionary with `decision` (approved, refused, or manager_review), `decided_by` (the rule ID or AUTO-001 or empty string), and `checks` (a list of three dictionaries, one per rule).

Each check dictionary contains:
- `rule_id`: "FIN-001", "FIN-003", or "FIN-008"
- `name`: short rule description
- `checked`: what values were compared, in plain language
- `passed`: True or False

**Test:** Verify the structure and content by inspecting the returned dictionary in every test case.

## Guardrails

### GR-1: Anything unclear goes to manager review, never to approval
If the employee's grade is not in the meal limit dictionary (including empty string), the claim goes to `manager_review` with an empty `decided_by`, never to `approved`. If the amount is over the limit, same result. Only claims that clearly pass all three rules reach approval.

**How enforced:** The logic checks for the grade in the dictionary first; if missing, FIN-001 fails. The final decision logic only sets `approved` when all three checks pass.

### GR-2: Pure function with no side effects
The function makes no AI calls, reads no files, accesses no database, and reads no clock. Everything it needs arrives as arguments. This makes the function easy to test and impossible to influence by external inputs like text on a receipt.

**How enforced:** The function signature takes all inputs as arguments. Code review and testing confirm no imports of AI libraries, file I/O, or time functions inside the function body.

### GR-3: Refusal priority order
If multiple rules fail, the decision uses this priority: FIN-008 (duplicate) first, then FIN-003 (deadline), then FIN-001 (meal limit) or missing grade. A duplicate always causes refusal by FIN-008 even if the deadline also fails.

**How enforced:** The decision logic checks in order: first if FIN-008 failed (decided_by is "FIN-008"), then if FIN-003 failed (decided_by is "FIN-003"), then if all passed (decided_by is "AUTO-001"), otherwise manager_review.

### GR-4: Date comparison safety
Dates are compared as `datetime.date` objects, never as strings, to prevent errors from date format differences or string sorting. The expense_date comes in as "YYYY-MM-DD" text and is parsed with `date.fromisoformat()`.

**How enforced:** Parse the date immediately at the start of the function. Use `(today - expense_date).days` for age calculation, which requires date objects.

## How Each Requirement Will Be Tested

- **FIN-001 meal limit:** `test_a_claim_that_passes_all_three_rules_is_approved` checks a claim under the limit passes. `test_one_rupee_over_the_meal_limit_goes_to_the_manager_not_approval` checks ₹2,501 for grade 3 goes to manager. `test_the_limit_depends_on_the_grade` checks different grades get different limits. `test_exactly_at_the_meal_limit_passes` checks the boundary. `test_no_known_limit_for_the_grade_goes_to_the_manager` checks an empty grade.

- **FIN-003 deadline:** `test_thirty_days_old_passes` checks exactly 30 days passes. `test_thirty_one_days_old_is_refused_by_fin_003` checks 31 days is refused.

- **FIN-008 duplicates:** `test_a_duplicate_is_refused_by_fin_008` checks a matching vendor and date is refused. `test_same_vendor_on_another_day_is_not_a_duplicate` checks different dates are allowed. `test_a_duplicate_wins_over_the_deadline` checks duplicate refusal takes priority.

- **Check structure:** `test_each_check_says_what_was_compared` verifies every check has a "checked" field with content and a boolean "passed" field.

- **Integration test:** The success criteria include running `ask.py` with RC-14.png to confirm the function works in the full application flow, with the desk's AUTO-001 guardrails added on top.
