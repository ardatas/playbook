# Thesis directions and mentor selection

Choose one question small enough to answer credibly in a bachelor's thesis. The exact topic, artifacts, data and publication rights must be agreed with a supervisor. No thesis placement is assumed.

## Preferred: distributed AI systems performance

**Candidate question:** How does request-length variability affect scheduling efficiency, tail latency and policy-version staleness in asynchronous rollout workloads?

- Establish synchronous scheduling baseline.
- Control workload length distribution and available resources.
- Compare a small number of scheduling variants.
- Measure utilization and throughput alongside latency and staleness.
- Validate reproducibility and interpret the limits of small-scale or simulated experiments.

This connects inference serving and distributed post-training but should be narrowed to the infrastructure question, not a claim about frontier RL performance.

## Alternative A: inference performance

How does a specified cache policy or batching strategy affect the latency-throughput tradeoff for one model and controlled workload? Compare a realistic baseline, isolate a single change and distinguish prefill from decode. Include output-equivalence/quality checks.

## Alternative B: distributed training correctness and resilience

What is the performance cost of more frequent checkpointing, and under what assumptions does interrupted training resume equivalently? Use a small reproducible training setup, verify state and evaluate failure/recovery overhead.

## Alternative C: numerical verification of optimized kernels

For an operator and a small set of precisions, where does performance optimization introduce unacceptable numerical deviations? Characterize inputs, compare against a reference, and define an explicit error criterion. Formal verification can be a separate extension if there is a suitable specification and supervisor.

## Alternative D: compiler/runtime optimization for numerical workloads

How does a specified lowering, tiling or fusion transformation affect data movement, runtime and numerical error for a small operator family? Build a trustworthy reference and compare matched inputs and precisions. This has direct AI relevance while remaining applicable to scientific computing and accelerator software. Scope the problem to one target and one transformation; do not rebuild a general compiler.

## Lab selection

Start with TUM groups covering computer architecture, parallel systems, compilers, networking/distributed systems, machine learning and verification. The [CAPS teaching catalog](../academics/course-catalog.md) is a starting point for related practical experience; historical teaching topics are not current thesis vacancies. Review recent papers and available thesis topics directly with faculty.

What to look for:
- A research question with a measurable outcome and suitable computing resources.
- A supervisor who can guide experimental methodology, not just implementation.
- A defensible comparison, feasible scope and permission to release artifacts.
- A timeline compatible with coursework, thesis admission and supervised research.

Read a paper deeply, reproduce a small result, identify a limitation, and propose a narrow test. Avoid starting from a broad ambition such as “make AI training faster.”
