### 5.1 Software system attributes

Only quality attributes that can be verified in the current project version are included.

| ID     | Attribute       | Requirement | Verification |
| ------ | --------------- | ----------- | ------------ |
| QA-1.1 | Reliability     | The program shall produce correct and consistent results and handle invalid inputs without unexpected termination. | Test different inputs, both formula branches, repeated calculations and invalid values. |
| QA-1.2 | Usability       | The program shall provide clear prompts and error messages. After five failed attempts, a default value shall be assigned to the parameter. | Manually check prompts, error messages, retries and default values for all four parameters. |
| QA-1.3 | Testability     | Calculation and input-validation functions shall support independent unit testing. | Run doctest unit tests and check that all tests pass. |
| QA-1.4 | Maintainability | The program shall use separate functions and header/source files to organize its logic. | Inspect the code structure and verify the separation of responsibilities. |

#### 5.1.1 Verification log

| № | Requirement | Input or action | Expected result | Result |
| --- | --- | --- | --- | --- |
| 1 | QA-1.1 | Menu choice abc | An error message, the menu appears again | Passed |
| 2 | QA-1.1 | Menu choice 5 | An error message, the menu appears again | Passed |
| 3 | QA-1.1 | x_start = abc | "Not a number, try again" | Passed |
| 4 | QA-1.1 | x_start = 3abc | Rejected, the same question again | Passed |
| 5 | QA-1.1 | x_start = 5, x_end = 3 | "Must be greater than 5, try again" | Passed |
| 6 | QA-1.1 | step = 0 | Rejected with a message | Passed |
| 7 | QA-1.1 | n = 1, then n = 2.5 | Both are rejected with a message | Passed |
| 8 | QA-1.1 | x_start = −3, x_end = −1, step = 1, n = 2, calculated twice | The same table both times: 105.00, 288.00, 96.00 | Passed |
| 9 | QA-1.2 | Five wrong values for x_start | The program assigns x_start = 8, tells the user and goes on | Passed |
| 10 | QA-1.3 | Check the headers and run with the network off | Only standard headers, the program works | Passed |
| 11 | QA-1.4 | `g++ -std=c++14` build | The program builds without errors  | Passed |


### 5.2 Environment characteristics

**Hardware.** Any standard desktop or laptop capable of running a C++ console executable.

**Peripherals.** Standard keyboard and display monitor, no other devices are required.