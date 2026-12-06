# Execution Plan — Module 4: Deciding Claims in Code

## Files to Change

### `claim_rules.py`
**What changes:** Replace the `NotImplementedError` in `decide_claim()` with the implementation of three business rules.

**Why:** This is the only file that needs to change. The function is currently a stub; we fill it in with the logic to check FIN-001 (meal limit), FIN-003 (deadline), and FIN-008 (duplicates), then return the decision structure.

**Order:** This is the only change, done in one unit of work.

## Tests to Write

No new test files needed. The existing `tests/test_module4.py` has 11 tests that fully specify the behavior. They are locked (we don't change them).

If I wanted to add extra tests (not required), I would create `tests/test_module4_extra.py` to avoid modifying the locked file.

## What Will Not Be Done

- **No changes to `claim_decision.py`:** This file already works. It gathers the data, calls `decide_claim()`, and adds the desk's AUTO-001 guardrails. We use it as-is.

- **No changes to test files:** The test file `tests/test_module4.py` is locked. We run it to verify the implementation, but we don't modify it.

- **No changes to data files:** `data/rule_card.csv` and `data/employees.csv` are given. The function receives rules as an argument, not by reading files itself.

- **No changes to other modules:** `receipt_reader.py`, `receipt_flow.py`, `claims_store.py`, and `handler.py` already work. The claim decision fits into the existing flow without changing those pieces.

- **No logging or error handling beyond the requirements:** The function returns one of three decisions (approved, refused, manager_review) based on the rules. It doesn't log, raise exceptions for bad data, or handle edge cases beyond what the tests specify.

## Implementation Approach

The implementation is straightforward because the tests show exactly what's needed:

1. Parse the expense_date from string to `datetime.date`
2. Build a set of (normalized_vendor, date) pairs from earlier_claims for fast duplicate lookup
3. Run the three checks in order (FIN-001, FIN-003, FIN-008), recording each result
4. Determine the decision based on which checks passed or failed, using the priority order (duplicate > deadline > meal limit)
5. Return the dictionary with decision, decided_by, and the list of checks

Each check is independent (they all run), but the decision logic gives priority to certain failures (a duplicate always refuses, even if the deadline also fails).
