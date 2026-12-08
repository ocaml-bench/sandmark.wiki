**Contents**

* ✅ [1. Project discovery](#1-project-discovery)
* 🚧 [2. Benchmarking suites](#2-benchmarking-suites)
    * ✅ [2.1 Recovering Sandmark benchmarks](#21-recovering-sandmark-benchmarks)
    * ✅ [2.2 Initial macro suite](#22-initial-macro-suite)
    * ✅ [2.3 Support OxCaml for macro benchmarking](#23-support-oxcaml-for-macro-benchmarking)
    * 🚧 [2.4 Ongoing evaluation](#24-ongoing-evaluation)
* 🚧 [3. Validating tools and runtime facilities](#3-validating-tools-and-runtime-facilities)
    * 🚧 [3.1 Validating the runtime events implementation](#31-validating-the-runtime-events-implementation)
    * 🚧 [3.2 Improving olly](#32-improving-olly)
    * 🚧 [3.3 Maintaining runtime events](#33-maintaining-runtime-events)
    * 🚧 [3.4 Downstreaming to OxCaml](#34-downstreaming-to-oxcaml)
* 🚧 [4. Local-first CI](#4-local-first-ci)
* 🚧 [5. Visualisations](#5-visualisations)
    * ✅ [5.1 Requirements and POC for sharing](#51-requirements-and-poc-for-sharing)
    * 🚧 [5.2 Initial version of visualisations](#52-initial-version-of-visualisations)
    * 🗺️ [5.3 Evaluation and refinement](#53-evaluation-and-refinement)
* 🚧 [6. Service and infrastructure](#6-service-and-infrastructure)
    * ✅ [6.1 Decommission sandmark.tarides.com](#61-decommission-sandmarktaridescom)
    * 🚧 [6.2 Repeatable runners (Linux AMD64)](#62-repeatable-runners-linux-amd64)
    * 🚧 [6.3 Continuous service with GitHub and CLI integration](#63-continuous-service-with-github-and-cli-integration)
    * 🚧 [6.4 Ongoing evaluation and application to compiler work](#64-ongoing-evaluation-and-application-to-compiler-work)
    * 🗺️ [6.5 Linux ARM64 runners and hardware](#65-linux-arm64-runners-and-hardware)
* 🗺️ [7. Compiler throughput](#7-compiler-throughput)
    * 🗺️ [7.1 Synchronising compiler pass timings work](#71-synchronising-compiler-pass-timings-work)
    * 🗺️ [7.2 Tooling for make-based OCaml builds](#72-tooling-for-make-based-ocaml-builds)
    * 🗺️ [7.3 Tooling for dune-based OxCaml builds](#73-tooling-for-dune-based-oxcaml-builds)
    * 🗺️ [7.4 Compiler performance suite](#74-compiler-performance-suite)
    * 🗺️ [7.5 Further work, visualisations and metrics](#75-further-work-visualisations-and-metrics)
* 🗺️ [8. Future work](#8-future-work)

✅ done · 🚧 in progress · 🗺️ planned or not started

| Step                                      | State         |
|-------------------------------------------|---------------|
| 1 Discovery                               | Done, Q1 2026 |
| 1.1 Proof of concept on running-ng        | Done, Q1 2026 |
| 2.1 Recover Sandmark benchmarks           | Done, Q1 2026 |
| 2.2 Initial macro suite                   | Done, Q3 2026 |
| 2.3 OxCaml support for macro benchmarks   | Done, Q4 2026 |
| 2.4 Ongoing evaluation                    | Active        |
| 3 Reliable PMU data                       | Done, Q3 2026 |
| 3.1 Validate runtime events               | Active        |
| 3.2 Improve olly                          | Active        |
| 3.3 Maintain runtime events               | Active        |
| 3.4 Downstream to OxCaml                  | Active        |
| 4 Local-first on Linux                    | Done, Q2 2026 |
| 4.1 Local-first on macOS                  | Active        |
| 4.2 Local-first on FreeBSD                | Done, Q3 2026 |
| 5.1 Visualisation requirements and POC    | Done, Q3 2026 |
| 5.2 Initial visualisations                | Active        |
| 5.3 Evaluation and refinement             | Not Started   |
| 6.1 Decommission sandmark.tarides.com     | Done, Q4 2026 |
| 6.2 Repeatable runners                    | Active        |
| 6.3 Service with GitHub and CLI           | Active        |
| 6.4 Evaluation and compiler work          | Active        |
| 6.5 Linux ARM64 runners                   | Not Started   |
| 7.1 Synchronise pass timings work         | Not Started   |
| 7.2 Capture make-based OCaml builds       | Not Started   |
| 7.3 Capture dune-based OxCaml builds      | Not Started   |
| 7.4 Compiler performance suite            | Not Started   |
| 7.5 Further work, visualisations, metrics | Not Started   |
| 8.1 Windows                               | Future Work   |
| 8.2 Memory-constrained and unikernels     | Future Work   |
| 8.3 GC parameter guidance                 | Future Work   |
| 8.4 USDT probes in the runtime            | Future Work   |
| 8.5 Future tools and runtime events       | Future Work   |

## 1. Project discovery

**Summary:** done in Q1 2026. Discovery set the direction for Sandmark 3.0. Community feedback was that Sandmark's micro benchmarks did not reflect what users experience, so the project moved to DaCapo-style macro benchmarks built from real OCaml applications. Conversations with Jane Street, the ANU MMTK group and earlier Sandmark contributors set the requirements: representative workloads, a local mode that behaves the same as CI, OxCaml support, and Linux ARM64 as a target. By March 2026 a proof of concept built on running-ng had run a first matrix across five compilers. The approach and early results were presented at the OCaml Workshop 2026 ([abstract](https://lambdafoo.com/talks/ocaml-workshop-2026-benchmarking/abstract.pdf), [slides](https://lambdafoo.com/talks/ocaml-workshop-2026-benchmarking/slides.pdf)).

**Requirements and prior art.** The project grew out of discussions with Jane Street at ICFP 2025, and from the shortcomings of the previous Sandmark raised in [The Saga of Multicore OCaml @ REBASE'25](https://www.youtube.com/watch?v=6VeJdUNhay4&list=PLyrlk8Xaylp6js0q_dWaG_6PuGrp76K8S&index=2&t=2s). In late 2025, talks with the ANU MMTK group and Zixian Cai covered eBPF, bpftime, DaCapo and Perfetto, and in March 2026 a meeting with Steve Blackburn covered synthetic load generation and representative workloads. A retrospective with earlier Sandmark contributors the same month discussed representative workloads, DaCapo-style benchmarks, OxCaml and a monorepo build approach. The clearest message was that Sandmark's micro benchmarks did not reflect what users experience, which drove the move to DaCapo-style macro benchmarks. These conversations also made a local mode and Linux ARM64 requirements.

**Proof of concept (step 1.1).** We adapted [running-ng](https://github.com/ocaml-bench/running-ng), the runner from the MMTk and DaCapo work, to build and run multiple OCaml runtimes, including OxCaml, with perf counters. We rewrote orun to emit JSON and support multiple collectors, and started mperf to read hardware counters on macOS. We settled on a three-layer metric model: user-visible, runtime/GC and hardware. By March 2026 the prototype had run a first matrix across OCaml 4.14.3, 5.1.0, 5.4.1, trunk and OxCaml trunk.

**Outputs.** The plan is now the [Sandmark 3.0](Sandmark-3.0) wiki page. The approach was presented internally in May 2026, then at the [OCaml Workshop 2026](https://ocaml.org/ocaml-workshop-2026/schedule) on 24 August 2026 as "Towards a Benchmarking Service for OCaml" by Luis Eduardo de Souza Amorim and Tim McGilchrist ([abstract](https://lambdafoo.com/talks/ocaml-workshop-2026-benchmarking/abstract.pdf), [slides](https://lambdafoo.com/talks/ocaml-workshop-2026-benchmarking/slides.pdf)).

## 2. Benchmarking suites

### 2.1 Recovering Sandmark benchmarks

**Summary:** done in Q1 2026 and maintained since. Sandmark's micro benchmarks now live in a standalone repository, [micro-benches](https://github.com/ocaml-bench/micro-benches). Each benchmark builds against any opam switch, so the suite runs against OCaml releases, trunk and development branches without Sandmark's custom compiler setup. By March 2026 every non-macro Sandmark benchmark had been ported, or documented as to why it could not be, and open Sandmark PRs had been triaged.

Since then the suite has gained CI that runs every benchmark, and five benchmarks that had never actually run were fixed ([#5](https://github.com/ocaml-bench/micro-benches/issues/5)). Inputs were resized so every program runs for at least a second, long enough for olly and perf to collect useful data ([#18](https://github.com/ocaml-bench/micro-benches/issues/18), [#19](https://github.com/ocaml-bench/micro-benches/issues/19), [running-ng#51](https://github.com/ocaml-bench/running-ng/issues/51)). Parallel benchmarks were given per-benchmark domain counts so they really run in parallel ([#6](https://github.com/ocaml-bench/micro-benches/issues/6), [running-ng#18](https://github.com/ocaml-bench/running-ng/issues/18)). Four programs that depend on external libraries moved to macro-benches, so their library versions stay pinned ([running-ng#14](https://github.com/ocaml-bench/running-ng/issues/14)). In October 2026 the repository was renamed micro-benches and the Sandmark backlog was closed or transferred. Work is now tracked on the public [Benchmarking board](https://github.com/orgs/ocaml-bench/projects/2/views/4). Hashcons and ephemeron benchmarks are proposed in [#4](https://github.com/ocaml-bench/micro-benches/issues/4).

### 2.2 Initial macro suite

**Summary:** done in Q3 2026. Sandmark's micro benchmarks were useful for stress-testing the runtime while parallelism was retrofitted into the GC. They did not represent what users experience, though: after OCaml 5.0, users such as Jane Street, Frama-C and Rocq reported regressions the suite had not caught. Following DaCapo, [macro-benches](https://github.com/ocaml-bench/macro-benches) collects real OCaml applications that each run for 5 to 25 seconds. Benchmarks are chosen by category. For each kind of program that matters to the OCaml community (compilers, provers, static analysers and so on), we pick a small number of well-maintained, representative programs that together cover the runtime features we care about. Every dependency is vendored with opam-monorepo, so every compiler builds identical source.

The suite started in April 2026. Between then and August it gained menhir, cpdf, alt-ergo, ocamlc, liquidsoap, js_of_ocaml, Frama-C and Goblint. It also gained Infer, the only multi-domain benchmark ([#7](https://github.com/ocaml-bench/macro-benches/issues/7)), which needed upstream fixes in facebook/infer ([#2054](https://github.com/facebook/infer/pull/2054), [#2056](https://github.com/facebook/infer/pull/2056), [#2061](https://github.com/facebook/infer/pull/2061), [#2062](https://github.com/facebook/infer/pull/2062), [#2092](https://github.com/facebook/infer/pull/2092)) by @ngorogiannis. In August 2026 each tool gained small, default and large inputs that reach different GC regimes ([#15](https://github.com/ocaml-bench/macro-benches/issues/15)). CI was added in the same month, and the first pre-releases of [macro-benches](https://github.com/ocaml-bench/macro-benches/releases/tag/v0.0.1) and [running-ng](https://github.com/udesou/running-ng/releases/tag/v0.0.1) were tagged. In September and October benchmarks became selectable by the runtime features they exercise ([#32](https://github.com/ocaml-bench/macro-benches/issues/32)). ppx output is now expanded once, so every compiler, trunk included, builds without ppxlib ([#34](https://github.com/ocaml-bench/macro-benches/issues/34)). That removes the kind of dependency-build failure that hurt Sandmark. The suite now has 21 active tools and 94 programs.

### 2.3 Support OxCaml for macro benchmarking
**Summary:** done in Q4 2026. Since October 2026 every macro-benches program builds and runs with OxCaml. OxCaml does not compile all stock OCaml, so the suite carries a set of patches ([#35](https://github.com/ocaml-bench/macro-benches/issues/35), [#38](https://github.com/ocaml-bench/macro-benches/issues/38)). Most are small source changes that behave identically on stock OCaml, and each kind of incompatibility has a minimal reproducer ([#57](https://github.com/ocaml-bench/macro-benches/issues/57)). CI builds against a pinned, known-good OxCaml commit. A weekly job checks whether the suite still builds with the latest OxCaml, and the pin is moved forward when it does, so keeping up is regular maintenance rather than a one-off. Running against OxCaml has already found an `alt_ergo_chain` regression ([#69](https://github.com/ocaml-bench/macro-benches/issues/69)) and an `ocamlc` compile-time cost that feeds into step 7.4 ([#36](https://github.com/ocaml-bench/macro-benches/issues/36)).

### 2.4 Ongoing evaluation

**Summary:** active. Long runs on dedicated machines exposed measurement problems that are now fixed:
- timeouts that dropped 268 of 760 invocations on [obelisk](https://lambdafoo.com/pages/server-room.html) (Intel Xeon E5-2667 v2, 64 GB, x86_64) ([running-ng#17](https://github.com/ocaml-bench/running-ng/issues/17));
- Infer logging about 23GB inside the measured region, and failed Goblint runs counted as completed ([#23](https://github.com/ocaml-bench/macro-benches/issues/23));
- Infer's domains sharing cores ([#24](https://github.com/ocaml-bench/macro-benches/issues/24));
- OpenBLAS starting about 32 threads under a single-core pin ([#33](https://github.com/ocaml-bench/macro-benches/issues/33));
- a stuck Infer worker holding its default input at 125s, now 19.4s ([#60](https://github.com/ocaml-bench/macro-benches/issues/60));
- runtime events rings too small for some benchmarks ([running-ng#50](https://github.com/ocaml-bench/running-ng/issues/50), [running-ng#53](https://github.com/ocaml-bench/running-ng/issues/53)).

Coverage gaps remain. The workshop paper named multi-domain, ephemerons, compaction and unikernels as gaps. Merlin is disabled by an upstream race in its domains typer, with a single-domain version proposed ([#16](https://github.com/ocaml-bench/macro-benches/issues/16)), and lavyek is disabled because its source is private. Candidates are ocaml.org ([#62](https://github.com/ocaml-bench/macro-benches/issues/62), [micro-benches#21](https://github.com/ocaml-bench/micro-benches/issues/21)), `@ocaml-index` ([#51](https://github.com/ocaml-bench/macro-benches/issues/51)), solver-service ([#14](https://github.com/ocaml-bench/macro-benches/issues/14)), odoc ([#45](https://github.com/ocaml-bench/macro-benches/issues/45)) and Tezos ([#46](https://github.com/ocaml-bench/macro-benches/issues/46)). Related work includes a follow-up on the Frama-C regression ([#44](https://github.com/ocaml-bench/macro-benches/issues/44)) and per-benchmark GC parameters ([#67](https://github.com/ocaml-bench/macro-benches/issues/67)). We also want to measure the suite's diversity with DaCapo-style principal component analysis. Longer term, we'd like each benchmark to be maintained by its own project's developers. For now we collect and maintain them ourselves.

## 3. Validating tools and runtime facilities

**Summary:** reliable PMU data was done in Q3 2026, using `perf stat` on Linux, `pmcstat` on FreeBSD and mperf on macOS. mperf was built for this project as a simplified equivalent of Instruments that only collects PMU data. Work on runtime events (3.1 to 3.3) is ongoing, and the upstream fixes have been ported to OxCaml and are in review (3.4).

### 3.1 Validating the runtime events implementation

**Summary:** ongoing. running-ng relies on runtime events for GC and runtime metrics, so we have been checking that what the OCaml runtime reports is accurate. This has taken longer than expected. Validation turned up bugs and missing functionality that had to be fixed upstream before the numbers could be trusted. That cost extra engineering time, but the result is a more robust runtime events implementation, and we're confident it was the right decision. Open issues are tracked on the [olly issue tracker](https://github.com/tarides/runtime_events_tools/issues).

Most of the fixes were merged in September 2026. For stream correctness, the runtime no longer produces a corrupt stream from the order it reads the ring's head and tail ([ocaml#15016](https://github.com/ocaml/ocaml/issues/15016), which also closed the custom-events issue [ocaml#14151](https://github.com/ocaml/ocaml/issues/14151)), and lost words are no longer truncated ([ocaml#15010](https://github.com/ocaml/ocaml/issues/15010)). Several counters were corrected: promoted words ([ocaml#14189](https://github.com/ocaml/ocaml/issues/14189), August 2025), `minor_allocated_bytes` ([ocaml#14969](https://github.com/ocaml/ocaml/issues/14969)), `EV_MINOR_EPHE_CLEAN` ([ocaml#14966](https://github.com/ocaml/ocaml/issues/14966)) and allocation stats on domain termination ([ocaml#15092](https://github.com/ocaml/ocaml/issues/15092), by @edwintorok). New events cover direct major allocations and GC ramp-up ([ocaml#15001](https://github.com/ocaml/ocaml/issues/15001)) and process creation, `EV_PROCESS_CREATE` ([ocaml#15049](https://github.com/ocaml/ocaml/issues/15049), November 2026). The documentation was updated in [ocaml#15039](https://github.com/ocaml/ocaml/issues/15039). Allocation accounting is still open: [ocaml#15068](https://github.com/ocaml/ocaml/issues/15068) replaces [ocaml#14522](https://github.com/ocaml/ocaml/issues/14522), which was closed unmerged in September 2026.

### 3.2 Improving olly

**Summary:** active. olly, from [runtime_events_tools](https://github.com/tarides/runtime_events_tools), turns runtime events into the metrics running-ng records. Releases now follow a plan: a bug-fix release, 0.5.5 ([olly#108](https://github.com/tarides/runtime_events_tools/issues/108)), then a feature release, 0.6.0 ([olly#174](https://github.com/tarides/runtime_events_tools/issues/174)), possibly followed by further feature releases. The latest release is 0.5.4 (April 2026).

**Reliability.** Fixes cover long pauses ([olly#93](https://github.com/tarides/runtime_events_tools/issues/93)), end-of-run lost-event reporting ([olly#96](https://github.com/tarides/runtime_events_tools/issues/96), [olly#106](https://github.com/tarides/runtime_events_tools/issues/106)), a child start-up race ([olly#109](https://github.com/tarides/runtime_events_tools/issues/109)), lost words and forced-major accuracy ([olly#126](https://github.com/tarides/runtime_events_tools/issues/126), [olly#127](https://github.com/tarides/runtime_events_tools/issues/127)), exit codes ([olly#128](https://github.com/tarides/runtime_events_tools/issues/128)), approximating events missing from the ring ([olly#144](https://github.com/tarides/runtime_events_tools/issues/144)) and `STW_HANDLER`/`EV_MINOR` handling ([olly#145](https://github.com/tarides/runtime_events_tools/issues/145)). The olly bug reported in the workshop paper ([olly#92](https://github.com/tarides/runtime_events_tools/issues/92)) and the related corrupt statistics ([olly#103](https://github.com/tarides/runtime_events_tools/issues/103)) were closed in November 2026.

**Metrics and output.** olly now reports maxRSS ([olly#85](https://github.com/tarides/runtime_events_tools/issues/85)), the word-sized gc-stats from OCaml 5.5 ([olly#90](https://github.com/tarides/runtime_events_tools/issues/90)) and per-domain tracks ([olly#130](https://github.com/tarides/runtime_events_tools/issues/130)). Its JSON output is now always valid ([olly#140](https://github.com/tarides/runtime_events_tools/issues/140), [olly#141](https://github.com/tarides/runtime_events_tools/issues/141)), `--emit-counters` is documented ([olly#123](https://github.com/tarides/runtime_events_tools/issues/123)), and the alive poller no longer sits on the hot path ([olly#100](https://github.com/tarides/runtime_events_tools/issues/100)).

**Target platforms.** Windows test failures were fixed ([olly#135](https://github.com/tarides/runtime_events_tools/issues/135), [olly#155](https://github.com/tarides/runtime_events_tools/issues/155)) and [olly#70](https://github.com/tarides/runtime_events_tools/issues/70) was closed in October 2026, with hdr_histogram 0.0.5 and 0.0.6 released along the way. FreeBSD CI ([olly#159](https://github.com/tarides/runtime_events_tools/issues/159)) and excluding the ring from maxRSS on FreeBSD and Windows ([olly#158](https://github.com/tarides/runtime_events_tools/issues/158), [olly#154](https://github.com/tarides/runtime_events_tools/issues/154)) are open, tracked in [olly#104](https://github.com/tarides/runtime_events_tools/issues/104). RISC-V CI still fails with "corrupt stream" ([olly#99](https://github.com/tarides/runtime_events_tools/issues/99)). OxCaml support is in draft ([olly#161](https://github.com/tarides/runtime_events_tools/issues/161)). Since October 2026 running-ng builds olly for each runtime, because an olly built with stock OCaml misreads OxCaml's counters.

**Open work.** Performance work includes a callback rewrite ([olly#89](https://github.com/tarides/runtime_events_tools/issues/89)) and a C recorder ([olly#105](https://github.com/tarides/runtime_events_tools/issues/105)), both in draft. New metrics include fragmentation ([olly#146](https://github.com/tarides/runtime_events_tools/issues/146), [olly#94](https://github.com/tarides/runtime_events_tools/issues/94)), why collections happened ([olly#122](https://github.com/tarides/runtime_events_tools/issues/122)) and more accurate GC overhead ([olly#35](https://github.com/tarides/runtime_events_tools/issues/35)). The output contract needs JSON versioning ([olly#120](https://github.com/tarides/runtime_events_tools/issues/120)) and `--version` ([olly#119](https://github.com/tarides/runtime_events_tools/issues/119)). Traces need lifecycle events ([olly#124](https://github.com/tarides/runtime_events_tools/issues/124)) and a fix for unterminated Fuchsia traces ([olly#20](https://github.com/tarides/runtime_events_tools/issues/20)). olly should be documented in the OCaml manual ([olly#101](https://github.com/tarides/runtime_events_tools/issues/101)), and its event counters should agree with `Gc` stats ([olly#148](https://github.com/tarides/runtime_events_tools/issues/148)).

### 3.3 Maintaining runtime events

**Summary:** ongoing. Alongside validation, we maintain the runtime events implementation in the OCaml runtime as part of our regular OCaml compiler maintenance work. Runtime subsystem meetings are archived in [subsystem-meetings](https://github.com/ocaml/subsystem-meetings/tree/main/runtime_system).

**Producer robustness.** Fixes cover a `write_to_ring` hang ([ocaml#15076](https://github.com/ocaml/ocaml/issues/15076), building on [ocaml#14834](https://github.com/ocaml/ocaml/issues/14834)), unbounded custom-event encoder lengths ([ocaml#15077](https://github.com/ocaml/ocaml/issues/15077), fixing @edwintorok's [ocaml#15074](https://github.com/ocaml/ocaml/issues/15074)), ring file size overflow ([ocaml#15000](https://github.com/ocaml/ocaml/issues/15000), August 2026) and ring path length and `wchar_t` sizing ([ocaml#15181](https://github.com/ocaml/ocaml/issues/15181)), all merged by October 2026. A fix for decoder exceptions escaping `read_poll` ([ocaml#15075](https://github.com/ocaml/ocaml/issues/15075)) has been reviewed.

**Security.** The rise of LLM-based security scanning services has meant more time reviewing and implementing security fixes than we planned for at the start of the project. That has been costly in engineering time, but the result is a more robust runtime events implementation.

**Open work.** Runtime events tests on Windows ([ocaml#15191](https://github.com/ocaml/ocaml/issues/15191)), a new runtime events test ([ocaml#13826](https://github.com/ocaml/ocaml/issues/13826)), shutdown and cleanup ([ocaml#14470](https://github.com/ocaml/ocaml/issues/14470), [ocaml#13011](https://github.com/ocaml/ocaml/issues/13011)) and excessive full-major events ([ocaml#15024](https://github.com/ocaml/ocaml/issues/15024)).

### 3.4 Downstreaming to OxCaml

**Summary:** in progress. In November 2026 we compared each upstream runtime events PR with OxCaml `main` and found thirteen that need an equivalent in OxCaml. Each one has been ported, and they were submitted together in December 2026 as [oxcaml#8465](https://github.com/oxcaml/oxcaml/pull/8465), which is now in review. The ported PRs are:

- [ocaml#14189](https://github.com/ocaml/ocaml/issues/14189): Report `EV_C_MINOR_PROMOTED` as words
- [ocaml#14969](https://github.com/ocaml/ocaml/issues/14969): Fix `minor_allocated_bytes` conversion
- [ocaml#15000](https://github.com/ocaml/ocaml/issues/15000): Ring buffer file size as `size_t`
- [ocaml#15001](https://github.com/ocaml/ocaml/issues/15001): Direct major allocation and GC ramp-up events
- [ocaml#15010](https://github.com/ocaml/ocaml/issues/15010): Lost words truncation
- [ocaml#15016](https://github.com/ocaml/ocaml/issues/15016): Corrupt stream
- [ocaml#15039](https://github.com/ocaml/ocaml/issues/15039): Runtime events documentation
- [ocaml#15049](https://github.com/ocaml/ocaml/issues/15049): `EV_PROCESS_CREATE`
- [ocaml#15075](https://github.com/ocaml/ocaml/issues/15075): Decoder exceptions escaping `read_poll`
- [ocaml#15076](https://github.com/ocaml/ocaml/issues/15076): `write_to_ring` hang
- [ocaml#15077](https://github.com/ocaml/ocaml/issues/15077): Bound custom event encoder length
- [ocaml#15092](https://github.com/ocaml/ocaml/issues/15092): Keep alloc stats on domain termination
- [ocaml#15181](https://github.com/ocaml/ocaml/issues/15181): Ring path buffer sizing

## 4. Local-first CI

- **Linux/AMD64:** delivered. running-ng builds compilers and benchmarks from a YAML definition and emits structured JSON.
- **macOS/ARM64 (step 4.1):** in progress. Benchmarks and CI run, but hardware counters are pending ([running-ng#59](https://github.com/ocaml-bench/running-ng/issues/59)) and various [mperf](https://github.com/tmcgilchrist/mperf/pulls) PRs.
- **FreeBSD/AMD64 (step 4.2):** delivered ([running-ng#21](https://github.com/ocaml-bench/running-ng/issues/21), [macro-benches#28](https://github.com/ocaml-bench/macro-benches/issues/28)).

## 5. Visualisations

### 5.1 Requirements and POC for sharing

**Summary:** done in Q3 2026. The workshop paper frames the requirements as three questions, each answered by a prototype notebook. Notebook A asks whether a compiler change regressed or improved the benchmarks. Notebook B asks what the runtime is actually doing. Notebook C asks whether there are better GC parameters for a workload, whether defaults should change, and how parameter sweeps alter version comparisons.

**Requirements.** In March 2026 we tried heatmaps and Pareto curves, and discussed what sandmark.tarides.com had offered. Between April and May we built Python notebooks ([running-ng/notebooks](https://github.com/ocaml-bench/running-ng/tree/adding-ocaml-support/notebooks)) and reviewed them for gaps. Notebook A uses tornado plots of instructions, wall time and max RSS. Notebook B shows absolute wall time, max RSS, GC overhead and latency. Notebook C runs GC parameter sweeps. Executed examples are in [macro-benches/results/latest](https://github.com/ocaml-bench/macro-benches/tree/master/results/latest).

**Sharing.** In July 2026 we evaluated Observable Framework and built [ocaml-bench-dashboard](https://github.com/udesou/ocaml-bench-dashboard) with it. We defined a contract between the runner, an OCaml ingestor and the website, with validation at each boundary, added a GC pacing graph, and shared the dashboard as a Docker image. In August a [webview](https://udesou.info/ocaml-bench-results/) began tracking service runs, and in September it published an [ARM64 and obelisk run](https://udesou.info/ocaml-bench-results/dashboards/run-20260913-001/). Written results are collected in [macro-benches/results](https://github.com/ocaml-bench/macro-benches/tree/master/results) and [notes](https://github.com/ocaml-bench/notes).

**Why parameter sweeps belong in the view.** `liq_parse_typecheck` showed a 5.9% regression between 5.4.1 and 5.5.0-beta1 at default parameters, but about a 34% improvement at `(s,o) = (262144,40)`. A comparison at default parameters alone can give the wrong answer.

### 5.2 Initial version of visualisations

**Summary:** in progress. A per-run dashboard built from the data contract is already published through the webview, and runs can be selected by input size and parameter sweep (`/bench tag=` and `sweep=`). The notebooks remain the fuller tool for sweeps and regressions. The initial version is done when the webview answers the three notebook questions, so a PR author gets a clear, actionable result without opening a notebook. Deciding what counts as a regression in a PR report is still open (see [Service Design](Sandmark-3.0-Service-Design)).

### 5.3 Evaluation and refinement

**Summary:** not started. Community feedback on the visualisations will come once the initial version (5.2) is shared more widely, for example through a Discuss post.

## 6. Service and infrastructure

### 6.1 Decommission sandmark.tarides.com

**Summary:** done. The old sandmark.tarides.com site has been removed. In October 2026 the open issues on `sandmark` and `sandmark-nightly` were closed or transferred, so the new work no longer depends on that backlog, and navajo was removed from the benchmarking machines ([ocaml/infrastructure#193](https://github.com/ocaml/infrastructure/pull/193)). Some of the old machines are being reused as benchmark runners (6.2).

### 6.2 Repeatable runners (Linux AMD64)

**Summary:** in progress. A test environment is being set up on [monolith](https://lambdafoo.com/pages/server-room.html) (AMD Ryzen 9 9950X, Zen 5, 64 GB, x86_64) and obelisk (Intel Xeon E5-2667 v2). We are investigating how to tune these machines for benchmarking, based on our [profiling notes](https://github.com/ocaml-bench/notes/blob/master/profiling_notes.md), updated for the latest Linux distributions.

The performance-tuned option was enabled on obelisk in September 2026. In October monolith was set to a fixed 4.8GHz in place of `isolcpus`, so it can switch between benchmarking and compiling. Both machines were upgraded to Ubuntu 26.04 and checked at the end of October. running-ng supports this with CPU pinning ([running-ng#21](https://github.com/ocaml-bench/running-ng/issues/21)), warnings about the CPU governor and tuning, and per-benchmark timeouts for slower machines ([running-ng#17](https://github.com/ocaml-bench/running-ng/issues/17)). Checking CPU frequency during runs is still open ([macro-benches#1](https://github.com/ocaml-bench/macro-benches/issues/1)). running-ng leaves noise reduction to the machine, so the tuning standard will live with the infrastructure.

The [service design](Sandmark-3.0-Service-Design) isolates the bench machine: a `bench-agent` on it polls the server for work, rather than the server connecting in. The agent is built, but enforcing its cache is still pending. The rule for flagging PR regressions waits on a noise-floor measurement from these machines.

### 6.3 Continuous service with GitHub and CLI integration

**Summary:** in progress. We are working on the service design document, now the [Sandmark 3.0 Service Design](Sandmark-3.0-Service-Design) wiki page. It covers the split between requests, runs and executions, and expresses the service's APIs as OCaml types. A prototype already runs alongside the design.

**Prototype.** In August 2026 the prototype turned a `/bench` PR comment into a validated run spec, with compilers pinned to commits, a merge-base baseline, and a cost estimate and cap. The first end-to-end run followed that month, and the first real run on obelisk in September ([run-20260907-001](https://udesou.info/ocaml-bench-results/run.html#run-20260907-001)). In October build and run failures started being reported rather than counted as passed ([running-ng#42](https://github.com/ocaml-bench/running-ng/issues/42), [running-ng#47](https://github.com/ocaml-bench/running-ng/issues/47)). [ocaml-bench-service](https://github.com/udesou/ocaml-bench-service) now has `bench-serve`, `bench-agent`, a PR comment bot and `bench-cli`, and the Request API questions are decided.

**Remaining**
1. **Run on ocaml/ocaml.** So far it has only run on the playground PR [udesou/ocaml#1](https://github.com/udesou/ocaml/issues/1).
2. **Hosting.** Moving from a personal domain to Tarides infrastructure is an open question. The webview is currently on `udesou.info`, and the store is a GitHub Pages proof of concept.
3. **Move into Sandmark.** The deployed system will be called Sandmark. `ocaml-bench-service` and `ocaml-bench-dashboard` are temporary proof-of-concept work, and their code will move into the sandmark repository.
4. **Run reuse and progress reporting.** Run keys and the running-ng progress plugin are still pending.
5. **Security for the bench machine.** Restricting its outbound network access is an open question.
6. **OxCaml runtimes.** running-ng builds them through [opam-compiler#42](https://github.com/ocaml-opam/opam-compiler/issues/42), which is unmerged. OxCaml main no longer bootstraps the pinned dune, so dune pinning now rests on [running-ng#61](https://github.com/ocaml-bench/running-ng/issues/61) ([running-ng#56](https://github.com/ocaml-bench/running-ng/issues/56) was superseded).

### 6.4 Ongoing evaluation and application to compiler work

**Summary:** ongoing. This is the strongest evidence that the project is useful. The suite has been used to evaluate GC pacing ([ocaml#14796](https://github.com/ocaml/ocaml/issues/14796)) and faster minor GC ([ocaml#14571](https://github.com/ocaml/ocaml/issues/14571)), both still open; the owl outlier in the latter was traced to glibc malloc tuning. It also found a bug, [ocaml#14842](https://github.com/ocaml/ocaml/issues/14842). Other uses include ocaml-mmtk runs and Merlin benchmarking, from September 2026.

**Compiler variants.** On Linux AMD64 with 5.5.0, frame pointers cost under 5% wall time across the macro benchmarks, and flambda improved wall time by up to 40%, as reported in the workshop paper. Frame pointer and flambda runs followed on ARM64 and obelisk in September 2026. Results for 5.5.1 with frame pointers, function alignment and flambda on monolith, obelisk and ARM64 are in review ([notes#4](https://github.com/ocaml-bench/notes/issues/4)). Discussions in September also covered `-falign-functions`/`-falign-loops` for the runtime's C code, and whether software prefetch is still tuned for current hardware.

### 6.5 Linux ARM64 runners and hardware

**Summary:** not started properly. Linux ARM64 has been a target platform since March 2026, and the workshop paper names it as a current focus alongside AMD64. So far we have checked that the suite works on Linux ARM64 and done manual test runs on an Ampere Altra machine. Those runs led to fixes for Goblint and apron on non-x86 hosts ([macro-benches#27](https://github.com/ocaml-bench/macro-benches/issues/27)) and for ring overflows and timeouts on heavy inputs on aarch64 ([running-ng#38](https://github.com/ocaml-bench/running-ng/issues/38), [running-ng#39](https://github.com/ocaml-bench/running-ng/issues/39)). ARM64 results were published in September 2026, and the 5.5.1 results that include ARM64 are in review ([notes#4](https://github.com/ocaml-bench/notes/issues/4)). Selecting hardware for a service runner is still to do.

## 7. Compiler throughput

**Summary:** design and proposal only. In August 2026 we discussed porting OxCaml's compiler pass timing framework to OCaml, and in October 2026 we wrote a design, shared as a [HackMD proposal](https://hackmd.io/LxuME6MNQRSjlAhO3zIuGQ?view). It depends on steps 3.1 to 3.3 for user events, ring sizing and lost-event reporting, and on step 6 for reporting per-pass regressions in the service.

### 7.1 Synchronising compiler pass timings work

**Design.** `Profile` would emit a Runtime Events user span at each pass boundary, alongside its existing table, reusing the current `Profile.record` call sites. `-dtimings` and `-dprofile` keep working, and consumers get a trace with pass and GC spans on one timeline. That gives a time-excluding-GC figure, which `-dtimings` can't.

**Keeping the compilers together.** The work would be prototyped in OxCaml, then ported to OCaml with a small diff. Nothing may depend on OxCaml-only features such as `Counters`, `-dgranularity` or CSV output. OCaml has about 35 `Profile` call sites and OxCaml about 140. The proposal has five phases:

1. OxCaml prototype.
2. olly tooling.
3. PMU columns.
4. Per-pass regressions in the benchmarking service.
5. Upstream to OCaml.

Implementation has not started. Related OxCaml work should be reviewed before the prototype starts: recording compiler timings in dune action traces ([oxcaml#7279](https://github.com/oxcaml/oxcaml/pull/7279), closed) and moving `Profile` to wall-clock time ([oxcaml#7899](https://github.com/oxcaml/oxcaml/pull/7899)), which affects the clock risk below.

**Open decisions** are how compiler-libs reaches the runtime events primitives, where `Perf.read` belongs, and whether an in-compiler CSV is wanted at all. **Risks** are the 8192 user-event limit, pass names becoming an API, and `Profile` using CPU time while Runtime Events uses a monotonic clock.

### 7.2 Tooling for make-based OCaml builds

**Proposed.** Setting `OCAML_RUNTIME_EVENTS_START=1` turns events on in every compiler process it reaches, with no new flag, and each process writes its own `<pid>.events`. `compiler.invocation` and `compiler.file` events let a collector group those files, and `olly compiler-timings` would aggregate them with per-pass totals, self time and self time excluding GC. The proposal's examples only use dune, so make still needs confirming, though the environment variable approach should carry over.

**Why short-lived processes are hard.** With `OCAML_RUNTIME_EVENTS_PRESERVE` and no live consumer, only the last ring-full of events survives, so large compilation units can lose events. The benchmarking work has already met this class of problem: programs exiting in 15 to 35ms were too quick for olly and perf to collect useful data ([micro-benches#18](https://github.com/ocaml-bench/micro-benches/issues/18)), and [olly#109](https://github.com/tarides/runtime_events_tools/issues/109) fixed a race on child ring start-up. `EV_PROCESS_CREATE` ([ocaml#15049](https://github.com/ocaml/ocaml/issues/15049), merged November 2026) helps consumers follow child processes, but only below an OCaml parent: it covers `ocamlopt` spawning a ppx, not `make` spawning `ocamlopt`.

### 7.3 Tooling for dune-based OxCaml builds

**Existing OxCaml tooling.** `scripts/profile-compiler-build.sh` and `scripts/combine-profile-information.py` collect profile output, and CI archives `profile.*.csv` to a metrics repository through `scripts/collect-metrics.py`. Phase 1 changes the CSV to raw numbers, so those scripts must change with it, and archived data needs a cut-over date or a converter.

**Proposed.** The same approach as 7.2, with `dune build @install` as the proposal's worked example.

**Blockers.** olly doesn't build for OxCaml yet ([olly#161](https://github.com/tarides/runtime_events_tools/issues/161), draft). running-ng's OxCaml builds depend on [running-ng#61](https://github.com/ocaml-bench/running-ng/issues/61) for dune and on the unmerged [opam-compiler#42](https://github.com/ocaml-opam/opam-compiler/issues/42). PMU columns depend on [oxcaml#5937](https://github.com/oxcaml/oxcaml/pull/5937), which is OxCaml-only and x86-64 Linux only.

### 7.4 Compiler performance suite

The macro suite already runs compilers as workloads: `ocamlc-self-compile`, `ocamlc-compile-uucp` (with an input ladder) and `js_of_ocaml`, which the workshop paper puts in the Compiler category. That has already found a real difference: OxCaml `ocamlc` needs about 3x the memory and time of stock OCaml to type a large module ([macro-benches#36](https://github.com/ocaml-bench/macro-benches/issues/36)).

What this suite should contain, and how it differs from the existing compiler workloads, is not yet defined. [rustc-perf](https://github.com/rust-lang/rustc-perf), which keeps compile-time benchmarks separate from runtime ones, is a possible model. This overlaps with 7.5, so the two may be simplest to settle together.

### 7.5 Further work, visualisations and metrics

No agreed scope for this, but we have some ideas:
- **Benchmarks:** the existing compiler workloads and [macro-benches#36](https://github.com/ocaml-bench/macro-benches/issues/36) from step 7.4, and how rustc-perf separates compile-time benchmarks.
- **Metrics:** per-pass time, allocation, time excluding GC, and instruction counts and other PMU data.
- **Visualisation:** the proposal offers Perfetto traces through `olly trace`, and per-pass regressions in the service. The step 5 dashboards don't cover compiler passes yet.

## 8. Future work

1. Extend to support Windows (not currently planned as it represents a large amount of work and many fundamental tools are not available).
2. Benchmarking memory-constrained systems and unikernels.
3. GC parameter guidance derived from benchmark results.
4. USDT probes in the OCaml runtime, with a prototype in the runtime ([tmcgilchrist/ocaml#32](https://github.com/tmcgilchrist/ocaml/pull/32)) and an OCaml library for adding probes to user code ([ocaml_usdt](https://github.com/tmcgilchrist/ocaml_usdt)).
5. Future tools and runtime events improvements:
   - Wire format: constructor indices are not tracked by the header version ([ocaml#15011](https://github.com/ocaml/ocaml/issues/15011)). Rather than patching each case, the V2 interface should be made robust against a misconfigured consumer.
   - Heap accounting: `Gc.heap_words` ([ocaml#15190](https://github.com/ocaml/ocaml/issues/15190), fix [ocaml#15199](https://github.com/ocaml/ocaml/issues/15199)), a prerequisite for fragmentation reporting.
