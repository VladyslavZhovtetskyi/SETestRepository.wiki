### 5.1 Software system attributes

Only the attributes that can be verified in this project are specified. The other typical attributes (maintainability, testability, security) are not specified here, because they cannot be checked in the current version. Maintainability and testability are addressed by the refactoring and the unit tests planned in US-6.

| ID | Attribute | Requirement | Verification |
| --- | --- | --- | --- |
| QA-1.1 | Reliability | The same input always gives the same results. A value that is invalid (text, or a number outside the allowed range) is rejected with a message, and the program does not stop. | Invalid and boundary input tests (section 3.4.1) |
| QA-1.2 | Usability | The interface shows a clear prompt for every parameter, rejects an invalid entry with an explanation, and uses a default value after 5 failed attempts. | Manual console walkthrough (section 3.4.1) |
| QA-1.3 | Availability | The program runs locally, uses no network and writes no files. | Check of the included headers (standard library only) and a run without a network connection |
| QA-1.4 | Portability | The program is written in standard C++14 and builds with `g++ -std=c++14` without errors. | Build with g++ on [your operating system] and on a second compiler [name] |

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