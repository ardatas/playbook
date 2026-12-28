# Application subject (Anwendungsfach): mathematics or electrical engineering?

TUMonline curriculum version 2024 was inspected on 28 December 2026. Exactly one application subject is required. This document proposes mathematics; it does not represent a formal selection or enrollment. See [TUM's application subject rules](https://www.cit.tum.de/en/cit/studium/studiengaenge/bachelor-informatik/anwendungsfaecher/).

## Recommendation: Mathematics, with a deliberate hardware track

For inference systems and distributed training research, rigorous applied mathematics has the broader pay-off: model behavior, numerical precision, optimization, stochastic processes, and convincing statistical measurement. Combine it with hardware-focused informatics coursework and a real practical rather than sacrificing either side.

| Module | Nominal ECTS | Depth target |
| --- | ---: | --- |
| IN2366 Modeling and Simulation (analysis focus, compulsory) | 9 | State assumptions, discretize a model, control numerical error, and validate simulation against a reference |
| MA2404 Markov Chains (elective, typical summer) | 6 | Derive transition probabilities, reason about stationarity/convergence and connections to stochastic processes and RL |
| MA3503 Nonlinear Optimization (elective, typical winter) | 6 | Derive gradient/Hessian methods, reason about convexity and convergence, and implement methods; first confirm required optimization foundations |
| **Total** | **21** | 9 compulsory + 12 electives |

MA3503 was present as a six-credit option in the applicable TUMonline mathematics tree, and the current-cohort public page also lists it. This is the more ambitious choice for training-systems research; it is not permission to skip introductory optimization. Prepare linear/convex optimization, gradients/Hessians, constrained optimization and convergence basics; if the offering or prerequisites make MA3503 impractical, replace it with **MA3409 Applied Regression (6)**, which is listed and requires probability foundations and R. Regression is an excellent option for evaluation and experiment design rather than a weaker general course. CIT5130002 Data Science and Statistical Thinking (6, summer) is another recognized option to investigate. In the optimization path, still learn statistical estimation, confidence intervals, paired experiments and model evaluation outside the credit basket.

MA2012 Introduction to Optimization is a useful foundational course (9 ECTS) if approved and feasible, but it does not fit the exact 6+6 elective allocation. Do not take incompatible equivalents or count core Numerical Programming a second time.

## Alternative: Electrical Engineering, Chip Design specialization

This is a credible route if hardware design becomes the primary career objective. The 2024 cohort curriculum and [official subject page](https://www.cit.tum.de/en/cit/studium/studiengaenge/bachelor-informatik/anwendungsfaecher/) indicate an 11-ECTS compulsory component and 10-ECTS electives.

| Module | Nominal ECTS |
| --- | ---: |
| EI4693 Introduction to Signal Processing for Informatics | 3 |
| EI5309 Electrical Measurement for Computer Scientists | 3 |
| EI00330 Signal Theory | 5 |
| EI00120 Digital Technology (Chip Design option) | 5 |
| EI0690 Digital System Design with VHDL and SystemC (Chip Design option) | 5 |
| **Total** | **21** |

EI00420 Electronic Circuits (5) is an alternative in the Chip Design catalog. Confirm the current elective combination, prerequisites and schedule with the university. The compulsory courses focus heavily on signals and measurement rather than accelerator microarchitecture specifically; for a software/performance researcher, mathematics plus FPGA/architecture work is the more direct balance. Do not select both subjects or assume ECE courses count as CS electives.

## Decision gate

Keep mathematics as the planned primary route unless the goal changes to RTL, physical design or silicon verification as the main professional specialty. Use IN0004, IN0005, IN2076, the IN0012 FPGA practical option, and independent RTL exercises to test whether hardware design is compelling before changing the degree plan. Ask academic advising to verify the formal subject selection mechanism, elective recognition, module prerequisites and whether additional ECE attendance is possible. No public academic results or personal account details belong in this playbook.
