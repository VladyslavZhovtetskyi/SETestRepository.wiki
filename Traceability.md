## 4. Traceability

### 4.1 Requirements traceability

Each requirement is linked to the user story it comes from, to the way it is verified, and to the sprint in which it was delivered.

| Requirement | User story | Verification | Sprint | Status |
|---|---|---|---|---|
| FR-1.1–FR-1.5 | US-2 (#5) | Manual console check | 2 | Done |
| FR-2.1–FR-2.8, FR-2.10 | US-3 (#22) | Manual console check | 2 | Done |
| FR-2.9 | US-3 (#22) | Reference check: 105.00, 288.00, 96.00 | 2 | Done |
| QA-1.1 | US-3 (#22) | Boundary and invalid input testing | 2 | Done |
| QA-1.3–QA-1.7 | US-4 (#10) | Architectural inspection, code review | 3 | Done |
| EI-1–EI-4 | US-2 (#5) | Architectural inspection | 2 | Done |
| SRS document | US-5 (#23) | Document review | 4 | In progress |
| Refactoring, exception handling, unit tests | US-6 (#27) | Unit tests (planned) | 5 | Product Backlog |

### 4.2 Backlog overview

Story points are assigned to user stories only. The table shows the planned and completed work per sprint.

| User story | GitHub issue | Tasks | Priority | SP | Sprint | Status |
|---|---|---|---|---|---|---|
| US-1 | #1 (#2, #3, #4) | Workflow and use-case models | Medium | 3 | 1 | Done |
| US-2 | #5 (#6, #8) | Console screens, interface messages | High | 2 | 2 | Done |
| US-3 | #22 (#7, #9) | C++ calculator, input validation | High | 3 | 2 | Done |
| US-4 | #10 (#11, #12, #13) | Repository setup, source publication, README and diagrams | High | 3 | 3 | Done |
| US-5 | #23 (#24, #25, #26) | SRS specification document | High | 3 | 4 | In progress |
| US-6 | #27 (#28, #29, #30) | Refactoring, exception handling, unit tests | Low | 5 | 5 | Product Backlog |

### 4.3 Priority and estimation scales

| Priority | Meaning | Criterion | Examples from the project |
| --- | --- | --- | --- |
| High | The main function does not work, or the work cannot be accepted, without it | Removing it breaks the calculation or the data input | FR-2.2 (one valid number per line), FR-2.6 (validation of n), FR-2.9 (calculation of the table) |
| Medium | It improves the program or the project, but the program still works without it | Removing it makes the program harder to use or to check | FR-1.2 (invalid menu choice), FR-1.4 (blocked calculation), FR-2.7 (default values), FR-2.10 (table format) |
| Low | It is desirable, but it does not affect the main function | Removing it changes nothing for the user | Refactoring into functions (US-6) |

### 4.4 Story point estimation

#### 4.4.1 Approach

In this project, a story point measures the size of a user story: how much work it needs, how complex it is and how many unknown parts it has. It does not measure hours. Story points are assigned to user stories only. Tasks have no points, but they are used to justify the estimate of their story.

The baseline of 1 SP is the smallest complete piece of work in the project: reading the assignment, analysing the formula and drawing one diagram, or publishing the source code to the repository. Both take about 45–60 minutes of focused work. Every other story is compared with this baseline and rounded to the scale 1, 2, 3, 5, 8.

#### 4.4.2 Estimates of the user stories

| User story | SP | Tasks that make up the story | Comparison with the baseline | Approximate effort |
| --- | --- | --- | --- | --- |
| US-1: Model the calculator workflow and use cases | 3 | Activity diagram, Use Case diagram, correction of use-case relationships | Two diagrams and one correction, about three times the baseline | 2–3 hours |
| US-2: Design the calculator console interface | 2 | Console screens, alignment of messages with the design | One design with its correction, about twice the baseline | 1.5–2 hours |
| US-3: Calculate the piecewise expression over an interval | 3 | C++ calculator and result table, input validation | Two branches of the formula, nested loops, a table and the validation of four parameters | 2–3 hours |
| US-4: Set up the repository and project documentation | 3 | Issues and milestones, source publication, README and diagrams | Three tasks of the baseline size | 2–3 hours |
| US-5: Specify the calculator requirements using an SRS document | 3 | SRS template and overview, functional and non-functional requirements, publication | One document in three steps | 2–3 hours |
| US-6: Refactor the calculator, implement exception handling and unit testing | 5 | Functions, exception handling, unit tests | Changes the structure of existing code and adds new tests | 4–5 hours |

#### 4.4.3 Velocity

The velocity of a sprint is the sum of the story points of its completed user stories.

| Sprint | User stories | Planned SP | Completed SP (velocity) |
| --- | --- | --- | --- |
| 1 | US-1 | 3 | 3 |
| 2 | US-2, US-3 | 5 | 5 |
| 3 | US-4 | 3 | 3 |
| 4 | US-5 | 3 | in progress |
| 5 | US-6 | 5 | planned |

The average velocity of the completed sprints is about 3.7 SP. It is used to plan the next sprint: if the planned points are close to the average, the sprint is kept as it is. Sprint 5 has 5 SP, which is higher than the average, because it adds new work (unit tests), so it may be split during planning.

The points and the hours were estimated after the work was done, to show the method, so the hours give only the order of magnitude.