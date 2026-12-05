# Requirements Verification Questions - Module 1

Before writing the requirements document, I need to clarify a few design choices. Please answer each question below.

---

## Question 1: Retry Behavior on Different Error Types

The tenacity retry decorator will catch all exceptions by default. Should we retry **all** exceptions from Gemini, or only specific ones like network errors and 503 "overloaded" responses?

**A.** Retry all exceptions (simplest approach, matches test behavior)  
**B.** Retry only network-related errors and 503/429 status codes  
**C.** Retry only exceptions with "overloaded" or "rate limit" in the message  
**D.** Other (please describe)

**Recommended:** A - The tests expect retries on generic RuntimeError, suggesting we retry broadly. This keeps the implementation simple and handles various transient issues.

[Answer]: A

---

## Question 2: Response Text Handling

What should `call_gemini()` return if Gemini's response has no text (empty or None)?

**A.** Return an empty string "" for the reply field  
**B.** Raise GeminiAPIError because a response without text is invalid  
**C.** Return a placeholder like "(no response)"  
**D.** Other (please describe)

**Recommended:** A - The docstring says `"reply": the answer's text ("" if there is none)`, so an empty string matches the spec and handles edge cases gracefully.

[Answer]: A

---

## Question 3: Timing Measurement

Should the `duration` field include only the final successful call time, or all retry attempts combined?

**A.** Total time including all retry attempts and waits  
**B.** Only the final successful call's time  
**C.** Sum of all attempt times, excluding wait periods  
**D.** Other (please describe)

**Recommended:** A - For cost tracking and performance monitoring, knowing the total time the user waited (including retries and backoff) is most useful.

[Answer]: A

---

## Question 4: Logging During Retries

Should we log each retry attempt to help with debugging?

**A.** Yes, log each attempt and failure at INFO level  
**B.** Yes, log at WARNING level since retries indicate problems  
**C.** No, stay silent during retries to avoid log noise  
**D.** Other (please describe)

**Recommended:** A - Since logging is already configured in gemini_client.py, logging retries at INFO level helps students see what's happening without being too alarming. The final error (if all retries fail) can be logged at ERROR.

[Answer]: A

---

## Assumptions I'm Making

1. **API Key Format**: The `.env` file contains `GEMINI_API_KEY=<key>` and load_dotenv() has already run (it's at module level in gemini_client.py).

2. **Response Structure**: The Gemini response object has `.text` for the reply and `.usage_metadata` with `prompt_token_count`, `candidates_token_count`, and `total_token_count` attributes.

3. **Model Name**: `MODEL_NAME = "gemini-3.5-flash-lite"` is correct and doesn't need verification against PyPI (it's a Gemini model identifier, not a package version).

4. **Tenacity Integration**: The `@retry` decorator from tenacity will work with the existing `@traceable` decorator without conflicts.

5. **Test Expectations**: The locked tests define the contract: 3 attempts max, exponential backoff, return dict with specific keys, and GeminiAPIError after all failures.

Do these assumptions match your understanding? Please let me know if any need adjustment.

---

**Next Step**: After you answer these questions, I'll write the requirements document with functional requirements, guardrails, and test mappings.
