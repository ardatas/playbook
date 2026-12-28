# Zettascale Computing

Public role snapshot: December 28, 2026. [Company careers](https://zscc.ai/careers) and [engineering internship](https://www.ycombinator.com/companies/zettascale-computing/jobs/BsJBiM4-engineering-intern).

The company is a useful motivating example of the hardware/software boundary: specialized accelerators, mapping AI workloads to them, and systems engineering to obtain useful performance.

| Role family | Typical scope | Foundation |
| --- | --- | --- |
| Performance software / kernels | Optimize workloads, characterize memory and compute bottlenecks, implement and benchmark kernels. | C++, architecture, Linux, numerical methods, SIMD/SIMT, GPU profiling |
| Compiler and runtime | Lower operations to executable kernels, schedule work, manage data movement and deployment. | Compilers, IR, optimization, programming languages, ML operators |
| [Silicon / FPGA-to-ASIC](https://www.ycombinator.com/companies/zettascale-computing/jobs/gH8qQtv-member-of-technical-staff-silicon-fpga-to-asic) | Hardware design, verification and accelerator development. | Digital logic, RTL, computer architecture, FPGA tools, timing and verification |
| [Cluster hardware](https://www.ycombinator.com/companies/zettascale-computing/jobs/Gz7iT7S-member-of-technical-staff-hardware-design-cluster) | Hardware integration, communication and system-level reliability. | Networking, board/system design, data-center fundamentals |

The most direct fit for a software-oriented CS student is performance software and runtime, followed by distributed systems and compilers. Silicon design is a viable later specialization if circuit-level work proves appealing; it is not necessary to pursue all four at once.

## Read the claims critically

[Grasshopper announcement](https://zscc.ai/announcing-xpu-grasshopper) reports 51 tokens/s on Gemma 3 1B INT8, batch size one, on a four-tile research FPGA. That is a company-reported measurement. A comparison with another device must control model, quantization, workload, batch size, latency definition and power-measurement boundaries. Host and board power may not be included. Treat it as a research question, not a universal advantage.

## Build evidence

1. Optimize a CPU kernel with a tested reference and measurements.
2. Profile GPU operators with matched shapes and precision; explain bandwidth and compute bottlenecks.
3. Build a controlled inference benchmark and characterize latency vs throughput.
4. Understand how an accelerator runtime moves data, handles numerical error and schedules work.

The internship suggests deep competence in at least one track. Public role availability, eligibility and employment terms must be rechecked directly with the employer before pursuing an application.
