# Requirements - Module 5: Signed approval links and "first click wins"

## Goal

The manager decides claims that Module 4 marked for review, by opening an Approve or a Reject link and pressing Confirm. Two properties are enforced in code: a link can't be forged or altered, and only the first decision counts. This module fills in the four functions in `links.py`: `sign()`, `make_token()`, `check_token()` and `record_decision()`.

## Functional requirements

### R1: The signature
`sign(payload, key)` returns the HMAC-SHA256 of the payload (UTF-8) with the key, as 64 lower-case hexadecimal characters, using Python's `hmac` and `hashlib` modules.
**Test:** `tests/test_module5.py::test_the_signature_is_hmac_sha256_in_hex` checks a known signature value, that different payloads and different keys give different signatures, and that only hex characters appear.

### R2: The token
`make_token(claim_id, decision, expires_at, key)` returns `claim_id.decision.expires_at.signature`, where the signature is `sign()` of the first three parts joined by dots.
**Test:** `test_a_good_link_works` checks the form (three dots, correct prefix) and that a good token checks out as "ok".

### R3: Nothing forged or altered passes
`check_token(token, key, now)` returns `("ok", claim_id, decision)`, `("expired", claim_id, decision)`, or `("invalid", "", "")`. A token is invalid when any part has the wrong form (claim ID `EXP-\d+`, decision approve or reject, expiry digits, signature 64 hex characters), when the signature doesn't match, or when it was signed with another key. Signatures are compared with `hmac.compare_digest`, never `==`, so timing doesn't reveal how many characters of a forged signature were right. A token is expired when `now >= expires_at`.
**Tests:** `test_a_changed_letter_is_refused`, `test_a_link_signed_with_another_key_is_refused`, `test_a_badly_formed_token_is_refused`, `test_an_expired_link_is_refused`.

### R4: First click wins
`record_decision(conn, claim_id, new_status)` runs one guarded UPDATE: set `status = new_status` and `decided_by = 'manager'` WHERE `claim_id` matches AND `status = 'manager_review'`. It returns True if the row count is 1 (this click was first) and False if 0 (someone already decided; nothing changes). It never reads the status first, and it never commits: `approvals.py` owns the transaction.
**Tests:** `test_the_first_click_records_the_decision`, `test_a_second_click_changes_nothing`, `test_a_claim_that_is_not_waiting_is_never_changed`.

## Guardrails (what must never happen)

1. **A forged or altered link must never act.** Enforced by HMAC-SHA256 over the exact first three parts with a key that never leaves `approvals.py`; any single-character change breaks the signature, and the comparison is constant-time.
2. **A second decision must never change a claim.** Enforced by the guarded UPDATE: the WHERE clause includes `status = 'manager_review'`, so once the status changes, the UPDATE matches zero rows.
3. **The key must never be printed, logged or committed.** `links.py` receives the key as a parameter and never stores it; `data/approval.key` is in `.gitignore`.
4. **`record_decision()` must never commit.** The function only executes the UPDATE; the caller decides commit or rollback.

## How each requirement will be tested

- R1-R4: `uv run pytest tests/test_module5.py` (locked tests, run directly against the functions).
- Whole system: `uv run pytest` for every earlier module's tests, `uv run approvals.py list` for a waiting claim with both links, `uv run approvals.py decide "<approve link>"` twice (first "Decision recorded: approved", then "Decision already recorded"), and `uv run check.py`.
