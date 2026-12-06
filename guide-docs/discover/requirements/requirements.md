# Requirements - Module 3a: Expense Claims Tool

## Goal
Add a secure MCP tool `get_my_expense_claims` that returns an employee's own expense claims. The tool enforces data privacy: an employee sees only their own claims, never anyone else's, by reading the asker's identity from the system rather than from AI-written arguments.

## Functional Requirements

### FR1: Return the asker's claims as JSON
The tool returns a JSON array of expense claim objects for the employee identified in the request's `_meta.asker_id`. Each claim includes these fields with their CSV values: `claim_id`, `employee_id`, `expense_date` (YYYY-MM-DD format), `vendor`, `category`, `amount` (as a number in rupees), `status`, `decided_by`, and `submitted_on` (YYYY-MM-DD format).

**Test:** Call the tool as employee E017; verify the output is a JSON array containing claim EXP-0033 with all nine fields in the correct format.

### FR2: Sort claims newest first
The tool sorts claims by `expense_date` in descending order, so the most recent expense appears first in the array.

**Test:** Call the tool as employee E012, who has two claims (EXP-0027 from 2026-11-20 and EXP-0031 from 2026-12-02). Verify that EXP-0031 comes before EXP-0027 in the output.

### FR3: Accept no inputs from the AI model
The tool's input schema has no properties, giving the AI model no way to specify which employee's claims to retrieve. The tool determines the employee from `ctx.request_context.meta.asker_id` only.

**Test:** Inspect the tool's `inputSchema` from the MCP server's tool list. Verify that the `properties` field is empty or absent.

### FR4: Return an empty array when appropriate
The tool returns an empty JSON array `[]` when the asker has no claims or when the asker_id does not match any employee in the data.

**Test:** Call the tool as employee E999 (who does not exist). Verify the output is `[]`.

### FR5: Reject calls with no asker
If `ctx.request_context.meta` has no `asker_id`, the tool raises an error with a message stating that the asker is missing.

**Test:** Call the tool without passing `meta` to the MCP session. Verify the call fails with `isError=True` and the error message contains the word "asker".

## Guardrails

### G1: The model cannot choose whose claims to retrieve
By design, the tool has no input parameters. The AI model writes the tool's arguments, so giving it no arguments prevents it from naming an employee, even if prompted to do so by a user. The asker's identity comes from `ctx.request_context.meta.asker_id`, which the desk's `mcp_runtime.py` sets and the model never sees.

**Enforcement:** The tool's Pydantic input model is an empty `BaseModel` with no fields. FastMCP generates the tool schema from this model, ensuring the `inputSchema` has no properties.

**Test:** This guardrail is verified by FR3's test (no input properties) and by all tests that confirm an employee sees only their own claims.

### G2: Data reads are safe from injection
The tool reads `data/expense_claims.csv` using Python's `csv.DictReader`, which parses CSV data safely. The employee_id comparison is a simple string equality check on data from the system (not user input), preventing injection.

**Enforcement:** Use the csv module; do not construct shell commands or SQL queries from the asker_id.

**Test:** The existing test suite exercises the tool with various employee IDs. No additional test is needed beyond verifying that the csv module is used.

### G3: Output goes to stdout, logs go to stderr
The MCP protocol sends tool results over stdout as JSON-RPC messages. Any print() to stdout corrupts the protocol stream and breaks the connection. All logging uses Python's `logging` module, which writes to stderr by default.

**Enforcement:** Use `logger.info()` for logging, never `print()`.

**Test:** Run the tool via `tools_check.py` and verify it completes successfully, proving stdout is not corrupted.

## Non-Functional Requirements

### NFR1: Follow the existing pattern
The tool's structure, naming, documentation style, and use of `Context` match the existing `search_handbook` tool in `finnacle_mcp_server/server.py`.

**Test:** Code review confirms the tool uses `@mcp.tool()`, a detailed docstring for the AI model, `asker_id_from(ctx)` to read the asker, and `logger.info()` for logging.

### NFR2: Work with the pinned library version
The tool uses `mcp` version 1.30.0 as specified in `pyproject.toml`.

**Test:** `uv run pytest tests/test_module3a.py` passes, confirming the tool works with the project's dependencies.

## Summary
This tool gives the desk's AI agent access to expense claims while enforcing the core security rule: an employee sees only their own data. The tool's zero-input design ensures that even if the model is prompted to retrieve another employee's claims, it has no mechanism to do so.
