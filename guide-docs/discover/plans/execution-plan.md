# Execution Plan - Module 3a

## Files to Change

### `finnacle_mcp_server/server.py`
Add the `get_my_expense_claims` tool after the existing `search_handbook` tool. This is the only application file that changes in this module.

**What will be added:**
1. A Pydantic input model `GetMyExpenseClaimsInput` that is an empty `BaseModel` (no fields)
2. The `@mcp.tool()` function `get_my_expense_claims` that:
   - Takes a `ctx: Context` parameter
   - Has no other parameters (enforcing zero inputs)
   - Reads the asker_id using `asker_id_from(ctx)`
   - Raises an error if asker_id is None
   - Reads and parses `data/expense_claims.csv`
   - Filters claims where `employee_id == asker_id`
   - Sorts by `expense_date` descending (newest first)
   - Converts amount to integer
   - Returns the result as JSON string

**Why this file:** It's the MCP server where tools are defined, and the module's scope is to add one tool.

## Tests to Run

1. **`uv run pytest tests/test_module3a.py`** - Runs the seven locked tests that verify all functional requirements and guardrails
2. **`uv run tools_check.py --as E017`** - Manual test to verify E017 sees only EXP-0033
3. **`uv run tools_check.py --as E012`** - Manual test to verify E012 sees only their two claims
4. **`uv run check.py`** - Linter and style checks

## What Will NOT Be Done

- **No changes to test files:** The locked test file `tests/test_module3a.py` stays as-is
- **No changes to given files:** `mcp_runtime.py`, `data/expense_claims.csv`, and `data/employees.csv` remain unchanged
- **No optimization or caching:** The tool reads the CSV file fresh on each call (simple and within scope)
- **No CSV validation:** We assume the CSV is well-formed; error handling covers only missing files
- **No database:** The module uses the existing CSV data files
- **No integration with the chat page yet:** Part 3b will build the agent that decides when to use this tool

## Work Units

This module has one unit of work: add the `get_my_expense_claims` tool to `finnacle_mcp_server/server.py`.
