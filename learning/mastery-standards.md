# Technical mastery standards — research engineer track

**End-state:** design, implement, profile and evaluate AI workloads across hardware, runtimes and distributed networks; formulate defensible explanations instead of just reporting benchmark numbers.

This is deliberately demanding. An undergraduate foundation should be deep in core areas, not superficially comprehensive. Keep TUM coursework as the spine, and add independent work only in the gaps. A research engineer does not need to be an analog IC designer, a pure mathematician, an ML scientist and a distributed infrastructure expert simultaneously.

## Levels and evidence

- **L1 — explain:** precisely explain a concept, state assumptions and solve a basic new problem.
- **L2 — derive:** solve non-routine exercises, derive the underlying result or cost model without a code generator or solution, and explain counterexamples.
- **L3 — implement and diagnose:** implement a nontrivial baseline from scratch, test it, diagnose realistic bugs and understand measured performance.
- **L4 — research:** read relevant literature, identify a narrow unresolved question, design and execute a controlled experiment, independently validate the result and explain limitations.

Target **L3 across the core stack, including numerical computing and a practical compiler/runtime baseline; L4 in inference/performance and one complementary research question** (distributed training, compilers, numerics or evaluation). Do not call a topic mastered just because a lecture was watched. Use course exercises and independent closed-book work as evidence; academic assessments are authored by the student.

## 1. Mathematics and numerical analysis

| Domain | Target | TUM foundation | Required demonstration |
| --- | --- | --- | --- |
| Linear algebra | L3 | MA0901 | Prove basic subspace/rank statements; derive least squares, eigenvalue/SVD properties, and implement/compare QR or an iterative solver. Estimate conditioning rather than only calculating a matrix product. |
| Analysis and proof | L2–3 | MA0902, IN0015 | Write epsilon/delta and convergence arguments, derive Taylor error bounds, calculate gradients and Jacobians; explain continuity, differentiation and integrability assumptions. |
| Floating point / numerics | L3 | IN0019, IN2366 | Derive forward/backward error and condition numbers; implement stable summation and softmax; identify catastrophic cancellation, overflow/underflow and effects of FP32, BF16, FP16 and quantized arithmetic. |
| Probability / statistics | L3 | IN0018, MA2404, MA3409 | Conditional probability, expectation/variance, distributions, LLN/CLT, estimation, confidence intervals and Markov transitions/stationarity. Construct an experiment with paired observations, uncertainty and appropriate treatment of correlated samples. |
| Optimization | L3 | MA0901, MA0902, IN0019, IN2064; introductory optimization study; MA2012 is a stretch option | Derive gradient descent, Newton and basic constrained methods; reason about Lipschitz gradients, convexity, convergence and limitations in nonconvex training. Implement optimizers, check gradients by finite differences, compare on controlled objectives. |

Be able to derive the gradient of a layer, gradient accumulation equivalence (with assumptions), and the numerical stability of an operator. For distributed scaling, quantify arithmetic intensity, communication volume and expected speedup. Pure advanced proof topics such as functional analysis or PDEs are elective depth only if a research question requires them; do not make a full pure-math course an artificial prerequisite.

## 2. Circuits, architecture and accelerator literacy

Target **L2 in circuits and L3 in digital logic / computer architecture**. Silicon implementation is an optional additional L4 track, not a simultaneous primary goal.

- Electrical basics: voltage/current, Ohm's law, KCL/KVL, RC transient behavior, simple CMOS inverter and power-delay intuition. Calculate simple circuit behavior and explain the relation between switching, energy and frequency.
- Logic: Boolean algebra, combinational/sequential logic, multiplexers, adders, flip-flops, finite state machines; synchronous timing, setup/hold, metastability, reset and timing closure concepts.
- Architecture: ISA vs microarchitecture, pipeline hazards/forwarding, caches and associativity, virtual memory/TLB, branch prediction, out-of-order execution, coherence and consistency, memory bandwidth, interconnects, SIMD vs SIMT.
- Accelerators: operand dataflow, arithmetic units, tiling, systolic arrays, SRAM vs DRAM, register/shared memory, tensor-core arithmetic, parallel reduction, precision tradeoffs. Explain where the data moves.

**TUM first:** IN0004 + IN0005 + IN2076; [CAPS FPGA practical](https://www.ce.cit.tum.de/caps/lehre/sommersemester-26/praktika/accelerating-convolutional-neural-networks-using-programmable-logic/) (historical IN0012 offering) or [BEAST experimental practical](https://www.ce.cit.tum.de/en/caps/lehre/wintersemester-26-27/praktika/praktikum-evaluierung-moderner-hpc-architekturen-und-beschleuniger/). Make the BEAST lab the first choice for software performance, FPGA first if hands-on digital design is the chosen depth. Ask about permission to audit EI00120/EI0690 without assuming degree credit. The FPGA lab historically used Vitis on x86 Linux/Windows, not macOS; check equipment access and separate practical matching.

**Mastery gate:** implement a small ALU and finite-state controller in a hardware-description language, then a register file and simple datapath with testbench. Simulate a fixed-point matrix multiply or small multiply-accumulate array; verify against a software reference, reset/edge cases and cycle counts. If actual FPGA access is available, compare synthesis resource/timing reports and measured throughput with a predicted bound. Label simulation vs hardware results. No equipment purchase required to begin.

## 3. Low-level programming and theory

Target **L3 for C/C++ and systems debugging, L2–3 for formal CS**.

- C++: object lifetimes, ownership/RAII, pointers, alignment, memory layouts, templates at a practical level, translation/linking, compiler optimization and undefined behavior. Read generated assembly to explain a measured change; use sanitizers, debugger, profiling and regression tests.
- Algorithms: complexity proofs and amortized analysis, graph algorithms, dynamic programming, hash tables, queues, heaps, sorting. Choose a data structure for an actual workload and derive its costs.
- Theory: automata, grammars, decidability and complexity reductions (IN0011); recursion, induction, types, functional programming and invariants (IN0003). Understand what automated tools do and what they cannot guarantee.
- OS: processes/threads, synchronization, scheduling, virtual memory, file and I/O paths; concurrency memory model, atomics, races, deadlocks, backpressure.
- Compilers and runtimes: lexical/parsing basics, intermediate representation and SSA, dataflow/liveness, dependence analysis, lowering, optimization, vectorization, fusion, memory planning and target-specific code generation. IN2227 is a high-value additional elective, not an extra degree requirement. Implement a small IR, a constant-folding/dead-code pass and a simple lowering to a CPU operator; test semantic equivalence, inspect generated assembly and explain the measured result. Explore LLVM or MLIR only after a minimal baseline is understood.

**Mastery gate:** implement and debug a cache-sensitive numerical kernel in C++, with scalar and optimized paths, profiler evidence, sanitizers and a cost model. Independently solve new OS, algorithm and proof problems under timed conditions. Write a concurrent bounded queue and test race/deadlock behavior. A generated implementation that cannot be explained, modified or debugged is not mastery.

## 4. Parallel and distributed systems

Target **L3, progressing to L4 for distributed training**.

TUM foundation: IN0009 Operating Systems; IN0010 Networks and Distributed Systems; IN2147 Parallel Programming; optionally IN2310. IN2147 covers MPI/OpenMP fundamentals rather than a complete CUDA course.

- Networking: TCP behavior, bandwidth vs latency, congestion, topology, TCP/IP, RPC, serialization; explain when RDMA and accelerator interconnects matter.
- Parallel theory: work/span, Amdahl/Gustafson, strong/weak scaling, false sharing, cache coherence, races and thread placement.
- MPI/OpenMP: blocking/nonblocking messages, collectives, reductions, task dependencies and shared-memory synchronization. Derive a ring all-reduce's communication cost and explain where communication overlaps computation.
- Distributed reliability: partial failures, retries/idempotence, consistency and ordering, checkpoint completeness, distributed traces and observability. Understand consensus and replication at L2; go deeper if relevant to the thesis.
- Training systems: compute and activation memory accounting, DDP, FSDP/ZeRO concepts, tensor/pipeline parallelism, gradient accumulation, collective scheduling, mixed precision, input pipelines and checkpoint/restart.

**Advanced training extension:** after DDP and collective semantics, study Megatron-style model parallelism (tensor/pipeline first; sequence, context and expert parallelism when relevant), communication/compute overlap, activation recomputation, FP8/BF16 tradeoffs and model FLOPs utilization (MFU). Derive expected per-device memory, collective traffic and step time; distinguish theoretical peak from measured achieved throughput. Validate mixed-precision output/gradient behavior and recovery before claiming a performance improvement. The [Hark hiring snapshot](../career/hark.md) motivates these as long-term research targets, not additional immediate prerequisites.

**Mastery gate:** implement an MPI or equivalent all-reduce baseline and measure scaling; run a small fixed training task in single-process and multi-process modes. Keep global batch/update semantics equivalent, explain the difference between step time and achieved throughput, measure communication and checkpoint overhead. Show how an interruption affects consistency and verify resumed state with controlled seeds/tolerances. CPU simulations are useful but not evidence of multi-GPU performance.

## 5. ML internals and inference performance

Target **L3 in ML foundations and L4 in inference/performance**.

TUM spine: IN2064 Machine Learning, optional IN2346 Deep Learning, numerical/math modules; supplement with actual accelerator experiments.

- Implement backpropagation, linear/logistic regression, a small MLP and a tiny transformer training loop. Understand the objective and derivatives; do not rely on black-box training until you can explain them.
- Model internals: attention Q/K/V shapes, normalization, embeddings, activation and optimizer states, loss, tokenization. Derive approximate FLOPs, parameter memory and KV cache memory for a specified model and precision.
- GPU execution: thread/block/warp mapping, coalescing, divergence, bank conflicts, occupancy, register pressure, synchronization and async transfers. Learn CUDA and one higher-level kernel language such as Triton using approved hardware.
- Serving: prefill/decode, paged KV cache, continuous batching, scheduling, prefix reuse, quantization, tensor parallelism and load balancing. Understand the throughput/latency/quality tradeoff, not only tokens per second.
- Profiling: Roofline bound, Nsight counters, event timing (synchronize correctly), host overhead, I/O, warmup and repeatability.

**Mastery gate:** predict which stage is memory/compute limited, implement and validate one kernel optimization, benchmark a small transformer on a controlled workload and compare against a real engine. Show p50/p95 TTFT, inter-token latency, request throughput, resource use and output-equivalence/quality checks. Reproduce at least one published result or upstream benchmark at an appropriately small scale; state where reproduction differs.

## 6. Evaluation and verification

Target **L3, with L4 optional thesis/research focus**.

- Numerical correctness: independent oracle/reference, specified tolerances, randomized and edge case tests, rounding and non-associativity. Distinguish bitwise equality from justified numerical equivalence.
- Formal correctness: specifications, invariant proofs, pre/postconditions, temporal properties and model-checking counterexamples. Write and check a small state-machine property; distinguish proofs from tests.
- Empirical AI evaluation: sampling distributions, variance, confidence intervals, train/test leakage, grader validation, disagreement, measurement protocol, workload representativeness and limits of benchmark generalization. For checkpoint comparisons, distinguish log-likelihood scoring from generation-based grading, pin dataset/prompt/decoder/grader versions, quantify prompt/format sensitivity, and use independent verification where possible.
- Research integrity: null result and negative cases, matched workloads/hardware, version pinning, independent replication, artifact licensing and fixed experimental budgets. Define acceptance criteria before running comparisons.

**Mastery gate:** produce a CI benchmark harness that checks correctness before speed claims. Show deliberately faulty variants detected by independent tests; evaluate measurement and grader reliability on a small manually checked set. Formal verification depth requires a suitable specification: do not claim empirical coverage proves all behavior.

## 7. Semester rhythm and hard gates

| Stage | Required output before advancing |
| --- | --- |
| Current exam period | Solve unseen representative exercises without solutions, write concise explanations, complete the seminar with evidence-based comparisons. No parallel portfolio marathon. |
| SoSe 2027 | One tested C++ kernel study, first RTL simulation, MPI/OpenMP exercise and a mathematical notebook of derivations. |
| WiSe 2027/28 | Numerical reliability tests, one GPU operator/profiling study, tiny transformer and an inference baseline that can be run again. |
| SoSe 2028 | Supervised practical or equivalent scoped project, measured distributed training/checkpoint study, evaluation harness. |
| Thesis | Literature review, precise hypothesis, baseline, methodology, reproducible artifact and defensible discussion. |

**Weekly discipline after examinations:** allocate the majority of time to the degree: solve the actual TUM exercises, revisit weak topics, and do spaced closed-book recall. Reserve a bounded 4–6 hours for one hands-on experiment and one paper per week when academic workload allows. During exams, stop optional projects. If a scheduled research placement is full-time, it replaces the independent project block rather than adding to it.

For a new topic, pass four checks: (1) derive/explain without notes; (2) solve fresh problems; (3) implement a small correct baseline unaided; (4) explain the observed performance and uncertainties. A failed gate means review and retry, not move on to another flashy stack.

## Resources for the gaps

- [CUDA C++ best practices](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) and [Nsight Compute profiling](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html): use with a real profiler experiment.
- [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/): implement then modify and benchmark a kernel.
- [Stanford CS336](https://cs336.stanford.edu/): supplement TUM ML with language-model construction.
- [PyTorch distributed documentation](https://docs.pytorch.org/docs/stable/distributed.html): read the collective and process-group semantics alongside IN2147.
- [vLLM benchmark documentation](https://docs.vllm.ai/en/stable/benchmarking/cli/): measure serving and validate workload assumptions.
- [CAPS hardware infrastructure](https://www.ce.cit.tum.de/en/caps/hardware-and-infrastructure/): ask about access through a supervised course or project, do not assume permissions.

The [project portfolio](../research/projects.md) defines the experimental vehicles for these competencies. The [semester matrix](../academics/semester-matrix.md) is the degree spine, not a second independent workload.
