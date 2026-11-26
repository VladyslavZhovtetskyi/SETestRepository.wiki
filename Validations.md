### 5.1 Logical database requirements

The program does not use a database or external storage files. While running, it holds only the active session parameters in RAM:

| Field | Type | Meaning |
| --- | --- | --- |
| x_start | double | the start of x |
| x_end | double | the end of x |
| step | double | the step |
| n | int | the upper limit of the formula |

### 5.2 Software system attributes


| ID | Attribute | Requirement | Verification |
| --- | --- | --- | --- |
| QA-1.1 | Reliability | Identical input sequences always produce identical mathematical outputs, and malformed user input never terminates the program unexpectedly. | Boundary and invalid input testing |
| QA-1.2 | Usability | The interface guides the user with clear prompts, rejects invalid entries with explanations, and falls back to safe default values after 5 failed attempts. | Manual console walkthrough |
| QA-1.3 | Availability | The calculator runs locally as a standalone executable with zero dependency on external servers or internet connectivity. | Architectural inspection |
| QA-1.4 | Security | The software collects, transmits, or stores no personal user data; all session data is discarded upon exit or reset. | Source code review |
| QA-1.5 | Portability | Written in standard C++14, allowing compilation and execution across Windows, Linux, and macOS using `g++` or MSVC without code changes. | Cross-compiler build check |
| QA-1.6 | Maintainability | Supported by architectural documentation to facilitate future modularization into functions. | Documentation review |
| QA-1.7 | Testability | Deterministic console output and documented reference values allow straightforward verification and future unit testing. | Reference calculation check |


### 5.3 Environment characteristics

**Hardware.** Any standard desktop or laptop capable of running a C++ console executable.

**Peripherals.** Standard keyboard and display monitor, no other devices are required.