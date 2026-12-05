# Code Generation Plan - Module 1

## Implementation Checklist

### Step 1: Add the retry decorator
- [x] Import the retry decorator from tenacity (already imported at top of file)
- [x] Add `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))` above the existing `@traceable` decorator
- [x] The decorator order matters: @retry goes above @traceable so retries are tracked properly

**Why:** This gives us automatic retry logic with exponential backoff. The first wait is 1 second, then 2 seconds, capped at 4 seconds maximum. After 3 attempts total, tenacity raises RetryError.

---

### Step 2: Set up timing and prepare for retry handling
- [x] Add `start_time = time.time()` as the first line in the function body
- [x] Wrap the main logic in a try-except block to catch tenacity's `RetryError`

**Why:** We need start_time before any retries happen so we can measure the total duration including all attempts and waits. The try-except lets us convert RetryError into our custom GeminiAPIError.

---

### Step 3: Create the Gemini client
- [x] Inside the try block, create: `client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`

**Why:** The client needs the API key from the environment. Each call creates a fresh client—this is simpler than managing a singleton and works fine for the desk's usage pattern.

---

### Step 4: Call the Gemini API
- [x] Create the config: `config = types.GenerateContentConfig(system_instruction=system_instruction)`
- [x] Make the call: `response = client.models.generate_content(model=MODEL_NAME, contents=message_text, config=config)`

**Why:** This follows the google-genai library's pattern. The system_instruction tells Gemini how to behave (as FinnacleDesk), and contents is the user's question.

---

### Step 5: Extract the reply text
- [x] Get the text: `reply_text = response.text if response.text else ""`
- [x] Use conditional to handle None or empty responses gracefully

**Why:** Sometimes Gemini returns a response with no text (maybe due to safety filters or other reasons). The requirement (FR4) says to return empty string in that case, not crash.

---

### Step 6: Extract token counts from usage_metadata
- [x] Read `usage = response.usage_metadata`
- [x] Build the usage dict:
  ```python
  usage_metadata = {
      "input_tokens": usage.prompt_token_count,
      "output_tokens": usage.candidates_token_count,
      "total_tokens": usage.total_token_count
  }
  ```

**Why:** These exact field names match what handler.py expects and what the tests verify. LangSmith reads these for cost tracking, so accuracy is critical (FR2, G2).

---

### Step 7: Calculate duration and build result
- [x] Calculate: `duration = time.time() - start_time`
- [x] Build the return dict:
  ```python
  return {
      "reply": reply_text,
      "usage_metadata": usage_metadata,
      "duration": duration
  }
  ```

**Why:** Duration includes all retries and waits (FR5). The dict structure matches what handler.py expects and what all tests verify (FR6).

---

### Step 8: Handle retry exhaustion
- [x] Add except block: `except RetryError as e:`
- [x] Log the error: `logger.error(f"Gemini call failed after 3 attempts: {e}")`
- [x] Raise: `raise GeminiAPIError("Gemini API unavailable after 3 attempts") from e`

**Why:** When all 3 attempts fail, tenacity raises RetryError. We catch it, log it for debugging, and raise GeminiAPIError so handler.py can show the user a friendly message (FR3, G4).

---

### Step 9: Optional - Add retry logging
- [ ] Consider adding a `before_sleep` callback to log retry attempts at INFO level
- [ ] Example: `before_sleep=lambda retry_state: logger.info(f"Retry attempt {retry_state.attempt_number} after error")`

**Why:** This helps students see retries happening during development. It's optional because the tests don't require it, but Question 4 answer (A) suggested INFO-level logging.

---

## Expected Code Structure

The final `call_gemini()` will look like:

```python
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))
@traceable(run_type="llm", name="gemini_call",
           metadata={"ls_provider": "google_genai", "ls_model_name": MODEL_NAME})
def call_gemini(message_text: str, system_instruction: str) -> dict:
    """...(docstring unchanged)..."""
    start_time = time.time()
    
    try:
        # Steps 3-7: client creation, API call, extraction, return
        ...
    except RetryError as e:
        # Step 8: convert to GeminiAPIError
        ...
```

Approximately 25-30 lines total inside the function body.

---

## Verification After Coding

After implementing all steps:
1. Run `uv run pytest tests/test_module1.py` - all tests must pass
2. Run `uv run ask.py "What is FinnacleDesk?" --as E012` - must return reply with token counts
3. Run `uv run check.py` - all 7 checks must pass
4. Test POST to /api/chat endpoint using TestClient

If any verification fails, debug and fix before moving to Finish stage.
