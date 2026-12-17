# Sriram Shastry

### CPU, GPU & DSP Performance Engineering | Numerical Computing | HPC

**From fixed-point DSP algorithms to SIMD mathematical libraries
and GPU compute kernels, I turn mathematical complexity into
hardware-efficient software.**

I help engineering teams improve computational performance,
numerical accuracy and hardware utilization through algorithm
design, compiler optimization and architecture-aware programming.

My engineering work spans embedded signal processing, mathematical
libraries, compiler infrastructure, scientific computing and
AI acceleration.

**Open-source contributions and ongoing submissions across LLVM,
Intel ISPC, NVIDIA CUTLASS, Sound Open Firmware, FreeBSD and cuPIQP.**

[Technical Consulting & Collaboration](#technical-consulting--collaboration)
| [LinkedIn](https://www.linkedin.com/in/shriram-shastry-a6901542)

---

## Engineering Expertise

| Domain | Specialization |
|---|---|
| CPU Performance | SIMD, SSE, AVX2, FMA, vectorization |
| GPU Computing | CUDA, CUTLASS, GEMM, NVFP4, Blackwell |
| DSP Engineering | Fixed-point arithmetic, HiFi3, HiFi4, HiFi5 |
| Compiler Technology | LLVM, MLIR, ISPC, code generation |
| Numerical Computing | Mathematical libraries, approximation algorithms |
| Computer Arithmetic | IEEE 754, fixed-point, rounding, saturation |
| Signal Processing | Audio processing, trigonometry, DSP algorithms |
| Performance Analysis | Microbenchmarking, assembly analysis, throughput optimization |
| Numerical Validation | MPFR, ULP analysis, differential and exhaustive testing |
| Systems Engineering | C, C++, architecture-aware algorithm design |

---

## Selected Engineering Contributions

### NVIDIA CUTLASS — GPU Kernel Optimization

Developed support for 64-row tiles in SM120 grouped NVFP4
ping-pong GEMM kernels for NVIDIA Blackwell GPUs.

- Optimized A-scale data movement through shared memory.
- Retained TMA transfers for the remaining operands.
- Measured 5.27% lower median graph latency on an RTX 5070
  for a 16x2048x7168 workload with 32 groups.
- Measured 1.91% lower median graph latency for a
  16x7168x2048 workload.
- Validated output data and scales against reference results.

[View implementation and benchmarks](https://github.com/NVIDIA/cutlass/pull/4001)
— Under review

### LLVM — Mathematical Libraries and Compiler Engineering

Upstream contributions covering mathematical function optimization,
floating-point correctness, SIMD validation and compiler behavior.

- [Optimize exp2f and exp10f hot paths](https://github.com/llvm/llvm-project/pull/224178)
- [Accelerate log2f subnormal normalization](https://github.com/llvm/llvm-project/pull/223718)
- [Improve SIMD lane-wise validation](https://github.com/llvm/llvm-project/pull/241111)
- [Validate non-FMA exponential rounding corrections](https://github.com/llvm/llvm-project/pull/241112)
- [Preserve AArch64 SVE floating-point exceptions](https://github.com/llvm/llvm-project/pull/230112)
- [Implement MLIR double-precision round expansion](https://github.com/llvm/llvm-project/pull/230408)

All contributions listed above are merged upstream.

### Intel ISPC — SIMD Compiler and Mathematical Functions

Improved numerical correctness and consistency across uniform
and varying floating-point operations.

- [Correct reciprocal and reciprocal-square-root special cases](https://github.com/ispc/ispc/pull/3999)
- [Validate uniform and varying exponential results](https://github.com/ispc/ispc/pull/3996)

Both contributions are merged upstream.

### Sound Open Firmware — Fixed-Point Mathematics & DSP Optimization

Implemented and optimized numerical algorithms for embedded
digital signal processing and audio firmware.

Developed fixed-point mathematical functions and architecture-specific
implementations for resource-constrained execution environments.

**Mathematical Library Development**

- [CORDIC-based sine and cosine implementations](https://github.com/thesofproject/sof/commit/7de17445018f5452a90df970943e1799dc4c9c6f)
- [Natural and base-10 logarithmic functions](https://github.com/thesofproject/sof/commit/10b4c56ed94074b1108ea15f13690489c60bc9e6)
- [Power and base-2 logarithmic functions](https://github.com/thesofproject/sof/commit/16002080e028505c59db5be99fedac1423876bd5)
- [Lookup-table-based square root implementation](https://github.com/thesofproject/sof/commit/29fa4e1a9c949439f0b96ab367fb4e3211fd8784)
- [HiFi3, HiFi4 and HiFi5 exponential functions](https://github.com/thesofproject/sof/commit/31453ceca3ea2fd91938cd096fe5ce9127399327)

**DSP and Audio Performance Engineering**

- Fixed-point arithmetic and reciprocal-based division optimization.
- Vectorized saturation arithmetic for 8-, 16-, 24- and 32-bit formats.
- Audio crossover processing optimization.
- Dynamic range compression using fast exponential functions.
- Architecture-specific numerical kernel optimization.

[View SOF contributions](https://github.com/thesofproject/sof/commits?author=ShriramShastry)

### FreeBSD — System Mathematical Libraries

Proposed bit-level implementations for floating-point rounding
and C23 roundeven support in the FreeBSD mathematical library.

[View implementation](https://github.com/freebsd/freebsd-src/pull/2414)

### cuPIQP — GPU Numerical Optimization

Proposed a Warp-based implementation of scaled FP64 symmetric
rank-k updates (SYRK) for KKT matrix assembly in a GPU-based
quadratic programming solver.

[View implementation](https://github.com/PREDICT-EPFL/cupiqp/pull/20)

### Additional Open-Source Contributions

- [freedesktop.org — GitLab](https://gitlab.freedesktop.org/ShriramShastry)

---

## Current Engineering Work

### High-Performance SIMD Mathematical Libraries

Developing and validating vectorized mathematical functions
for LLVM libc.

- Architecture-independent SIMD algorithms
- Trigonometric, exponential and logarithmic function optimization
- Polynomial approximation and range reduction
- Scalar versus vector performance characterization
- SSE2, SSE4.1, SSE4.2, AVX2 and FMA evaluation
- MPFR-based numerical accuracy verification
- Exceptional input and floating-point boundary analysis
- Cross-architecture portability and regression validation

[Explore ongoing LLVM submissions](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Asriramshastry+mathvec)

---

## Engineering Services

I help engineering teams identify and resolve computational
bottlenecks in performance-critical software.

### Performance Optimization

- CPU, GPU and DSP performance engineering
- SIMD vectorization of existing scalar algorithms
- CUDA and CUTLASS kernel development
- AI and HPC computational kernel optimization
- Architecture-specific performance tuning
- Performance regression investigation

### Numerical Software Development

- High-performance mathematical library development
- Floating-point to fixed-point algorithm conversion
- Fixed-point and mixed-precision implementation
- Mathematical approximation and range reduction
- Numerical accuracy and precision analysis
- Embedded DSP algorithm implementation

### Compiler and Systems Engineering

- Compiler optimization and generated-code analysis
- LLVM and SIMD compiler development
- Hardware-aware algorithm design
- Technical feasibility studies and proof-of-concept development
- Independent technical reviews and performance audits
- Open-source development and upstream integration

---

## Engineering Philosophy

**Performance is measured. Correctness is demonstrated.**

Efficient software begins with understanding the mathematics,
the numerical representation and the underlying hardware.

My approach combines algorithmic analysis, architecture-aware
implementation, reproducible benchmarking and rigorous numerical
validation.

---

## Technical Consulting & Collaboration

From embedded fixed-point DSP algorithms to SIMD mathematical
libraries and GPU compute kernels, I work with engineering teams
to improve computational efficiency, numerical reliability
and hardware utilization.

For specialized engineering services, technical consulting,
performance optimization or collaborative development,
please get in touch.

**Email:** sriramshastry@gmail.com

---

[LLVM](https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3Asriramshastry)
| [Intel ISPC](https://github.com/ispc/ispc/pulls?q=is%3Apr+author%3Asriramshastry)
| [NVIDIA CUTLASS](https://github.com/NVIDIA/cutlass/pulls?q=is%3Apr+author%3Asriramshastry)
| [Sound Open Firmware](https://github.com/thesofproject/sof/commits?author=ShriramShastry)
| [freedesktop.org](https://gitlab.freedesktop.org/ShriramShastry)
