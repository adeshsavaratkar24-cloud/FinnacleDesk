# Requirements Verification Questions - Module 3a

## Question 1: What should the tool return when an employee has no claims?
**A.** An empty JSON array `[]` (Recommended)  
**B.** A JSON object with an empty list field like `{"claims": []}`  
**C.** A message string "No claims found"  
**D.** Other (please describe)

**Why A is recommended:** The tests expect a list directly, and an empty list is the natural Python and JSON way to say "no items".

**[Answer]:**

---

## Question 2: Should the tool validate that the asker_id is a real employee?
**A.** No, return an empty list for unknown employee IDs (Recommended)  
**B.** Yes, raise an error if the employee_id is not in employees.csv  
**C.** Yes, but log a warning and return an empty list  
**D.** Other (please describe)

**Why A is recommended:** The test `test_an_unknown_employee_gets_no_claims` expects an empty list, not an error. This matches how database queries work: filtering by a non-existent ID returns no rows.

**[Answer]:**

---

## Question 3: What date format should expense_date use in the output?
**A.** YYYY-MM-DD as in the CSV, like "2026-12-07" (Recommended)  
**B.** A human-friendly format like "7 December 2026"  
**C.** ISO 8601 with time, like "2026-12-07T00:00:00Z"  
**D.** Other (please describe)

**Why A is recommended:** The task says "dates as YYYY-MM-DD", the test checks for this format, and it's what's already in the CSV.

**[Answer]:**

---

## Question 4: Should the tool read the CSV file on every call or cache the data?
**A.** Read the CSV file fresh on every call (Recommended)  
**B.** Load the CSV once when the server starts and cache it in memory  
**C.** Use a database instead of CSV  
**D.** Other (please describe)

**Why A is recommended:** The module's scope is to build the tool, not to optimize it. Reading the file each time is simpler and matches the given CSV approach. If claims are updated while the server runs, fresh reads pick them up.

**[Answer]:**

---

## Question 5: What field names should the JSON output use?
**A.** Same as the CSV headers: claim_id, employee_id, expense_date, vendor, category, amount, status, decided_by, submitted_on (Recommended)  
**B.** camelCase names like claimId, employeeId, expenseDate  
**C.** A subset of fields, excluding internal ones like decided_by  
**D.** Other (please describe)

**Why A is recommended:** The test checks for fields including "claim_id", "employee_id", "expense_date". Matching the CSV headers keeps the code simple.

**[Answer]:**

---

## Question 6: Should amount be a number or a string in the JSON output?
**A.** A number, like `650` (Recommended)  
**B.** A string, like `"650"`  
**C.** A formatted string with currency, like `"₹650"`  
**D.** Other (please describe)

**Why A is recommended:** The task says "amounts in rupees", meaning the unit is rupees, but numbers are easier for the model to work with (sum, compare). The CSV has plain numbers, and Python's csv reader with appropriate parsing can convert them.

**[Answer]:**

---

## Assumptions

1. **CSV file location:** The expense_claims.csv file is at `data/expense_claims.csv` relative to the project root.

2. **CSV format:** The CSV has a header row and matches the structure shown in the sample: claim_id, employee_id, expense_date, vendor, category, amount, status, decided_by, submitted_on.

3. **Sorting:** "Newest first" means sorting by expense_date descending. If two claims have the same expense_date, their order doesn't matter (or we could use submitted_on as a tiebreaker if needed).

4. **Empty fields:** Some fields like decided_by can be empty (for pending claims). We'll include them in the output as empty strings.

5. **Error handling:** If the CSV file is missing or malformed, the tool should raise a clear error.

6. **Logging:** We'll log tool calls to stderr using Python's logging module, like the search_handbook tool does.
