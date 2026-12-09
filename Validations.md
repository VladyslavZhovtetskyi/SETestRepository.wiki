### 5.1 Software system attributes

Only the quality attributes that can be verified in the current project version are specified. Other typical attributes are excluded because they cannot be evaluated at this stage.

| ID     | Attribute       | Requirement | Verification |
| ------ | --------------- | ----------- | ------------ |
| QA-1.1 | Reliability     | The program shall produce correct and consistent calculation results for valid inputs. It shall reject invalid input and handle errors without unexpected termination. | Perform calculations using different valid inputs, including values from both branches of the piecewise function. Repeat calculations with identical inputs and compare the results. Test invalid inputs and verify that the program continues running. |
| QA-1.2 | Usability       | The program shall provide clear instructions and explanatory messages during data entry. Invalid values shall be rejected, and the user shall be allowed to retry. After five unsuccessful attempts for a parameter, the program shall assign its predefined default value and notify the user. | Perform a manual console walkthrough. Check input prompts, error messages, repeated attempts, and default value assignment for all four parameters. |
| QA-1.3 | Testability     | The program shall support unit testing of its calculation and input-validation functions independently of the console menu interface. | Execute unit tests implemented using the doctest framework. Verify calculation results for different inputs, both branches of the formula, and input-validation cases. Pass if all tests complete successfully without failures. |
| QA-1.4 | Maintainability | The program shall have a modular structure consisting of separate functions and header/source files. The calculation logic, input handling, and user interface shall be organized so that individual parts can be modified without unnecessary changes to others. | Inspect the source code and verify the separation of responsibilities into functions and files. Check that the main function delegates operations to separate functions rather than containing the entire program logic. |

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