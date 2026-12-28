# Experiment protocol

Copy for a new experiment; use a precise question rather than a desired speedup.

## Question and hypothesis

- Research question:
- Hypothesis and plausible alternative explanation:
- Change being tested:
- Baseline:
- Conditions where the hypothesis should fail:

## Method

- Hardware/accelerator, CPU, memory, operating system:
- Software, driver/framework versions and commit:
- Compiler flags, dtype, numerical tolerances:
- Input data provenance, shape distribution and random seeds:
- Workload settings (global batch, context length, concurrency, steps):
- Warmup, synchronization, repetitions and sampling:
- Whether measurement includes host/device transfers, I/O and setup:
- Compute access and resource budget:

## Metrics

Pick metrics relevant to the hypothesis. Include distributions and uncertainty where appropriate.

- Wall-clock latency, step latency, time to first token, inter-token latency.
- Throughput, bandwidth, utilization, scaling efficiency; power/energy only if measured with a stated measurement boundary.
- Numerical error, output equivalence, reference tests, learning curves or evaluation correctness.
- Failure/recovery, skipped or failed runs, limitations.

## Results and integrity

1. Check the baseline and reference output before interpretation.
2. Confirm equivalent work and comparable settings.
3. Include raw data or a reproducible extraction process, aggregated plots and code.
4. Distinguish measured, simulated and estimated values.
5. Explain uncertainty and any negative results. Do not hide failed trials.
6. Record configuration and how another researcher can rerun it.
7. Respect licenses, data access, research integrity and supervisor approval for publication.

## Conclusion

What did the experiment actually establish? What did it not establish? What is the smallest useful follow-up?
