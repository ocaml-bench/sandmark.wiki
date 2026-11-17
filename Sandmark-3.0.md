**Sandmark 3.0** aims to evolve the existing [sandmark](https://github.com/ocaml-bench/sandmark) benchmarking system into a comprehensive, community-facing OCaml performance tracking system, covering the existing suite of sandmark benchmarks, extending sandmark to include macro benchmarks for realistic applications written in OCaml, and providing infrastructure for future benchmarking efforts. 

The motivation for this project is founded in the short comings with the previous version of Sandmark, raised in [The Saga of Multicore OCaml @ REBASE'25](https://www.youtube.com/watch?v=6VeJdUNhay4&list=PLyrlk8Xaylp6js0q_dWaG_6PuGrp76K8S&index=2&t=2s), and other improvements based on the experience working on Multicore OCaml. See [Sandmark 2.0](https://github.com/ocaml-bench/sandmark/wiki/Sandmark-2.0) for the previous roadmap.

**Contents**

* [Vision](#vision)
* [Goals](#goals)
* [Deliverables](#deliverables)
* [Roadmap](#roadmap)
    * ✅ [1. Project discovery](#step-1)
    * 🚧 [2. Benchmarking suites](#step-2)
    * 🚧 [3. Validating tools and runtime facilities](#step-3)
    * 🚧 [4. Local-first CI](#step-4)
    * 🚧 [5. Visualisations](#step-5)
    * 🚧 [6. Service and infrastructure](#step-6)
    * 🗺️ [7. Compiler throughput](#step-7)
    * 🗺️ [8. Future work](#step-8)
* [Status at a glance](#status-at-a-glance)

✅ done · 🚧 in progress · 🗺️ planned or not started

## Vision

A publicly accessible, continuously updated performance dashboard for the OCaml ecosystem, supporting:

 * Developers tracking the impact of compiler changes/PRs before merging
 * Release teams comparing major versions (e.g 5.x or OxCaml)
 * Studying runtime behaviour under different workloads
 * Building confidence in OCaml's performance trajectory

## Goals

- **Local-first, CI-ready:** the same tool works for a developer benchmarking locally and for automated CI runs. No separate setup is required to run benchmarks, only the machine running the benchmarks changes.
- **Application runtime performance:** focus on running OCaml applications and seeing their performance.
- **Re-runnable on current hardware:** benchmarks should build and run correctly on modern Linux distributions and hardware, without requiring old platform versions.
- **Pluggable and extensible:** new benchmarks, new compiler versions, new GC parameters, new profiling tools can all be added without restructuring the infrastructure.
- **Platform support:** Linux AMD64 and ARM64 as the primary CI targets. Other Linux architectures, FreeBSD and macOS to be supported as local targets.
- **Selected representative macro benchmarks:** Support a selection of realistic applications that fit into categories that the OCaml community cares about and exercise interesting runtime features.
- **Provide clear actionable results:** the benchmark results should be presented with a focus on highlighting interesting behaviour and results in a meaningful way that can be acted upon.

We also recognise certain things as non-goals or out of scope, for this work:

- **Historical platform fidelity:** we will not attempt to reproduce results on older Linux kernel versions or older hardware. Rather benchmarks should be re-runnable on newer platforms to re-create an equivalent baseline for comparison. This avoids the security and maintenance cost of preserving old environments, and the storage requirement for old benchmarking results.
- **Exhaustive macro benchmarking coverage:** The set of macro benchmarks is deliberately selective, covering categories of programs that are important to the OCaml community. For each category, a small number of representative well-maintained programs will be chosen. We aim to engage the support of individual project owners in maintaining these benchmarks.
- **Benchmarking non-OCaml code:** The benchmarks may call into C or other languages as part of the benchmark, but the subject under test is always the entire program.

## Deliverables

- **Suite of macro benchmarks (DaCapo style)**, covering realistic open source OCaml applications.
- **Runnable Micro Benchmarks**, set of micro benchmarks extracted from Sandmark that can be run locally or via the benchmark service.
- **Benchmarking Service:** Allows running benchmark suites on optimised hardware and gathering data from the benchmark runs.
- **Tooling:** Extend existing tooling based on runtime_events, perf, and USDT, to provide reliable benchmarking data.
- **Supporting Linux AMD64:** Covering the most popular deployment platform for OCaml.
- **Retire sandmark V1:** This system has reached EOL, is not actively used, and is consuming resources.
- **Local Orchestration tool:** For running benchmarks on developer machines and visualising results.

## Roadmap

1. <a id="step-1"></a>Project discovery, learning from previous edition of Sandmark and doing Proof-of-Concept work to understand the new requirements.
   1. <a id="step-1-1"></a>Build Proof-of-concept based on running-ng, a similar tool used in DaCapo Benchmark work

2. <a id="step-2"></a>Building benchmarking suites
   1. <a id="step-2-1"></a>Recovering the benchmarks that existed in sandmark and making them runnable
   2. <a id="step-2-2"></a>Defining and building an initial macro benchmarking suite covering the core requirements
   3. <a id="step-2-3"></a>Support OxCaml for macro benchmarking
   4. <a id="step-2-4"></a>Ongoing evaluation and build of the macro benchmarking suite to ensure it's fit for purpose

3. <a id="step-3"></a>Validating the tools and facilities in OCaml runtime we rely on. Initially we need reliable PMU data via perf or other means, and we need reliable runtime events based information about the runtime.
   1. <a id="step-3-1"></a>Validating OCaml runtime events implementation
   2. <a id="step-3-2"></a>Improving olly/runtime_events_tools to supply reliable metrics and support the target platforms
   3. <a id="step-3-3"></a>Maintaining OCaml runtime events implementation (responding to bug fixes and security issues)
   4. <a id="step-3-4"></a>Downstreaming OCaml runtime events improvements to OxCaml

4. <a id="step-4"></a>Building out local-first CI, support running the benchmarking orchestrator locally first on Linux
   1. <a id="step-4-1"></a>Extend support macOS/ARM64
   2. <a id="step-4-2"></a>Extend support FreeBSD/AMD64

5. <a id="step-5"></a>Visualisations
   1. <a id="step-5-1"></a>Understanding the requirements for visualisations and build POC for sharing (Python notebook and JavaScript)
   2. <a id="step-5-2"></a>Building initial version of visualisations
   3. <a id="step-5-3"></a>Ongoing evaluation and refinement of visualisations based on community feedback

6. <a id="step-6"></a>Building out the service and infrastructure for continuous benchmarking
   1. <a id="step-6-1"></a>Decommission existing sandmark.tarides.com infrastructure
   2. <a id="step-6-2"></a>Setup benchmark runners for repeatable benchmark runs (Linux AMD64)
   3. <a id="step-6-3"></a>Building continuous benchmarking service with GitHub and cli integration
   4. <a id="step-6-4"></a>Ongoing evaluation and application to OCaml/OxCaml compiler work
   5. <a id="step-6-5"></a>Support Linux ARM64 benchmark runners and identify suitable hardware

7. <a id="step-7"></a>Compiler throughput
   1. <a id="step-7-1"></a>Synchronising work for measuring compiler pass timings
   2. <a id="step-7-2"></a>Tooling for capturing make based OCaml compilation, with many short lived processes
   3. <a id="step-7-3"></a>Tooling for capturing dune based OxCaml compilation, with many short lived processes
   4. <a id="step-7-4"></a>Benchmarking suite specifically for measuring compilation performance of OCaml and OxCaml compilers
   5. <a id="step-7-5"></a>Further work, visualisations and metrics to be discussed with Jane Street engineers

8. <a id="step-8"></a>Future work
   1. <a id="step-8-1"></a>Extend to support Windows (not currently planned as it represents a large amount of work and many
      fundamental tools are not available).
   2. <a id="step-8-2"></a>Benchmarking memory-constrained systems and unikernels
   3. <a id="step-8-3"></a>GC parameter guidance derived from benchmark results
   4. <a id="step-8-4"></a>USDT probes in the OCaml runtime
   5. <a id="step-8-5"></a>Future tools and runtime events improvements

## Status at a glance

| Step                                                   | State         | What is left                                    |
|--------------------------------------------------------|---------------|-------------------------------------------------|
| [1](#step-1) Discovery                                 | Done, Q1 2026 |                                                 |
| [1.1](#step-1-1) Proof of concept on running-ng        | Done, Q1 2026 |                                                 |
| [2.1](#step-2-1) Recover Sandmark benchmarks           | Done, Q1 2026 | Maintenance only                                |
| [2.2](#step-2-2) Initial macro suite                   | Done, Q3 2026 |                                                 |
| [2.3](#step-2-3) OxCaml support for macro benchmarks   | Done, Q4 2026 | Maintenance, weekly OxCaml pin bump             |
| [2.4](#step-2-4) Ongoing evaluation                    | Active        | Evaluating new benchmarks e.g compaction, multi-domain |
| [3](#step-3) Reliable PMU data                         | Done, Q3 2026 |                                                 |
| [3.1](#step-3-1) Validate runtime events               | Active        | Initial target accurate metrics                 |
| [3.2](#step-3-2) Improve olly                          | Active        | Working towards 0.5.5 release                   |
| [3.3](#step-3-3) Maintain runtime events               | Ongoing       |                                                 |
| [3.4](#step-3-4) Downstream to OxCaml                  | Not started   |                                                 |
| [4](#step-4) Local-first on Linux                      | Done, Q2 2026 | Maintenance only                                |
| [4.1](#step-4-1) macOS                                 | In progress   | mperf counter backend (running-ng#59)           |
| [4.2](#step-4-2) FreeBSD                               | Done, Q3 2026 |                                                 |
| [5.1](#step-5-1) Visualisation requirements and POC    | Done, Q3 2026 |                                                 |
| [5.2](#step-5-2) Initial visualisations                | Not started   |                                                 |
| [5.3](#step-5-3) Evaluation and refinement             | Not started   |                                                 |
| [6.1](#step-6-1) Decommission sandmark.tarides.com     | In progress   | Repurpose its machines as benchmark runners     |
| [6.2](#step-6-2) Repeatable runners                    | Not started   |                                                 |
| [6.3](#step-6-3) Service with GitHub and CLI           | Not started   |                                                 |
| [6.4](#step-6-4) Evaluation and compiler work          | Ongoing       | Initial results shared on PRs and meetings      |
| [6.5](#step-6-5) Linux ARM64 runners                   | Ongoing       | Identify suitable hardware                      |
| [7.1](#step-7-1) Synchronise pass timings work         | Design only   | OxCaml prototype, then the OCaml port           |
| [7.2](#step-7-2) Capture make-based OCaml builds       | Proposed      | Tooling not started                             |
| [7.3](#step-7-3) Capture dune-based OxCaml builds      | Proposed      | Tooling not started                             |
| [7.4](#step-7-4) Compiler performance suite            | Not started   |                                                 |
| [7.5](#step-7-5) Further work, visualisations, metrics | Not started   |                                                 |
| [8.1](#step-8-1) Windows                               | Not planned   |                                                 |
| [8.2](#step-8-2) Memory-constrained and unikernels     | Future work   |                                                 |
| [8.3](#step-8-3) GC parameter guidance                 | Future work   |                                                 |
| [8.4](#step-8-4) USDT probes in the runtime            | Future work   |                                                 |
| [8.5](#step-8-5) Future tools and runtime events       | Future work   |                                                 |
