# Application subject (Anwendungsfach): mathematics or electrical engineering?

TUMonline curriculum version 2024 was inspected on 28 December 2026. Exactly one application subject is required. Mathematics is the agreed planning direction; this does not represent a formal TUMonline selection or enrollment. See [TUM's application subject rules](https://www.cit.tum.de/en/cit/studium/studiengaenge/bachelor-informatik/anwendungsfaecher/).

## Recommendation: Mathematics, with a deliberate hardware track

For inference systems and distributed training research, rigorous applied mathematics has the broader pay-off: model behavior, numerical precision, optimization, stochastic processes, and convincing statistical measurement. Combine it with hardware-focused informatics coursework and a real practical rather than sacrificing either side.

| Module | Nominal ECTS | Depth target |
| --- | ---: | --- |
| IN2366 Modeling and Simulation (analysis focus, compulsory) | 9 | State assumptions, discretize a model, control numerical error, and validate simulation against a reference |
| MA2404 Markov Chains (elective, typical summer) | 6 | Derive transition probabilities, reason about stationarity/convergence and connections to stochastic processes and RL |
| MA3409 Applied Regression (elective, planned winter) | 6 | Design sound experiments, estimate effects and uncertainty, validate model assumptions |
| **Total** | **21** | 9 compulsory + 12 electives |

**Selected planning path:** Applied Regression in WiSe 2027/28 after probability and R preparation; Markov Chains and Modeling and Simulation in SoSe 2028 after the mathematical/numerical core. This basket is explicitly listed in the [2024 examination regulations, Annex 2](https://www.tum.de/fileadmin/user_upload_87/ga32lom/BA_IN_27.08.2024-2024-061_Neufassung_.pdf#page=15). See [mathematics progression](mathematics-path.md) for the term-by-term dependencies and mastery gates. Advanced nonlinear optimization remains a useful candidate for later study, not a required part of this basket. MA2012 Introduction to Optimization is the more natural first formal optimization module if extra capacity and recognition are verified. No double-counting with Numerical Programming.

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
