# Learning sequence

For the required levels of depth, mastery tests and TUM modules supporting them, see [technical mastery standards](mastery-standards.md).

## Fundamentals first

- **Mathematics:** linear algebra (matrix products, eigenvalues, norms), calculus and gradients, probability and statistics (expectations, variance, uncertainty), numerical conditioning, rounding, stable computation and optimization.
- **Computer systems:** C/C++, Linux, memory allocation, caching, SIMD/SIMT, threads, synchronization, scheduling, storage, networks and distributed systems.
- **ML basics:** implement small models, understand backpropagation, optimizers and transformer attention. Understand where the compute and memory go before optimizing.
- **Verification:** contracts, invariants, reference implementations, test generation, numerical error bounds and reproducibility.

The focus is in-depth competence rather than memorizing many APIs. After the core sequence, use a small compiler/runtime or numerical optimization experiment as a technical extension: an IR and lowering pass with semantic-equivalence tests, or a numerical algorithm with a conditioning and performance study. Prefer a single extension that shares the current benchmark workload rather than starting unrelated projects. See the [technical specialization ranking](../career/technical-specializations.md).

## 12-week self-study sequence (after core exams)

Adapt to academic load; each week is a theme, not a mandatory deadline. Do not run paid cloud compute without a deliberate budget.

| Weeks | Work | Evidence |
| --- | --- | --- |
| 1–2 | C++ implementation, memory access patterns, profiling, matrix multiplication | Correct reference, benchmark harness, cache-sensitive experiment |
| 3–4 | Parallelism, race conditions, SIMD and thread scaling | Scaling graph and bottleneck explanation |
| 5–6 | CUDA or another available accelerator; reductions, matrix multiplication, numerical precision | Correct GPU kernels, profiler traces, matched comparison |
| 7–8 | Transformer internals, prefill/decode, KV cache, batching | Small-model inference profiler and latency/throughput curves |
| 9–10 | PyTorch distributed execution, collectives, sharding, I/O | Small distributed run with communication analysis |
| 11–12 | Evaluation methodology, independent checks, fault tests and report writing | Reproducible benchmark and correctness report |

A Mac is adequate for CPU fundamentals, software prototypes and small ML runs. CUDA-specific work needs an NVIDIA environment, e.g. an approved shared university GPU. Metal or another backend can be useful but should not be presented as CUDA or NCCL results.

## Resources

- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/) and [Nsight Compute profiling guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) for memory throughput, occupancy and profiling.
- [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/) for writing GPU kernels.
- [Stanford CS336](https://cs336.stanford.edu/) for language-model internals and training systems. Use educational material directly; do your own assignments.
- [vLLM benchmark CLI](https://docs.vllm.ai/en/stable/benchmarking/cli/) for serving metrics.
- [AMD ROCm certified training](https://developer.amd.com/rocm-certified/) and [AMD university learning cloud](https://www.amd.com/en/corporate/university-program/learning-cloud.html) for exploring portability; access must be verified.

## Standards of understanding

For every optimization, be able to answer: What baseline did I compare? Why should the change work? What hardware limit does it address? How did I control the workload? Did results remain correct? Where did it fail? What result would cause me to reject my hypothesis?

End each project with a clean run script, environment description, data provenance, plots, and a short report.
