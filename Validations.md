### 5.1 Software system attributes

Only the quality attributes that can be verified in the current project version are specified. Other typical attributes are excluded because they cannot be evaluated at this stage.

| ID | Attribute | Requirement | Verification |
| --- | --- | --- | --- |
| QA-1.1 | Reliability | The program shall produce consistent and correct results for identical valid inputs. Invalid inputs shall be rejected with an error message without causing the program to terminate unexpectedly. | Run repeated tests with identical inputs and compare results with expected values. Test invalid and boundary inputs. Pass if all results are correct and invalid inputs are handled without unexpected termination. |
| QA-1.2 | Usability | The program shall display clear prompts for each input parameter. Invalid entries shall produce an explanatory message and allow the user to try again. After five failed attempts, the predefined default value shall be used. | Perform a manual console walkthrough. Check prompts, error messages, repeated input requests, and the use of default values after five failed attempts. |
| QA-1.3 | Testability | The program shall support unit testing of its core functions. Tests shall verify calculation logic, input validation, and expected results for different test cases. | Execute the unit tests implemented using the doctest framework. Pass if all tests complete successfully without failures. |
| QA-1.4 | Maintainability | The program shall have a modular structure that allows individual components to be modified without requiring unnecessary changes to other components. | Review the source code structure and verify the separation of calculation logic, input/output operations, and user interface. |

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