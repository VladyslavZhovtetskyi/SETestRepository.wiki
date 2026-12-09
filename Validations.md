### 5.1 Software system attributes

Only quality attributes that can be verified in the current project version are included.

| ID     | Attribute       | Requirement | Verification |
| ------ | --------------- | ----------- | ------------ |
| QA-1.1 | Reliability     | The program shall produce correct and consistent results and handle invalid inputs without unexpected termination. | Test different inputs, both formula branches, repeated calculations and invalid values. |
| QA-1.2 | Usability       | The program shall provide clear prompts and error messages. After five failed attempts, a default value shall be assigned to the parameter. | Manually check prompts, error messages, retries and default values for all four parameters. |
| QA-1.3 | Testability     | Calculation and input-validation functions shall support independent unit testing. | Run doctest unit tests and check that all tests pass. |
| QA-1.4 | Maintainability | The program shall use separate functions and header/source files to organize its logic. | Inspect the code structure and verify the separation of responsibilities. |

#### 5.1.1 Verification log

| №  | Requirement | Input or action | Expected result | Result |
| -- | ----------- | --------------- | --------------- | ------ |
| 1  | QA-1.1 | Calculate using x_start = -3, x_end = -1, step = 1, n = 2 | Results: 105.00, 288.00, 96.00 | Passed |
| 2  | QA-1.1 | Repeat calculation with identical inputs | Identical results | Passed |
| 3  | QA-1.1 | Enter invalid parameter values | Invalid values are rejected without program termination | Passed |
| 4  | QA-1.2 | Enter abc as x_start | An error message appears, and the program asks again | Passed |
| 5  | QA-1.2 | Enter five invalid values for each parameter | The corresponding default value is assigned and displayed | Passed |
| 6  | QA-1.3 | Run doctest unit tests | All unit tests pass | Passed |
| 7  | QA-1.4 | Inspect header and source files | Code is organized into separate functions and files | Passed |
| 8  | QA-1.4 | Inspect the main function | Main delegates operations to separate functions | Passed |


### 5.2 Environment characteristics

**Hardware.** Any standard desktop or laptop capable of running a C++ console executable.

**Peripherals.** Standard keyboard and display monitor, no other devices are required.