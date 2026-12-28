# Mathematics progression: chosen Anwendungsfach

**Decision, 28 December 2026:** Mathematics is the selected planning direction for AI systems and performance research. The modules below form one degree-credit path with the prerequisites learned in earlier terms, not an assortment of simultaneous mathematical interests. No administrative selection or registration is implied.

## The exact 21 ECTS basket

| Planned term | Module | Nominal ECTS | Purpose |
| --- | --- | ---: | --- |
| WiSe 2027/28 | MA3409 Applied Regression | 6 | Statistical inference, experiment design, model assumptions and evaluation |
| SoSe 2028 | MA2404 Markov Chains | 6 | Stochastic processes, transition dynamics, steady state and probabilistic reasoning |
| SoSe 2028 | IN2366 Modeling and Simulation (Focus Analysis) | 9 | Mathematical modeling, dynamical systems and numerical simulation |
| | Total | **21** | 9 compulsory + 12 elective |

This is the stricter prerequisite-first choice, replacing the earlier tentative MA3503 option. The [2024 Informatics examination regulations, Annex 2](https://www.tum.de/fileadmin/user_upload_87/ga32lom/BA_IN_27.08.2024-2024-061_Neufassung_.pdf#page=15) explicitly list all three. [Current mathematics application-subject guidance](https://www.cit.tum.de/en/cit/studium/studiengaenge/bachelor-informatik/anwendungsfaecher/) confirms the 9+12 structure and the probability/R foundation for MA3409. MA3503 remains interesting and was present in the degree tree, but it is an advanced optimization course and is not named in the original 2024 annex's example basket. The catalog is non-exhaustive and can change. Do not rely on that course's availability or an unfamiliar credit version when an equally relevant, explicitly listed path exists.

The emphasis on statistical soundness is intentional: performance comparisons and evaluation are not credible unless the experimenter can reason quantitatively about variation, uncertainty, confounders and model fit. Optimization is still an essential *competency*, addressed within the foundations and ML study rather than forcing an advanced course before its mathematical preparation.

## Sequence and readiness gates

| Phase | TUM modules forming the spine | Learn and demonstrate by the end of the phase | Why this unlocks the following term |
| --- | --- | --- | --- |
| Winter 2026/27 | MA0902 Analysis; existing Discrete Structures foundation | Sequences/series, limits, continuity, derivatives, integrals, Taylor error; logic, induction, elementary combinatorics. Independently solve new representative problems. | Calculus and proof literacy before linear algebra/numerics/advanced modeling. |
| Summer 2027 | MA0901 Linear Algebra; IN0018 Discrete Probability; IN0003 Functional Programming and Verification | Vector spaces, linear maps, rank/nullity, bases, orthogonality, eigenvalues, least squares; conditional probability, random variables, expectation/variance, distributions and independence; induction, invariants, rigorous proofs. | Provides linear and probabilistic foundations for regression, numerical methods, ML and Markov chains. |
| Summer-to-winter transition | Refresh math through small independent exercises; no new credit claim | R basics (data frames, vectors, plotting, fitting a linear model); multivariable gradients/Jacobians, norms, matrix conditioning; derive least squares and check an analytic gradient numerically. | Be ready for applied regression and ML before the first week, not learning the notation during the course. |
| Winter 2027/28 | IN0019 Numerical Programming; IN2064 Machine Learning; MA3409 Applied Regression | Floating point, numerical stability, conditioning and linear systems; gradients, optimization, regularization; statistical estimation, confidence intervals, hypothesis tests, model diagnostics, multiple/logistic regression and uncertainty. | Mathematical/numerical and statistical toolkit before simulation, stochastic dynamics, distributed-training experiments. |
| Winter-to-summer transition | Consolidation of analysis, algebra, probability and numerics | Solve a small linear ODE and approximate it with Euler's method; calculate error for two step sizes. Compute conditional transition probabilities and powers of a stochastic matrix. | Enter MA2404 and IN2366 with a working computational and mathematical baseline. |
| Summer 2028 | MA2404 Markov Chains; IN2366 Modeling and Simulation | Markov property, transition matrices, recurrence/irreducibility, stationarity and limiting behavior; multivariable calculus, mathematical model selection, discrete-event and continuous simulation, ODE discretization, validation and numerical error. | Combine modeling with evidence-based systems experiments; derive workload models and interpret bottlenecks. |
| Thesis stage | Research with a suitable supervisor | Formulate a precise hypothesis about inference, distributed training, or numerical correctness; model and predict performance, use matched tests and confidence intervals, verify outputs and discuss limitations. | A defensible research contribution rather than a collection of unrelated skills. |

The institution's published schedule patterns are not actual future course confirmations. Summer 2027 and 2028 listings must be verified before registration. The 2024 annex recommends numerical programming earlier for mathematics; it remains a compulsory math-core module only, not a second application-subject credit. Complete it before IN2366. The sequence uses whichever already-satisfied requirements are applicable, without duplicate registration.

## What counts as preparedness

**Applied Regression:** derive least squares in an uncomplicated full-rank case, explain assumptions and errors, calculate variance and conditional probabilities, create/plot an R dataset and fit a simple linear regression. In the course, investigate residuals, confidence intervals, prediction versus inference and logistic/count regression. An example in systems: compare latency under controlled changes in batch size and hardware configuration; account for correlated samples.

**Markov Chains:** use matrix multiplication and powers, solve a simple linear system, compute conditional probabilities and interpret expectation. In the module, work with finite and countable-state chains and reason about stationary distributions, recurrence and convergence where covered. An example: analyze a toy discrete-state scheduler or failure/recovery process. Do not mistake a toy Markov model for proof about a real distributed runtime.

**Modeling and Simulation:** handle derivatives and integrals, matrices, elementary differential equations, numerical error and a simple event-driven simulation. In the module, formulate a model from assumptions, choose discrete or continuous techniques, implement and validate against known results, and explain discretization error. An example: compare a simple queueing or simulation model of workload arrival and service with observed serving traces.

## Optimization: keep the door open without breaking the sequence

Learn the mathematical building blocks in Analysis/Linear Algebra, then gradient descent, Newton's method, convexity, constraints and convergence in ML/numerical study. Implement gradient checks and compare optimizers on a small objective. If, after these courses, a formal optimization elective fits the degree tree and time budget, prefer an introductory course such as MA2012 before MA3503. Neither is required for the chosen 21-ECTS basket; no extra burden is implied. A graduate-level optimization course is a sensible continuation, especially for training systems or numerical research.

## Timing guardrails

- Prioritize core examinations and HPC seminar now. Do not start a parallel mathematics certificate or separate portfolio project in the exam period.
- Use semester 4 for prerequisite acquisition rather than racing into another math module. If a scheduled offering or required exam is missed, retain the dependency order and replan, not overload the next term.
- Keep semester 5 regression and semester 6 simulation/Markov as the primary allocation. If actual dates conflict, use the next eligible offering; a technically strong six- or seven-term outcome is better than pursuing a rigid date at the expense of prerequisites.
- Confirm formal Anwendungsfach selection and category recognition with TUM; the degree regulations normally call for selection by the start of the third term. This is an administrative check, not an instruction to submit a selection.
