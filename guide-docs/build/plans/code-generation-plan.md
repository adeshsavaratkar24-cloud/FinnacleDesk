# Code Generation Plan - Module 5: Signed approval links

All work is in `links.py`. Each step is checked off in the same turn as it is finished.

## Steps

- [x] 1. Add imports to `links.py`: `hmac` and `hashlib`, and `re` with a compiled pattern `TOKEN_PATTERN = re.compile(r"^(EXP-\d+)\.(approve|reject)\.(\d{1,12})\.([0-9a-f]{64})$")` (the same form `approvals.py` already uses, but anchored so the whole token must match).

- [x] 2. Fill in `sign(payload, key)`: `hmac.new(key, payload.encode("utf-8"), hashlib.sha256).hexdigest()`. `hexdigest()` returns 64 lower-case hex characters.

- [x] 3. Fill in `make_token(claim_id, decision, expires_at, key)`: build `f"{claim_id}.{decision}.{expires_at}"` and return `f"{payload}.{sign(payload, key)}"`.

- [x] 4. Fill in `check_token(token, key, now)`:
  - Match `token` against `TOKEN_PATTERN`. If it doesn't match (wrong number of parts, wrong claim ID form, wrong decision word, non-digit expiry, wrong signature length or non-hex characters), return `("invalid", "", "")`.
  - Split into claim_id, decision, expiry, signature. Recompute the signature with `sign()` over `f"{claim_id}.{decision}.{expiry}"` and compare with `hmac.compare_digest(expected, signature)`. If they differ, return `("invalid", "", "")`.
  - If `now >= int(expiry)`, return `("expired", claim_id, decision)`.
  - Otherwise return `("ok", claim_id, decision)`.

- [x] 5. Fill in `record_decision(conn, claim_id, new_status)`: one guarded UPDATE `UPDATE claims SET status = ?, decided_by = 'manager' WHERE claim_id = ? AND status = 'manager_review'`, executed with the given parameters. Return `cursor.rowcount == 1`. No commit, no read before the write.

- [x] 6. Run `uv run pytest tests/test_module5.py`, `uv run pytest`, `uv run approvals.py list`, `uv run approvals.py decide "<approve link>"` twice, and `uv run check.py`; write the test report with the real output.

## Why these choices (plain words for the student)

- `hmac.new(key, message, hashlib.sha256).hexdigest()` is the standard-library way to make an HMAC. The key and the message go in, and 64 hex characters come out. Anyone holding the key can make the signature; anyone without it can only guess.
- `hmac.compare_digest` compares the two strings without stopping early at the first wrong character. A normal `==` returns False the moment it sees a mismatch, so an attacker who measures the response time can learn how many leading characters they guessed right. The constant-time comparison gives them nothing to measure.
- The expiry check uses `now >= expires_at` because the locked test expects a token whose expiry equals `now` to be expired.
- The guarded UPDATE is the whole race-safety story. SQLite runs a single UPDATE atomically inside the caller's transaction: the WHERE clause checks the old status and writes the new one in one step, so two clicks arriving at the same moment are serialized by the database, and only the first can match `status = 'manager_review'`. The second sees rowcount 0 and changes nothing. Reading the status first and writing after would leave a window where both clicks pass the read.
