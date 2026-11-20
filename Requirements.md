## 3. Specific requirements

### 3.1 External interface requirements

| ID | Interface | Requirement |
| --- | --- | --- |
| EI-1 | Console | The program reads from the standard input and output |
| EI-2 | Hardware Interface | Standard keyboard for line-by-line input and monitor for console text output; no direct hardware access is required. |
| EI-3 | Software Interface | Relies solely on the C++14 or higher Standard Library without third-party dependencies, external databases.|
| EI-4 | Communication Interface | The application is completely self-contained and operates offline without network access. |

### 3.2 Functional requirements

Each functional requirement maps directly to a user story from the GitHub Scrum board: US-2 and US-3.

#### US-2: Design the calculator console interface (#5)

As a user, I want to navigate a clear console menu and receive helpful prompts and messages, so that I can easily control the program and understand every step.

Priority: High. Estimate: 2 SP. Status: Done

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-1.1 | Upon startup, the application displays a welcome screen and presents the main menu with four numbered options: 1 (Enter data), 2 (Calculate), 3 (Clear data), and 4 (Exit). | Manual console check |
| FR-1.2 | If the user enters an invalid menu option: non-numeric text, empty line, or a number outside 1–4, the program displays a clear error message and reprints the menu. | Manual console check |
| FR-1.3 | Selecting option 3 resets all previously entered input parameters: start, end, step, n, and notifies the user that the data has been cleared. | Manual console check |
| FR-1.4 | Selecting option 2 before entering, or after clearing, input data is blocked; the program displays a warning instructing the user to enter data first. | Manual console check |
| FR-1.5 | Selecting option 4 terminates the application cleanly with exit code 0. | Manual console check |


#### US-3: Develop the piecewise expression over an interval (#22)

As a user, I want to input validated interval parameters and compute the piecewise function into a formatted table, so that I can analyze the results accurately without program crashes.

Priority: High. Estimate: 3 SP. Status: Done.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-2.1 | Selecting option 1 prompts the user sequentially for start, end, step, and n, reading an entire input line for each parameter. | Manual console check |
| FR-2.2 | Each input line must contain exactly one valid number; empty lines, alphabetic text, and trailing symbols (such as 3abc) are rejected with an explanatory message. | Manual console check |
| FR-2.3 | The parameter start accepts any valid real number. | Manual console check |
| FR-2.4 | The parameter end must be a real number strictly greater than start; values less than or equal to start are rejected. | Manual console check |
| FR-2.5 | The parameter step must be a real number strictly greater than 0; zero or negative values are rejected. | Manual console check |
| FR-2.6 | The parameter n must be an integer greater than 1; floating-point numbers (e.g., 2.5) or integers ≤ 1 are rejected. | Manual console check |
| FR-2.7 | If the user fails to enter a valid value within 5 consecutive attempts for any parameter, the program automatically assigns a fallback default and notifies the user. | Manual console check |
| FR-2.8 | Once all four parameters are accepted, the program displays a summary of the active input values before returning to the main menu. | Manual console check |
| FR-2.9 | Selecting option 2 with valid data evaluates y for every x starting from start up to end by adding step on each iteration, using the piecewise formula defined in Section 1.2. | Reference check: for start = -3, end = -1, step = 1, n = 2, outputs y = 105.00, 288.00, and 96.00  |
| FR-2.10 | The results are printed in a bordered ASCII table with two columns, formatting all numerical values to two decimal places. | Manual console check |

### 3.3 Logical database requirements

The program does not use a database or external storage files. While running, it holds only the active session parameters in RAM:

| Field | Type | Meaning |
| --- | --- | --- |
| x_start | double | the start of x |
| x_end | double | the end of x |
| step | double | the step |
| n | int | the upper limit of the formula |
