# Research project portfolio

Projects are scoped proposals, ordered by dependency. A few completed experiments with defensible results are more useful than many unfinished repositories. Use public or synthetic inputs, permitted open models and approved compute only.

## P1 — CPU performance and numerical kernels

**Question:** How does loop ordering, blocking, vectorization or parallelism change matrix multiplication throughput across input sizes?

Implement a simple C++ reference, a cache-tiled version, and one deliberate optimization at a time. Compare against an appropriate library baseline without claiming to outperform it universally. Include boundary sizes and awkward strides. Use warmup and repeated measurements; record compiler flags, CPU, dtype and error. Explain cache misses, arithmetic intensity and bottlenecks.

**Deliverable:** tested implementation, throughput plots and a one-page explanation. **Gate:** no speedup accepted unless the output passes a reference comparison.

## P2 — GPU kernel characterization

**Question:** For reduction, matmul or fused softmax, when is the kernel memory-bound rather than compute-bound?

Begin with one operation; implement a baseline and a limited optimization in CUDA or Triton where supported. Sweep shapes and precisions; measure device time with appropriate synchronization, effective bandwidth, and profiler counters. Estimate arithmetic intensity and theoretical limits; compare against an established library at matched inputs and dtype. Add numerical tolerances and tests for edge cases.

**Deliverable:** an experimental notebook/report, profiler traces, code and environment information. Do not compare simulated throughput against physical GPU counters.

## P3 — LLM inference runtime measurement

**Question:** How do sequence length, concurrency and batching affect time to first token, inter-token latency and aggregate throughput for one open model?

Separate prefill and decode. Use an existing serving engine, for example vLLM or SGLang, rather than rebuilding the entire runtime. Choose controlled prompts and generation settings. Record batch, sequence lengths, precision, hardware, serving version and cache policy. Compare configurations at equal quality settings; report p50/p95 distributions and tail failures, not just tokens/s. If feasible, contribute a benchmark improvement upstream.

**Deliverable:** rerunnable benchmark, workload generator, plots and a bottleneck analysis. **Gate:** ensure the requested workload was actually executed and output quality/correctness did not silently degrade.

## P4 — Distributed training and resilience

**Question:** When does parallel training stop scaling efficiently, and what is the cost of reliable checkpoint/restart?

Use a tiny fixed model and dataset. Implement data parallelism with PyTorch DDP; CPU/Gloo is acceptable for learning, GPU/NCCL only with real hardware access. Maintain equivalent global batch size, seed and optimizer semantics. Measure throughput, step latency, communication overhead and scaling efficiency. Compare restored state after interruption to a continuous baseline using appropriate tolerances. Explore gradient accumulation or sharding only after the simple baseline is understood. On approved accelerator hardware, compare measured model FLOPs utilization (MFU) and tokens/s against a stated FLOPs convention and precision-specific peak, then isolate one communication/compute-overlap or precision change. Model-parallel and expert-parallel experiments are later extensions, not evidence requirements for CPU/Gloo runs.

**Deliverable:** scaling curves, communication timeline, checkpoint correctness tests, and a failure/recovery report. Distinguish hardware benchmarks from simulated results.

## P5 — Evaluation and verification for systems

**Question:** Can an independent evaluation harness detect when an optimized or distributed execution silently deviates from reference behavior?

Use deterministic tasks and trusted reference implementation/independent oracles where possible. Write edge-case and randomized tests. Define correctness, tolerance, sampling strategy, and holdout inputs before running experiments; test for leakage and evaluator bugs. Report confidence intervals or variation across seeds for stochastic outcomes. For documentation or LLM evaluation, validate graders using manually checked examples and record disagreements. For a small checkpoint comparison, fix data, prompts, generation settings and evaluation budget, record log-likelihood and/or verified generation-based scores separately, measure variance across seeds, detect test contamination and compare confidence intervals.

**Deliverable:** CI-ready evaluation harness, validation report and a catalog of observed failures. Formal guarantees require a formal specification and appropriate proof technique; empirical tests do not establish universal correctness.

## Optional research extension — rollout scheduling

Once the previous systems foundation is in place, simulate a workload with different request lengths and compare synchronous vs asynchronous scheduling. Study utilization, latency and policy-version staleness. Use a small toy learning system or synthetic requests and controlled, legitimate workloads. Avoid drawing frontier-scale training conclusions from a toy model.

**Deliverable:** experiment design, scheduling comparison and limitations. A controlled agent-environment variant could use synthetic stateful tasks with isolated episodes, deterministic resets and a verifiable success oracle, then measure rollout throughput, resource contention, failure recovery and time-to-completion. This is a potential thesis direction, not a prerequisite to graduate. See [Hark hiring signals](../career/hark.md).

## Optional research extension — compiler/runtime and numerical optimization

**Question:** For a small numerical operator or expression graph, when does fusion or loop transformation improve execution, and what numerical differences does it introduce?

Implement a small intermediate representation and a reference evaluator, then one transformation or lowering pass. Use a scalar or library baseline. Predict memory traffic and arithmetic cost; inspect generated code and measure comparable workloads. Check edge cases and numerical tolerances, including changed operation ordering. A CPU experiment is useful before moving to GPU code generation. An alternative is to study a numerically stable reduction or sparse solver and compare error, convergence and wall-clock time.

**Deliverable:** a small compiler or numerical artifact, reference tests, controlled measurements and an explanation of limitations. Select this extension instead of another optional project, not as additional required coursework.

## Research opportunities

Target research internships and labs doing HPC, accelerator software, distributed ML or reliable evaluation. Look for an identifiable mentor, a scoped experiment, access to the relevant compute, a realistic timeline and a chance to produce a report or contribution. Select based on scientific fit and eligibility, not just prestige. For public-source contributions, understand the project's benchmarks and review expectations before submitting changes.
