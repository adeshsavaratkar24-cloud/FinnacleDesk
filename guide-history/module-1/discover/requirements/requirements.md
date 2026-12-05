# Requirements - Module 1: The Gemini Call

## Goal

Implement `call_gemini(message_text, system_instruction)` to reliably ask Gemini one question and return its answer with accurate token counts. The function must handle transient failures by retrying, track the total time spent (including retries), and report the exact token counts that Gemini charges for cost tracking in LangSmith.

## Functional Requirements

### FR1: Gemini API Call
The function must call Gemini using the google-genai library with the specified structure:
- Create a client: `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- Call: `client.models.generate_content(model=MODEL_NAME, contents=message_text, config=types.GenerateContentConfig(system_instruction=system_instruction))`
- Send the user's message text and the system instruction that defines FinnacleDesk's behavior

**Test verification:** `test_it_sends_the_question_and_the_instruction` checks that the model name, message text, and system instruction are all passed correctly.

### FR2: Token Count Accuracy
The function must read and return the actual token counts from Gemini's response, never estimating or inventing them:
- Input tokens from `response.usage_metadata.prompt_token_count`
- Output tokens from `response.usage_metadata.candidates_token_count`
- Total tokens from `response.usage_metadata.total_token_count`

These counts determine the cost shown in LangSmith, so they must be exact.

**Test verification:** `test_it_returns_the_real_token_counts` checks that the returned dict contains `{"input_tokens": 12, "output_tokens": 5, "total_tokens": 17}` matching the response's usage_metadata.

### FR3: Retry Logic with Exponential Backoff
When a call fails (network issue, model overloaded, etc.), the function must retry with increasing wait times:
- Maximum 3 attempts total (not 3 retries after the first attempt—3 attempts including the first one)
- Use tenacity: `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))`
- Retry all exceptions to handle various transient errors
- After 3 failed attempts, raise `GeminiAPIError` with a brief message

**Test verification:** 
- `test_a_failure_is_retried` checks that one failure leads to a second attempt that succeeds (2 calls total)
- `test_it_gives_up_after_three_attempts` checks that 3 failures result in GeminiAPIError and exactly 3 calls

### FR4: Response Handling
The function must extract Gemini's reply text from the response:
- Return `response.text` as the "reply" field
- If the response has no text (empty or None), return an empty string `""`
- Do not add placeholders or error messages for empty responses

**Test verification:** `test_it_returns_the_answer` checks that the reply field contains "Hello from Gemini."

### FR5: Duration Tracking
The function must measure and return the total time spent, including all retry attempts and wait periods between them. This shows users how long they actually waited for an answer.

**Test verification:** `test_it_reports_how_long_the_call_took` checks that duration is a number >= 0.

### FR6: Return Format
The function must return a dict with three keys:
```python
{
    "reply": str,  # the answer text, or "" if none
    "usage_metadata": {
        "input_tokens": int,
        "output_tokens": int,
        "total_tokens": int
    },
    "duration": float  # seconds, including retries
}
```

**Test verification:** All tests rely on this structure; handler.py expects these exact keys.

## Guardrails (What Must Never Happen)

### G1: API Key Exposure
The API key must never be printed, logged, or written to any file. It is read from the environment variable `GEMINI_API_KEY` only.

**How enforced:** 
- Use `os.getenv("GEMINI_API_KEY")` to read the key
- Never pass it to logger or print statements
- The finish checklist includes a grep check on staged files to verify no keys leaked

**Test verification:** Manual check at Finish stage using `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"`

### G2: Token Count Fabrication
Token counts must never be estimated, calculated, or invented. They must be read directly from Gemini's `usage_metadata` in every successful response.

**How enforced:** 
- Read from `response.usage_metadata.prompt_token_count`, `candidates_token_count`, `total_token_count`
- No calculations based on message length or model assumptions
- These values flow directly to LangSmith for cost tracking, so accuracy is critical

**Test verification:** `test_it_returns_the_real_token_counts` asserts exact values and includes a message: "Read the counts from the response's usage_metadata; never make them up."

### G3: Infinite Retries
The retry mechanism must have a hard limit to prevent infinite loops when Gemini is down or unreachable.

**How enforced:** 
- Tenacity's `stop_after_attempt(3)` guarantees at most 3 attempts
- After 3 attempts, raise GeminiAPIError and stop

**Test verification:** `test_it_gives_up_after_three_attempts` verifies exactly 3 calls are made when all fail.

### G4: Silent Failures
When all retries fail, the function must raise `GeminiAPIError` (not return None, not return an empty dict, not swallow the error). This ensures handler.py can show the user a friendly message instead of crashing or returning invalid data.

**How enforced:** 
- If retries are exhausted, raise `GeminiAPIError("All 3 attempts failed")` or similar
- Do not catch this exception inside `call_gemini()`

**Test verification:** `test_it_gives_up_after_three_attempts` uses `pytest.raises(GeminiAPIError)` to confirm the exception is raised.

## Out of Scope for This Module

- Multi-turn conversation history (Module 3 will add this)
- Image handling (rejected in handler.py for now)
- Streaming responses (not in the current API pattern)
- Custom retry strategies per error type (we retry all exceptions)
- Response validation beyond checking for empty text

## Summary

This module adds one piece: a reliable function that calls Gemini, retries when needed, and reports accurate token counts for cost tracking. The implementation is about 20-30 lines inside `call_gemini()`, using tenacity for retries, time.time() for duration tracking, and direct access to Gemini's API and usage_metadata.
