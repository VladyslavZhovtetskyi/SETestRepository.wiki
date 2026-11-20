# Software Requirements Specification

**Product:** Function calculator 

**Author:** Zhotetskyi V. V., group KN-226e, NTU “KhPI”

**User story:** US-5 (#23), Sprint 4

**Version:** 1, November 2026



## 1. Purpose

This document defines the expected functionality of the Function Table Calculator. The customer relies on it for acceptance, while the developer uses it for building and testing the software. Every requirement is assigned an identifier and a verification method.

The product requirements mirror the user stories in the GitHub Product Backlog. Since each functional requirement below corresponds to a specific user story, both this document and the Scrum board share identical numbering.

### 1.1 Definitions

| Term | Meaning |
| --- | --- |
| x | the argument of the function |
| y | the value of the function of variant 7 for one x |
| x_start, x_end, step | the first value of x, the last value of x and the step between two values of x |
| n | the upper limit of the counters in the formula, a whole number |
| Result table | the list of pairs x and y for every x from start to end |
| User story | a requirement written as “As a …, I want …, so that …” |
| Story points (SP) | the relative size of a user story: 1, 2, 3, 5, etc |
| Priority | Low, Medium or High |


### 1.2 System overview

The Function Calculator is a console program in C++. It calculates the function for every x from the start value to the end value with the given step:

```
y = Σ (i = 0..n+3) Σ (j = 0..n) (i + x - j)²,                      if x < -2
y = Π (j = 1..n) (7x - j) - 6x * Σ (j = 0..n) ((j + 2) / j²),      if x ≥ -2
```

The formula is given with j = 0 in the second sum. The term with j = 0 has a zero denominator, so the program starts this sum from j = 1. This is a deviation from the formula, and it is the only one.

### 1.3 References

1. IEEE Std 830-1998. Recommended Practice for Software Requirements Specifications.
2. Melnyk K. Methodical recommendation to Software Engineering laboratory practice. NTU “KhPI”, 2026.
3. Zhotetskyi V. V reports of laboratory works 1–3, folder `docs/modeling`,  `docs\coding`, `docs\planing`.
4. Repository of the project on GitHub: https://github.com/VladislavZhovtetskiy/SETestRepository
5. Scrum board of the project on Github: https://github.com/users/VladislavZhovtetskiy/projects/15