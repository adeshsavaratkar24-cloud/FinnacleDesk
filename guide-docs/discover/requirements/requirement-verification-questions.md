# Requirement Verification Questions - Module 5

## Question 1: Token expiry check behavior
When checking if a link has expired, should a token with `expires_at` exactly equal to `now` be treated as expired or still valid?

**Options:**
A. Expired (now >= expires_at) ✓ **Recommended** - safer default; at the exact second it becomes unusable
B. Still valid (now > expires_at) - gives one extra second of leeway
C. Other (please describe)

**Why A:** The test shows `check_token(make_token("EXP-0035", "reject", NOW, KEY), KEY, NOW)[0] == "expired"`, meaning equality counts as expired.

**[Answer]:**A

---

## Question 2: Invalid token parts - claim ID pattern
The docstring says claim IDs "look like EXP-0035". Should `check_token()` validate the claim ID format strictly (EXP- followed by digits), or accept any claim ID string as long as the token structure is correct?

**Options:**
A. Validate strictly: reject tokens where claim_id doesn't match `EXP-\d+` ✓ **Recommended** - the tests show this pattern
B. Accept any non-empty string as a claim_id - more flexible
C. Other (please describe)

**Why A:** The test shows the pattern explicitly, and `approvals.py` uses `TOKEN_PATTERN = re.compile(r"(EXP-\d+)\.(approve|reject)\.(\d{1,12})\.([0-9a-f]{64})")`.

**[Answer]:**A

---

## Question 3: Empty or malformed tokens
If `check_token()` receives an empty string or a token with the wrong number of dots, what should it return?

**Options:**
A. ("invalid", "", "") ✓ **Recommended** - consistent with the test for badly formed tokens
B. Raise an exception - fail fast
C. Other (please describe)

**Why A:** The test `test_a_badly_formed_token_is_refused` expects `("invalid", "", "")` for all malformed inputs.

**[Answer]:**A

---

## Question 4: Race condition protection method
The "first click wins" requirement says to use one guarded UPDATE. Should we also add a unique constraint or index to help the database enforce this?

**Options:**
A. No, just use the WHERE clause with status = 'manager_review' ✓ **Recommended** - the existing schema is given
B. Add a unique constraint on (claim_id, status) - extra safety
C. Other (please describe)

**Why A:** We're told not to change the schema, and `approvals.py` already manages the approval_requests table. The UPDATE's WHERE clause is sufficient.

**[Answer]:**A

---

## Question 5: Signature encoding
The signature must be "64 lower-case hexadecimal characters". Should we enforce lowercase in `sign()`, or is it guaranteed by the hex encoding?

**Options:**
A. Use `.hexdigest()` which returns lowercase by default ✓ **Recommended** - standard library behavior
B. Explicitly call `.lower()` after hex encoding - defensive
C. Other (please describe)

**Why A:** Python's `hexdigest()` already returns lowercase, and the test validates this. No need for extra calls.

**[Answer]:**A

---

## Question 6: Transaction isolation in record_decision
The rule says `record_decision()` doesn't commit because `approvals.py` manages the transaction. Should our function do anything special to ensure isolation, or just execute the UPDATE?

**Options:**
A. Just execute the UPDATE and return the result ✓ **Recommended** - caller owns transaction control
B. Use SAVEPOINT for extra safety within the transaction
C. Other (please describe)

**Why A:** The docstring explicitly says "Don't commit: approvals.py runs this inside its own transaction." The caller (`approvals.py`) already uses `BEGIN IMMEDIATE` and handles commit/rollback.

**[Answer]:**A

---

## Assumptions

1. **HMAC key format**: The secret key is 32 bytes, as shown in the test (`KEY = b"k" * 32`) and in `approvals.py` (`secrets.token_bytes(32)`).

2. **Token structure**: The token format is exactly `claim_id.decision.expiry.signature` with three dots, no spaces, as defined in the docstrings and tests.

3. **Decision values**: Only "approve" and "reject" are valid decisions, as shown in `approvals.py`'s `DECISIONS = {"approve": "approved", "reject": "rejected"}`.

4. **Database schema**: The claims table has columns `claim_id`, `status`, and `decided_by`, and the status value for a waiting claim is exactly `'manager_review'`.

5. **Expiry timestamp format**: The expiry is an integer representing seconds since Unix epoch (1970-01-01 00:00:00 UTC), as used throughout `approvals.py`.

6. **Signature payload**: The payload to sign is the first three parts of the token joined with dots, encoded as UTF-8, as indicated in the docstring: "EXP-0035.approve.1795755245".
