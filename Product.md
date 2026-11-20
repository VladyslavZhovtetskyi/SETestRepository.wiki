### 2.1 Product perspective

This software operates as an independent, self-contained application. It functions on its own and is not integrated into any larger system.

| Interface | Description |
| --- | --- |
| System interfaces | None: the application operates independently as a standalone tool |
| User interfaces | An English-language console text menu where the user selects an action by entering its corresponding number and pressing Enter |
| Hardware interfaces | Standard keyboard input and monitor output handled via the terminal, with no direct hardware access. |
| Software interfaces | The C++ standard library |
| Communication interfaces | None: the program operates completely offline without network connectivity |
| Memory constraints | Minimal memory footprint: the application processes only the active data and outputs the table line by line |

### 2.2 Design constraints

**Operations.** The user starts the program, works in the main menu and leaves it with "Exit".

**Site adaptation requirements.** No installation or manual setup is needed to run the software.


### 2.3 Product functions

- Read and validate each input value entered from the keyboard.
- Calculate y for every x and show the result in console.
- Show the main menu.
- Leave the program with the "Exit" option.

### 2.4 User characteristics

The application is intended for students, teachers, and external users. Students and teachers understand the formula, neither math nor programming skills are necessary because the software performs all calculation on its own. Basic console is sufficient, and the program provides clear explanations for all values and errors.

### 2.5 Constraints, assumptions and dependencies

- n is a whole number greater than 1.
- Numbers are typed with a dot: 6.7, not 6,7.
- A C++14 or newer compiler is needed to build the program.
- The results are double precision numbers, shown with two decimal places.
