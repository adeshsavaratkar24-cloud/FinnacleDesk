# Execution Plan - Module 5: Signed approval links

## Files to change, in order

1. **`links.py`** (the only application file changed): fill in the four functions, replacing the `raise NotImplementedError` stubs. The module docstring, the function docstrings and the imports stay as they are, adding `hmac` and `hashlib` imports and a small regular expression for the token form.

No other files change. The given files (`approvals.py`, `approval_pages.py`), the locked test file (`tests/test_module5.py`) and every earlier module's file stay exactly as they are.

## Tests

The locked `tests/test_module5.py` is the test suite for this module; it already exists and covers all four requirements (signature value, token form, tampering, wrong key, malformed tokens, expiry, first click, second click, non-waiting claim). No new test file is needed: the locked tests already check every behaviour the requirements name, and the whole-system checks (`approvals.py list` and `decide` twice) cover the rest.

## What I will not do

- No changes to `approvals.py`, `approval_pages.py`, `approvals.py`'s schema, or any test file.
- No new features: no link re-issue command, no e-mailing links, no rate limiting, no extra web pages.
- No refactoring of earlier modules.
- No new files except documents in `guide-docs/`.
