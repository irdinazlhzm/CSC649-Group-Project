# Automated Chatbot Testing - Test Cases

## Testing Information

| Test ID | Test Description | Test Input | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC01 | Travel information retrieval | How do I get from San Francisco to Central Park using train? | Relevant travel records are retrieved. | Travel records were successfully retrieved. | PASSED |
| TC02 | Gen Z slang retrieval | What does G.O.A.T. mean? | Relevant slang records are retrieved. | G.O.A.T. was retrieved with its description. | PASSED |
| TC03 | Chatbot response generation | How do I get from San Francisco to Central Park using train? | Chatbot generates a non-empty text response. | Chatbot generated a response successfully. | PASSED |
| TC04 | Empty user input | Empty string (`""`) | Chatbot returns a message asking the user to provide a question. | Chatbot returned an empty-input guidance message. | PASSED |

## Testing Execution

Command used:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_chatbot.py -v
```

## Testing Results

### Manual Testing Results

| Test ID | Test Description | Test Input | Actual Result | Status |
|---|---|---|---|---|
| MT01 | Currency conversion (MYR to USD) | Convert 100 MYR to USD | 100.00 MYR was successfully converted to 24.28 USD. | PASSED |
| MT02 | Known slang detection | What does G.O.A.T. mean? | Correct slang meaning retrieved. | PASSED |
| MT03 | Unknown slang handling | What does rizz mean? | Gemini provided a slang explanation. | PASSED |
| MT04 | Travel fallback | How do I travel from Kuala Lumpur to Penang using train? | Gemini provided general travel guidance. | PASSED |
| MT05 | Travel budget summary | Show my travel budget summary. (Budget RM1,000; expenses RM0) | System displayed the correct budget, expenses and remaining balance. | PASSED |
| MT06 | Budget warning at 80% | Record expenses totalling RM800 against RM1,000 budget. | System displayed an 80% budget usage warning. | PASSED |
| MT07 | Budget exceeded warning | Record an additional RM250 expense. | System displayed RM1,050 total expenses, RM-50 remaining balance and a budget exceeded warning. | PASSED |
| MT08 | Expense Tracker integration | Record RM800 for Food and RM250 for Transport. | Expenses were successfully recorded and included in the budget summary. | PASSED |
| MT09 | Currency conversion (USD to MYR) | Convert 50 USD to MYR | 50.00 USD was successfully converted to 205.91 MYR. | PASSED |
| MT10 | Invalid currency code handling | Convert 100 MYR to XYZ | System rejected the unrecognised currency code and displayed an appropriate error message. | PASSED |
| MT11 | Missing amount validation | Convert MYR to USD | System requested the user to provide the conversion amount. | PASSED |
| MT12 | Negative amount validation | Convert -100 MYR to USD | System rejected the negative amount and displayed an error message stating that the amount must be non-negative. | PASSED |
| MT13 | Currency conversion regression testing | Convert 100 MYR to USD | Currency conversion continued to work correctly after the input validation fixes, returning 24.28 USD. | PASSED |

### Automated Testing

- Total test cases: 4
- Passed: 4
- Failed: 0

### Manual Testing

- Total test cases: 13
- Passed: 13
- Failed: 0

### Overall Testing

- Total test cases: 17
- Passed: 17
- Failed: 0

**Overall Result: PASSED**

### Testing Observations

During negative amount validation testing, the chatbot displayed additional unexpected text (`svgsvgsvgsvgsvg`) after the error message. However, the negative amount was correctly rejected. This observation can be considered for future response formatting improvements.