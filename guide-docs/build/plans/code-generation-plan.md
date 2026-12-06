# Code Generation Plan - Module 3a

## Steps

- [x] **Step 1:** Create the empty Pydantic input model `GetMyExpenseClaimsInput`
  - Create a class that inherits from `BaseModel`
  - Add a docstring: "The checked input of get_my_expense_claims."
  - Define no fields (empty model means no inputs)

- [x] **Step 2:** Define the `get_my_expense_claims` tool function
  - Add `@mcp.tool()` decorator
  - Function signature: `def get_my_expense_claims(ctx: Context) -> str:`
  - No other parameters (enforcing zero inputs from the model)
  - Write a detailed docstring for the AI model that describes:
    - What the tool returns (JSON array of expense claims)
    - That it returns only the calling employee's claims
    - That claims are sorted newest first
    - Each field and its format (claim_id, employee_id, expense_date as YYYY-MM-DD, vendor, category, amount in rupees as a number, status, decided_by, submitted_on as YYYY-MM-DD)
    - That the tool takes no input

- [x] **Step 3:** Read and validate the asker_id
  - Call `asker_id_from(ctx)` to get the asker
  - If asker_id is None, raise an error: "No asker_id in request metadata"
  - Log the call with `logger.info("get_my_expense_claims called by %s", asker_id)`

- [x] **Step 4:** Read and parse the CSV file
  - Import `csv` module at the top of the file
  - Import `Path` from `pathlib` at the top of the file
  - Construct the path: `Path(__file__).parent.parent / "data" / "expense_claims.csv"`
  - Open the file and use `csv.DictReader` to read rows
  - Handle FileNotFoundError with a clear error message

- [x] **Step 5:** Filter and transform the claims
  - Filter rows where `row["employee_id"] == asker_id`
  - Convert `amount` from string to int for each claim
  - Collect filtered claims into a list of dictionaries

- [x] **Step 6:** Sort the claims newest first
  - Sort the list by `expense_date` in descending order
  - Use `sorted(claims, key=lambda c: c["expense_date"], reverse=True)`

- [x] **Step 7:** Return the result as JSON
  - Use `json.dumps(claims, ensure_ascii=False)` to convert to JSON string
  - Return the JSON string

- [x] **Step 8:** Run the tests
  - Run `uv run pytest tests/test_module3a.py` and verify all tests pass
  - Run `uv run tools_check.py --as E017` and verify only EXP-0033 is listed
  - Run `uv run tools_check.py --as E012` and verify only E012's claims are listed (EXP-0031, EXP-0027)
  - Run `uv run check.py` and verify every line passes
