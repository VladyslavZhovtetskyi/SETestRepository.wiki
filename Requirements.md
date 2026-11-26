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

### 3.2.1 Detailed requirement specifications

The tables above give a short overview. Seven requirements are specified below with the full set of parameters of the requirement template.

#### FR-1.2: Handling of an invalid menu choice

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.2 |
| Requirement Type | Functional |
| Title | Handling of an invalid menu choice |
| Description | If the user enters anything other than 1, 2, 3 or 4 at the main menu prompt, the program shall display an error message and show the menu prompt again. |
| Priority | Medium |
| Source | Laboratory assignment, US-2 (#5) |
| Rationale | A wrong key press must not stop the program or start a wrong action. |
| Preconditions | The main menu prompt is shown. |
| Inputs | Any text typed at the menu prompt. |
| Expected Result | The message "Please type 1, 2, 3 or 4" and the menu prompt again. |
| Acceptance Criteria | 1. The input 5 is rejected with the message.<br>2. The input abc is rejected with the message.<br>3. The input 0 is rejected with the message.<br>4. After the message, the menu prompt appears again and the program keeps running.<br>5. The data entered earlier does not change. |
| Dependencies | FR-1.1 |
| Status | Implemented |

#### FR-1.4: Calculation without data is blocked

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-1.4 |
| Requirement Type | Functional |
| Title | Calculation without data is blocked |
| Description | The program shall not calculate the table if no input data is entered or the data was cleared, and shall instruct the user to enter the data first. |
| Priority | Medium |
| Source | Laboratory assignment, US-2 (#5) |
| Rationale | A table cannot be built from missing values, so the user must be guided to enter them. |
| Preconditions | The program is running, and no data has been entered since the start or since option 3 (Clear data). |
| Inputs | Menu choice 2 (Calculate). |
| Expected Result | A warning message is shown, and the menu prompt appears again. |
| Acceptance Criteria | 1. Right after the start, choice 2 shows the warning and no table.<br>2. After option 3, choice 2 shows the same warning.<br>3. After the warning, the menu prompt appears again.<br>4. The program does not terminate. |
| Dependencies | FR-1.3, FR-2.1 |
| Status | Implemented |

#### FR-2.2: Each input line contains exactly one valid number

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.2 |
| Requirement Type | Functional |
| Title | Each input line contains exactly one valid number |
| Description | When the program asks for start, end, step or n, it shall accept a line only if it contains exactly one number and nothing else. |
| Priority | High |
| Source | Laboratory assignment, US-3 (#22) |
| Rationale | Text or extra symbols in a number field would give wrong or undefined results in the calculation. |
| Preconditions | The user selected option 1, and the program asks for one of the four parameters. |
| Inputs | One line of text typed by the user. |
| Expected Result | A valid number is accepted. Any other line is rejected with the message "Not a number, try again", and the program asks for the same parameter again. |
| Acceptance Criteria | 1. For start, the lines 3.5 and -1.5 are accepted.<br>2. The line abc is rejected.<br>3. The line 3abc is rejected.<br>4. The line 3 4 (two numbers) is rejected.<br>5. After a rejection, the same parameter is asked again, and the attempt counter grows (see FR-2.7). |
| Dependencies | FR-2.1, FR-2.7 |
| Status | Implemented |

#### FR-2.6: Validation of the parameter n

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.6 |
| Requirement Type | Functional |
| Title | Validation of the parameter n |
| Description | The program shall accept n only as a whole number greater than 1. |
| Priority | High |
| Source | Laboratory assignment, US-3 (#22) |
| Rationale | n is the upper limit of the counters in the formula (section 1.1), so it must be a whole number, and the project limits it to values greater than 1. |
| Preconditions | The program asks for n, the fourth parameter. |
| Inputs | One line typed by the user. |
| Expected Result | The value is accepted if it is a whole number greater than 1. Otherwise, the program shows a message and asks again. |
| Acceptance Criteria | 1. The values 2 and 10 are accepted.<br>2. The values 1, 0 and −3 are rejected with the message "Must be greater than 1, try again".<br>3. The value 2.5 is rejected with the message "Not a number, try again", because the line is not a single whole number.<br>4. After 5 failed attempts, the program assigns n = 4 (FR-2.7). |
| Dependencies | FR-2.2, FR-2.7 |
| Status | Implemented |

#### FR-2.7: Default values after repeated input errors

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.7 |
| Requirement Type | Functional |
| Title | Default values after repeated input errors |
| Description | The program shall assign a default value to a parameter if the user fails to enter a valid value for it in 5 attempts, and shall notify the user. |
| Priority | Medium |
| Source | Laboratory assignment, US-3 (#22) |
| Rationale | The user always gets a complete set of data and cannot be stuck in an endless input loop. |
| Preconditions | The user selected option 1 and is entering start, end, step or n. |
| Inputs | Invalid text or invalid values typed for one parameter. |
| Expected Result | The parameter gets its default value, a message shows this value, and the program continues with the next parameter. |
| Acceptance Criteria | 1. After each of the first four invalid attempts, the program shows the reason and asks again.<br>2. After the fifth invalid attempt, the program assigns the default: start = 8, end = start + 10, step = 2, n = 4.<br>3. The program shows a message with the assigned value and says that it can be changed with option 1.<br>4. The program does not terminate and continues with the next parameter. |
| Dependencies | FR-2.1–FR-2.6 |
| Status | Implemented |

#### FR-2.9: Calculation of the result table

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.9 |
| Requirement Type | Functional |
| Title | Calculation of the result table |
| Description | The program shall evaluate y for every x from start to end with the given step, using the piecewise formula of section 1.2. |
| Priority | High |
| Source | Laboratory assignment, US-3 (#22) |
| Rationale | The table of y(x) is the main purpose of the program. |
| Preconditions | The values of start, end, step and n are entered and valid, and the user selects option 2. |
| Inputs | start, end, step, n. |
| Expected Result | A table of pairs x and y. |
| Acceptance Criteria | 1. For x < −2, y is the double sum of (i + x − j)² for i = 0..n+3 and j = 0..n.<br>2. For x ≥ −2, y is the product of (7x − j) for j = 1..n minus 6x multiplied by the sum of (j + 2) / j² for j = 1..n (the sum starts at j = 1, see section 1.2).<br>3. The first row has x = start, and every next x is the previous one plus step, up to end.<br>4. For start = −3, end = −1, step = 1 and n = 2, the table shows 105.00, 288.00 and 96.00. |
| Dependencies | FR-2.1–FR-2.8, FR-2.10 |
| Status | Implemented |

#### FR-2.10: Format of the result table

| Parameter | Value |
| --- | --- |
| Requirement ID | FR-2.10 |
| Requirement Type | Functional |
| Title | Format of the result table |
| Description | The program shall print the results as a framed table with the columns x and y, with one row per calculated x and all values shown with two decimal places. |
| Priority | Medium |
| Source | Laboratory assignment (wireframe), US-3 (#22) |
| Rationale | A fixed format makes the results easy to read and to compare with reference values. |
| Preconditions | The calculation is started with valid data (FR-2.9). |
| Inputs | The pairs x and y calculated by FR-2.9. |
| Expected Result | A framed table in the console. |
| Acceptance Criteria | 1. The table has a title and a header with the columns x and y.<br>2. Every x from start up to end has exactly one row.<br>3. x and y are shown with two decimal places.<br>4. The table is closed by a bottom border line.<br>5. For start = −3, end = −1, step = 1 and n = 2, the rows are: −3.00 / 105.00, −2.00 / 288.00, −1.00 / 96.00. |
| Dependencies | FR-2.9 |
| Status | Implemented |

### 3.3 Logical database requirements

The program does not use a database or external storage files. While running, it holds only the active session parameters in RAM:

| Field | Type | Meaning |
| --- | --- | --- |
| x_start | double | the start of x |
| x_end | double | the end of x |
| step | double | the step |
| n | int | the upper limit of the formula |
