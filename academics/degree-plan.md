# Bachelor's program plan

**Planning baseline:** build a strong mathematical and systems foundation without sacrificing examinations, supervised research or experimental quality. The sequence below is conditional on which requirements are already fulfilled, timetable availability and prerequisites. It is not a transcript or promise of completion by a fixed date.

## Semester sequence

### Semester 3 — Winter 2026/27

Prioritize Analysis, Databases, Operating Systems, and the HPC seminar. Study the mathematical and architectural fundamentals rather than accumulating additional projects during examination preparation. IT Security, Numerical Programming and Advanced Computer Architecture are incorporated through the current modules or subsequent suitable offerings where necessary.

Seminar direction: compare profiling and performance-analysis methods; write a technically precise account of what the selected tools measure, what they miss and how to validate conclusions.

### Semester 4 — Summer 2027

| Planned focus (select requirements still needed) | Nominal ECTS |
| --- | ---: |
| Linear Algebra (MA0901) | 8 |
| Functional Programming and Verification (IN0003) | 5 |
| Networks and Distributed Systems (IN0010) | 6 |
| Discrete Probability Theory (IN0018) | 6 |
| Parallel Programming (IN2147) | 5 |

The candidate set is 30 ECTS if all are needed and offered. Networks plus parallel programming directly support distributed training. Linear algebra and probability unlock understand-and-measure ML work. Functional programming adds correctness and specification foundations. If a full-time summer research program conflicts with examination or lab dates, confirm the academic timetable and credit progression before committing; do not assume remote examination or an alternative sitting.

Optional alternative: bring Theoretical Informatics forward if timetable and workload permit, replacing another already satisfied requirement rather than stacking an unmanageable load.

### Semester 5 — Winter 2027/28

| Planned focus (conditional) | Nominal ECTS |
| --- | ---: |
| IT Security (IN0042) | 5 |
| Numerical Programming (IN0019) | 6 |
| Advanced Computer Architecture (IN2076) | 6 |
| Machine Learning (IN2064) | 8 |
| Applied Regression (MA3409, math subject) | 6 |

This is a maximum candidate set of 31 ECTS with these choices. Retain the three current modules only where required. Complete probability and R preparation before Applied Regression. Study introductory optimization alongside numerical and ML foundations rather than attempting an advanced optimization course prematurely. If space is freed by earlier completion, bring general education or the practical course forward after checking eligibility and workload.

Research focus: controlled GPU kernel benchmarks and a small transformer inference experiment. Start a literature review for a narrowly scoped thesis.

### Semester 6 — Summer 2028

| Planned focus (conditional) | Nominal ECTS |
| --- | ---: |
| Theoretical Informatics (IN0011) | 8 |
| Modeling and Simulation (IN2366, mathematics subject) | 9 |
| Markov Chains (MA2404, mathematics subject) | 6 |
| Bachelor's Practical Course (IN0012) | 10 |

Candidate set: 33 ECTS. Aim to take at least one of these earlier if possible rather than overloading the practical semester. Prefer a practical course on HPC architecture, accelerators or parallel-program performance. Research focus: distributed training measurement, checkpoint consistency and evaluation; align the experiments with the lab if its supervisor welcomes that direction.

### Semester 7 — Winter 2028/29, contingency / thesis

| Planned focus | Nominal ECTS |
| --- | ---: |
| Bachelor's Thesis | 12 |
| General education electives (if not already fulfilled) | 6 |

Prefer to distribute general education earlier. The thesis normally has a four-month period; secure a supervisor and confirm admission/registration with the appropriate TUM office before scheduling it. See [official thesis information](https://www.cit.tum.de/en/cit/studies/students/thesis-completing-your-studies/informatics/).

## Elective allocation

**Informatics electives:** Parallel Programming (5) + Advanced Computer Architecture (6) + Machine Learning (8) = 19 nominal ECTS, subject to correct category assignment. This is intentionally a focused selection rather than a list of every advanced AI module. If Advanced Computer Architecture cannot count, choose Compiler Construction (5) or Parallel Program Engineering (5) for an 18-ECTS alternative with Machine Learning and Parallel Programming. Confirm exact eligibility and avoid mutually exclusive modules. Compiler Construction is the strongest optional next choice for runtime/compiler research; Introduction to Deep Learning is another useful choice if feasible. Do not take additional electives just to fill a portfolio.

**Mathematics application subject:** Modeling and Simulation (9) + Markov Chains (6) + Applied Regression (6) = 21. Regression in semester 5 follows linear algebra, probability and R; semester 6 simulation and Markov follow core Analysis, Linear Algebra, Probability and Numerical Programming. See the [mathematics progression](mathematics-path.md). See [subject analysis](application-subject.md) for the actual TUM curriculum comparison and [semester matrix](semester-matrix.md) for the complete unique module allocation.

**General education:** choose approved offerings totaling at least 6 ECTS. Prefer scientific writing, research ethics, presentation or technical communication. An example if recognized and available is the four-credit [CAPS entrepreneurship course](https://www.ce.cit.tum.de/caps/lehre/sommersemester-26/seminare/existenzgruendung-ueberfachliche-grundlagen/) and a recognized two-credit communication course. Verify assignments rather than assume eligibility.

**Practical:** preference for [Experimental Evaluation of Modern HPC Architectures and Accelerators](https://www.ce.cit.tum.de/en/caps/lehre/sommersemester-26/praktika/praktikum-evaluierung-moderner-hpc-architekturen-und-beschleuniger/) or another eligible parallel-computing practical. The linked course is historical, not a guarantee of placement.

## Six-semester versus extended plan

A six-semester finish remains an option only if the remaining requirements, semester offerings, examination progression and thesis admission fit together. A sensible accelerated arrangement would move the practical and general education to semester 5, and reserve semester 6 for remaining theory/math plus thesis only if admission and workload permit. The standard six-semester target should not be achieved through an impractical number of simultaneously demanding modules.

The extended schedule preserves room for research and realistic examination preparation. Recalculate after every examination period using the degree tree privately. Official [progress guidance](https://www.cit.tum.de/en/cit/studies/students/advising/informatics/tips-for-successful-studies/) gives credit milestones by semester; consult advising if the planned sequence approaches a milestone. No registration or application is implied by this roadmap.

## Research and projects along the degree

| Stage | Research activity | Deliverable |
| --- | --- | --- |
| Winter 2026/27 | Performance-analysis seminar and core study | Literature map and careful method comparison |
| Summer 2027 | CPU/GPU performance foundations; seek supervised summer research if dates fit | One reproducible kernel study |
| Winter 2027/28 | Inference system experiments; contribute fixes or benchmark improvements upstream | Reproducible inference benchmark report |
| Summer 2028 | Distributed training lab and evaluation correctness | Small-scale scaling/failure recovery study |
| Thesis stage | One research hypothesis, one method, defensible results | Reproducible thesis artifacts subject to supervisor approval |

The planned projects are proposals, not claims of work completed. See [research projects](../research/projects.md).

For the high-level [experience and learning timeline](../career/experience-timeline.md), and the post-bachelor decision between direct engineering work and [graduate study](../career/graduate-options.md), see the career section.
