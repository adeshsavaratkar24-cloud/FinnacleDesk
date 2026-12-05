# Execution Plan - Module 1

## Summary

This module has one deliverable: fill in the body of `call_gemini()` function in `gemini_client.py`. The implementation will add approximately 25-30 lines of code that call the Gemini API with retry logic, extract the response text and token counts, and track the total duration.

## Files to Change

### gemini_client.py
**What changes:** Replace the `raise NotImplementedError(...)` line in `call_gemini()` with the actual implementation.

**Why:** This is the only missing piece. The file already has all imports, the MODEL_NAME constant, the GeminiAPIError class, and the @traceable decorator.

**What stays the same:** Everything above the function body—imports, logging setup, MODEL_NAME, GeminiAPIError class definition, and the @traceable decorator line.

## Implementation Steps

1. **Add the retry decorator** above `call_gemini()` using tenacity's `@retry` with the specified stop and wait parameters.

2. **Track start time** at the beginning of the function to measure total duration.

3. **Create the Gemini client** using `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`.

4. **Call the API** with `client.models.generate_content()`, passing:
   - `model=MODEL_NAME`
   - `contents=message_text`
   - `config=types.GenerateContentConfig(system_instruction=system_instruction)`

5. **Extract the response data**:
   - Reply text from `response.text` (or empty string if None)
   - Token counts from `response.usage_metadata` attributes

6. **Calculate duration** by subtracting start time from current time.

7. **Build and return the result dict** with reply, usage_metadata, and duration keys.

8. **Handle retry exhaustion** by catching tenacity's retry exception and raising `GeminiAPIError` with a brief message.

## Tests to Write

No new test files needed. The module's success is verified by:

1. **Unit tests**: `uv run pytest tests/test_module1.py` (all 7 tests must pass, live test skipped)
2. **Integration test**: `uv run ask.py "What is FinnacleDesk?" --as E012` (must return reply with real token counts > 0)
3. **System check**: `uv run check.py` (all 7 checks must pass)

## What We Will NOT Do

- Change any other files (handler.py, main.py, ask.py, check.py, ui/, tests/test_module1.py are all locked)
- Add logging configuration (already set up at module level)
- Modify the @traceable decorator or its parameters
- Add custom exception types beyond GeminiAPIError
- Implement conversation history (that's Module 3)
- Add input validation for message_text or system_instruction (handler.py does this)
- Change library versions in pyproject.toml

## Verification Strategy

After implementing `call_gemini()`:

1. Run the unit tests to verify the function matches the expected contract
2. Run ask.py with a real question to verify it works end-to-end with the actual Gemini API
3. Run check.py to verify all integrations (chat endpoint, handler function, Gemini API, LangSmith tracing)
4. Manually test through the chat page (POST to /api/chat) to confirm the full flow

This ensures the implementation works in isolation (unit tests) and integrated with the rest of the system (ask.py, check.py, chat endpoint).

## Estimated Scope

- **Lines of code**: ~25-30 lines in one function body
- **Files changed**: 1 file (gemini_client.py)
- **New dependencies**: None (all already in pyproject.toml)
- **Configuration changes**: None (API keys already in .env)
