# Sandmark Service Design

## Purpose

Sandmark is a benchmarking service for the OCaml compiler. A contributor asks for a benchmark run, either by commenting `/bench` on a pull request or from the command line. The service measures the benchmarks on a dedicated, tuned runner, comparing the PR's compiler against a baseline. It then reports back with a summary, a link to a per-run dashboard, and the raw benchmarking results as a download.

The service does:
- Accept requests from various sources (the PR bot, the CLI and scheduled jobs), and refuse those that fail the grammar, the allowlist or the cost cap.
- Answer a request from stored results when the same measurement has already been made.
- Queue accepted runs, first come, first served, and send each one to a dedicated runner through ocluster.
- Keep each run's results in the results store, and show progress while it runs.
- Publish runs on the webview: a runs index, a dashboard per run with its data to download, runner health, and documentation.

The service does not:
- Define how to measure. Benchmarks live in macro-benches and micro-benches, and measurement lives in running-ng. The service runs the same pipeline a contributor runs locally, and does not replace local benchmarking.
- Store results on runners. The results store is the only durable storage.

## Component Diagram: The big picture

```
   REQUESTERS (all speak A)
   ┌─────────────┐  ┌─────────────┐  ┌ ─ ─ ─ ─ ─ ─ ┐
   │   PR bot    │  │     CLI     │  │ scheduled   │
   │ (bactrian)  │  │             │  │    jobs     │
   └──────┬──────┘  └──────┬──────┘  └ ─ ─ ─┬─ ─ ─ ┘
          └────────────────┼────────────────┘
                           │ A. Request API
 ┌─ SERVICE ───────────────┼─────────────────────────────┐
 │                         ▼                             │
 │   ┌─────────────────────────────────────────┐         │
 │   │             REQUEST SERVER              │         │
 │   │  authn/authz · grammar · validation ·   │         │
 │   │  cost guard · result reuse · queue ·    │         │
 │   │  orchestration · publishing ·           │         │
 │   │  notification                           │         │
 │   └───────┬─────────────────────────┬───────┘         │
 │           │ B. submit · cancel      │ C. Store API    │
 │           ▼                         ▼                 │     ┌──────────────┐
 │   ┌────────────────────┐    ┌───────────────┐  C, D   │     │   WEBVIEW    │
 │   │ OCLUSTER SCHEDULER │    │ RESULTS STORE │─────────┼────▶│ runs index · │
 │   └─────────▲──────────┘    └───────▲───────┘         │     │ dashboards   │
 └─────────────┼───────────────────────┼─────────────────┘     └──────────────┘
               │ B. register ·         │ B. events ·
               │    job · result       │    artifact upload
 ┌─ RUNNER (dedicated bench machine) ──┼─────────────────┐
 │   ┌─────────┴──────┐                │                 │
 │   │  BENCH AGENT   │────────────────┘                 │
 │   └────┬─────▲─────┘                                  │
 │ spawns │     │ E. progress events                     │
 │        ▼     │                                        │
 │   running-ng ──▶ macro-benches                        │
 └───────────────────────────────────────────────────────┘
```

| Component          | Implementation                                                                                     |
|--------------------|----------------------------------------------------------------------------------------------------|
| PR bot             | bactrian                                                                                           |
| CLI                | _TBD_                                                                                              |
| Scheduled jobs     | _TBD_                                                                                              |
| Request server     | _TBD_                                                                                              |
| ocluster scheduler | [ocluster](https://github.com/ocurrent/ocluster) scheduler                                         |
| Results store      | _TBD_                                                                                              |
| Webview            | _TBD_                                                                                              |
| Bench agent        | _TBD_                                                                                              |
| Orchestrator       | [running-ng](https://github.com/ocaml-bench/running-ng), with a progress plugin (E) still to build |
| Benchmarks         | [macro-benches](https://github.com/ocaml-bench/macro-benches)                                      |
| Benchmarks         | [micro-benches](https://github.com/ocaml-bench/micro-benches)                                      |

## Request lifecycle

There are three levels, each with its own owner and its own event stream: a **request** (the submission, which exists only at the Request API), a **run** (owned by the request server) and an **execution** (one attempt on one bench machine, owned by the bench agent). A request becomes at most one run.

```
 REQUEST
   received ──▶ refused    (grammar / unknown runner / over cost cap / not allowlisted
      │                     / user already has the maximum number of queued runs)
      ├───────▶ duplicate  (idempotency key hit: points at the existing run)
      ├───────▶ reused     (run key matches a completed run: stored results returned)
      └───────▶ accepted  ──creates──▶ a RUN

 ┌─ REQUEST SERVER: owns the RUN ────────────────────────────────────────────┐
 │                                                                           │
 │   queued ──▶ running ──▶ publishing ──▶ done | failed | timed_out         │
 │     │  ▲        │                       (all three may carry              │
 │     │  └────────┤ requeue (admin):       PARTIAL results)                 │
 │     │           │ a NEW execution                                         │
 │     ▼           ▼ of the same run                                         │
 │  cancelled ◀── (A: cancel; owner or admin)                                │
 └───────────────────│───────────────────────────────────────────────────────┘
                     │ submitted to the ocluster scheduler, taken by the agent (B)
 ┌─ BENCH AGENT: owns one EXECUTION ─────────────────────────────────────────┐
 │                                                                           │
 │   preparing ──▶ provisioning ──▶ building ──▶ measuring ──▶ collecting    │
 │   (checkout,     (compilers,      (benchmark    (invocations)  (package,  │
 │    pre-flight)    opam switches)   binaries)                    upload)   │
 │                                                                           │
 │   any phase ──▶ aborted (timeout · cancel · crash)                        │
 └───────────────────────────────────────────────────────────────────────────┘
```

Rules that hold at every transition:

- **Events per level.** Request events are audit records (who asked, and what the answer was). Run events are state changes. Execution events are the progress stream (E).
- **Queue order.** The run queue is first come, first served, with a policy on how many runs a user can have queued. TBD: prioritisation, and pre-empting a running execution.
- **Publishing.** The service is batch-oriented: the bench agent uploads the results to the results store once, when the execution completes, so `publishing` is empty for now and the run moves straight to its terminal state. The state exists for a store whose write is a separate step.
- **Partial results.** `failed` and `timed_out` runs still collect and publish whatever artifacts exist. "Failed" describes the run, not the report: when some benchmarks fail, the rest may still have useful results.
- **Duplicates and reuse.** The idempotency key is `(origin_id, normalized_command)`, so a redelivered webhook or a double-submitted CLI command lands on the existing run. The run key (see C. Store) is a separate, content-based identity that lets a new request be answered from stored results.
- **Claiming, cancelling and losing a runner** use ocluster's protocol. The agent takes work from the scheduler (`Queue.pop`), and a cancel is passed through as `Ticket.cancel` / `Job.cancel`. TBD: how ocluster reports a lost agent or rebooted runner, or what needs adding to ocluster for it. When an execution is aborted, the request server decides, by policy or an admin `requeue`, whether the run gets a new execution or fails.
- **Restarts.** The request server's queue is durable, so a restart of the request server loses no runs. When the ocluster scheduler restarts, queued executions stay in the pool queue, and a running execution is marked as failed with a reason.

## Runner / Orchestrator

TODO This section seems thin on details, come back to it later.

The runner is a dedicated bench machine. It runs two components: the bench agent, which handles the service side, and the orchestrator, which runs the benchmarks. We are still designing this boundary, so responsibilities may move between the two.

### Bench agent

The bench agent:

- listens on the ocluster connection for executions (B);
- launches the orchestrator for each execution;
- uploads results (events and artifacts) to the results store.

It may also manage caches, expose metrics for the runner, and generally handle the operating system and service side. TBD

For each execution, the bench agent:

```
prepare   check out the pinned sources; write the orchestrator's config; record
          the environment fingerprint (host, kernel, CPU, governor, ASLR, load,
          disk free); run pre-flight checks (load average, /tmp ≥ 1 GiB, disk budget)
execute   spawn the orchestrator in its own process group (setsid), under the
          execution's timeout: SIGTERM the group, wait a grace period, then
          SIGKILL; repair the active opam switch afterwards
observe   upload progress events (E) to the results store
collect   find the run directory; upload artifacts per the run spec's
          fetch/exclude globs, on failure as well as success; clean up once
          the results store confirms the upload
cache     keep switch provenance records; report and evict caches
```

The bench agent hands the orchestrator an allowlisted environment, never its own: per-cell logs include a dump of the child's environment and are published, so anything secret in the agent's environment would leak.

#### Caching

What persists on the runner between executions, and when it stops being valid. Staleness is decided by **recorded build inputs**, never by names or modification times. Everything here can be rebuilt.

- **opam switches**, keyed by the runtime name (injective in commit and configure args). The name cannot see environmental build inputs such as the orchestrator's pinned dune or the opam repository state, so the bench agent records each switch's provenance (`{compiler_sha, configure_args, dune_version, opam_repo_commit, built_at, build_id}`) and reuses a switch only on an exact match, rebuilding otherwise. `build_id` is a fresh nonce per build.
- **Benchmark binaries**, stale when the benchmarks pin moves *or* the switch they were built against changes. The orchestrator can see neither, so the bench agent records `{benchmarks_commit, switch_build_id}` per runtime and deletes that runtime's binaries before the execution when either differs; the orchestrator then rebuilds them.
- **Source checkouts** (running-ng, macro-benches or micro-benches, olly) are not a cache: every execution checks out the run spec's pinned shas, so only the git objects are reused.
- **Vendored dependency trees** (macro-benches' `duniverse/` and `vendor/`) are produced by its own `make setup`, so a checkout alone cannot build. The bench agent re-runs that setup whenever the benchmarks pin or its lock file moves, deleting the trees first when the lock file changed. These are tracked as recorded inputs too: `{benchmarks_commit, lock_md5}`.

Each run spec snapshots the pins (A) at submission, so a `bump` changes *future* run specs only. The bench agent compares a run spec's pins with its recorded inputs and rebuilds exactly what differs. Every cache keeps **one generation**: checking out again is not expensive, and bumps should be rare.

Eviction is least recently used under a configurable disk budget, plus admin `evict` (A). `rerun` arrives as the execution's cache-bypass flag and skips every cache.

#### What stays on the runner

The runner is never durable storage; the results store is. During an execution, artifacts collect in the orchestrator's run directory. Once the results store confirms the upload, the bench agent may delete the run directory, keeping the last few runs or 48 hours for debugging. If an upload fails, the run directory is kept and the failure goes in the execution result; a requeue runs it again. Raw memtrace traces never leave the runner (they are excluded by the run spec) and last only as long as the run directory. Beyond that, only the caches above persist.

### Orchestrator

The orchestrator is [running-ng](https://github.com/ocaml-bench/running-ng). It is essentially the same program that runs in CI and locally for developers. Running-ng happens to be the current implementation, but its responsibilities and interfaces must be clear so we can later replace it with an OCaml version.

Given a description of a run (which compilers, which benchmarks, which GC parameters), the orchestrator builds the compilers as opam switches, builds each benchmark against each compiler, runs them (including `OCAMLRUNPARAM` sweeps), and collects metrics using `perf`/`pmcstat` and `olly`.

A replacement must keep these interfaces:

- **Input:** the run description, a YAML config plus environment variables such as `RUNNING_TAG`, which selects the benchmarks. A run's identity is the config together with its environment. See [configs](https://github.com/ocaml-bench/running-ng/blob/adding-ocaml-support/docs/ocaml/configs.md).
- **Benchmarks:** the [build-script contract](https://github.com/ocaml-bench/macro-benches#build-script-contract), the `RUNNING_OCAML_*` environment variables passed to each benchmark's build script.
- **Output:** the run directory `$LOG_DIR/<hostname>-<timestamp>/`, holding the merged config, one log per cell, the `olly`/`perf` sidecars and `contract/` (D).
- **Progress:** plugin hooks at the start and end of each benchmark and invocation, which produce the progress events (E).

### Benchmark extensibility

It should be easy for the community to contribute new benchmarks, or to reuse the system to run their own. There are two ways to do this:

1. **Add a benchmark to an existing family.** Follow the instructions in [macro-benches](https://github.com/ocaml-bench/macro-benches).
2. **Add a new family of benchmarks.** Follow the build-script contract used by [macro-benches](https://github.com/ocaml-bench/macro-benches#build-script-contract) and [micro-benches](https://github.com/ocaml-bench/micro-benches#build-script-contract): the orchestrator passes `RUNNING_OCAML_*` environment variables to each benchmark's build script.

### Compile/run split

Whether to separate compiling from running is a decision for the orchestrator. Compilation could be sent to a pool of general CI workers, keeping the bench machine's measurement window free of compilation noise and building several opam switches in parallel. Binaries that link C libraries from the opam switch can only move between machines running exactly the same OS version and distribution, so the split is only safe on identical OS images.

## Terminology

Terms used consistently in this document (and, ideally, in discussions about it). Where a well-known name already exists, we reuse it. Where a concept is specific to this project, it gets its own name.

### Existing names

| Term | Meaning | From |
|---|---|---|
| **opam switch** | An installed compiler and its packages | opam |
| **variant** | A non-standard compiler configuration, e.g. flambda or frame pointers. The allowed variants are listed in service configuration, and their order fixes the suffix of a runtime's name | opam |
| **runtime** | One compiler to benchmark: a compiler version or commit plus any variants, e.g. `ocaml-5.4.1-fp-flambda` | running-ng |
| **suite** | The programs in one benchmark repository: macro-benches or micro-benches | macro-benches, micro-benches |
| **category** | A kind of macro program, e.g. Compiler or Static analysis | macro-benches |
| **tool** | One real-world application in macro-benches, e.g. menhir or cpdf | macro-benches |
| **group** | A directory of related micro programs, e.g. `simple/` or `multicore/` | micro-benches |
| **program** | One runnable benchmark with its arguments and input, e.g. `menhir_ocamly` | macro-benches, micro-benches |
| **input size** | How much work a program does while being measured: `small`, `default`, `large` or `huge`. The full set is a tool's **input-size ladder** | macro-benches |
| **modifier** | A change applied when running a program, e.g. an `OCAMLRUNPARAM` value, an environment variable, or a wrapper such as `olly` | running-ng |
| **config** | A named set of modifiers that a program is run under | running-ng |
| **invocation** | One run of a program under one config, in a fresh process | running-ng |
| **scheduler, pool, worker** | ocluster's names for its own parts | ocluster |

### Project-specific names

| Term | Meaning |
|---|---|
| **family** | Which suite a run uses: `macro` or `micro` |
| **feature** | An implementation detail of the OCaml runtime that a program exercises, e.g. weak references. Used to select programs |
| **requester** | Any client of the Request API: the PR bot, the CLI or scheduled jobs |
| **command** | The text a user writes, e.g. `/bench size=small`; the same string from the CLI |
| **request** | One submitted command. It is refused, a duplicate, reused or accepted |
| **run** | One accepted request, owned by the request server |
| **run queue** | The request server's durable queue of runs. ocluster's own queue is the **pool queue** |
| **execution** | One attempt at a run on one runner, carried out by the bench agent. A requeue starts a new execution |
| **run spec** | The self-contained description of what to measure, handed to the bench agent |
| **run key** | The identity of a measurement, used to answer a request from stored results |
| **cell** | One (program × config × invocation) measurement |
| **baseline / candidate** | The runtime compared against (the PR's merge base by default) / the runtimes measured against it |
| **request server** | The service component that handles requests, the run queue and publishing |
| **results store** | The service component that holds finished runs |
| **runner** | A dedicated bench machine |
| **bench agent** | The program on a runner that takes executions from ocluster, launches the orchestrator and uploads results |
| **orchestrator** | The program that builds and runs the programs (currently running-ng) |
| **bundle** | Everything the results store keeps for one run |
| **data contract** | The normative result schema (D) |
| **event** | One progress record (E) |
| **webview** | The public runs index and per-run dashboards |
| **cost cap** | The machine-time budget a request must fit within unless an admin overrides it |
| **user / admin** | The two roles: users run benchmarks; admins also operate the service |

"Runtime" also names the runtime system a program links against, as in **feature** (the OCaml runtime, OxCaml's runtime, or an MMTk-based GC). A runtime in the running-ng sense brings one of these with it, so the overlap is deliberate.

In running-ng, features and input sizes are both selected with tags (`RUNNING_TAG`). That is an implementation detail; this design keeps the two terms separate.

## Interfaces

Each boundary is a contract that both sides must support. The interfaces are written as OCaml module signatures over OCaml types; the wire protocol is an adapter over them.

### A. Request API

**Between:** requesters (PR bot, CLI, scheduled jobs) and the request server. Any future requester implements nothing else, and requesters never talk to a runner.

**Transport:** Cap'n Proto for now, as in ocluster. Because the API is a module signature, an HTTP+JSON adapter can replace it later if that turns out to be a better choice.

**Identity.** Identity is a GitHub login everywhere, even from the CLI, so the allowlist and audit trail are uniform. Each requester proves it differently:

| Requester | Proves identity how |
|---|---|
| PR bot | A capability for the bot itself. It **asserts** the commenter's login, which it has verified through GitHub's webhook or API. The bot is trusted infrastructure |
| CLI | A per-user capability file issued by an admin and mapped to a GitHub login, following ocluster's model |

**Roles.** Anyone may read the runner overview. Users may submit, check status, list and cancel their *own* runs, and ask for help. Admins may also cancel any run, requeue, drain and undrain runners, evict caches, push a request past the cost cap, and set a `priority=` on a request.

**Rules.**

- **The request server owns the grammar.** Requesters submit the raw command string plus where it came from. The request server parses, validates, resolves refs to shas and estimates cost, then answers with a run handle or a rejection message that can be posted verbatim.
- **Only the request server talks to GitHub with credentials.** Resolving a PR's head and merge base to shas is its concern.

TODO `vocab.runners`, `resolved.runner` and the `Unknown_runner` error suggest a requester can choose a runner, but the command grammar has no key for it.

```ocaml
(* Everything a requester proves about itself. *)
type auth = { login : string; role : [ `User | `Admin ] }

(* What the requester already knows about where the command came from. The
   PR bot forwards what the webhook payload carries; the request server
   resolves the PR head and merge base itself. *)
type pr_context = {
  repo        : string;            (* "owner/name" *)
  number      : int;
  url         : string;
  comment_id  : string;
  comment_url : string;
  head_sha    : string option;     (* if the requester saw it; else resolved *)
  base_ref    : string option;     (* the PR's target branch, if known; the
                                      merge-base baseline is computed against
                                      it (default: trunk) *)
}

type origin = {
  kind : [ `Pr_comment of pr_context | `Cli ];   (* later: `Schedule *)
  id   : string;                    (* idempotency key component, e.g. the comment id *)
}

type submit = { command : string; origin : origin }
(* command is the raw string, e.g. "/bench size=small invocations=1 vs=trunk" *)

type error = { code : error_code; error_markdown : string }
(* error_markdown is always safe to post to a PR verbatim *)

type submit_outcome =
  | Accepted  of accepted           (* a new run was queued *)
  | Reused    of reused             (* run key matched a completed run (C) *)
  | Duplicate of { run_id : string; links : links }   (* idempotency key hit *)
  | Answered  of { markdown : string }
      (* commands that are answers, not runs (/bench help, /bench cancel):
         the request server acts and replies; requesters post the markdown *)

type sweepable = {
  param     : string;   (* what sweep= accepts: the OCAMLRUNPARAM letter, "o" *)
  dimension : string;   (* the data contract's name, "space_overhead" *)
  unit_     : string;   (* "pct", "words", ... *)
}

type runner_name = string
(* a bare name for now: what a runner should expose to requesters
   (architecture? governor?) is undecided *)

type vocab = {
  runners         : runner_name list;
  families        : family list;
  features        : string list;    (* e.g. ephemerons, kcas *)
  input_sizes     : string list;    (* small, default, large, huge *)
  variants        : string list;    (* the allowed variants, e.g. fp, flambda *)
  sweepable       : sweepable list;
  max_invocations : int;
}

module type REQUEST_API = sig
  val submit  : auth -> submit -> (submit_outcome, error) result
  val status  : auth -> run_id:string -> (run_status, error) result
  val events  : auth -> run_id:string -> since:int -> (event list, error) result
  val cancel  : auth -> run_id:string -> (unit, error) result   (* owner or admin *)
  val list    : auth -> filter -> page -> (meta list, error) result
  val help    : unit -> string      (* the generated /bench reference, markdown *)
  val vocab   : unit -> vocab

  (* public, no auth: the restricted runner view behind the webview's Runners page *)
  val runner_overview : unit -> (runner_overview list, error) result

  (* admin only *)
  val versions : auth -> (versions, error) result   (* what the service pins *)
  val runners  : auth -> (runner_status list, error) result
  val drain    : auth -> runner:runner_name -> (unit, error) result
  val undrain  : auth -> runner:runner_name -> (unit, error) result
  val requeue  : auth -> run_id:string -> (unit, error) result
  val evict    : auth -> runner:runner_name -> cache_selector -> (int64, error) result
  val bump     : auth -> component:component -> ?to_:string -> unit ->
                 (pin, error) result
      (* adopt a new version: a bare bump re-resolves the pin's track; to_
         pins a ref, tag or sha. Queued run specs are untouched (they
         snapshot the pins at submission) *)
end
```

The payload types:

```ocaml
type family = Macro | Micro

type runtime_pin = {
  name           : string;  (* orchestrator's runtime name and compiler cache
                               key; built by the request server, injective in
                               (commit, configure_args) *)
  commit         : string;  (* resolved sha; never a ref *)
  repo           : string;  (* clone URL the sha is fetched from: a fork PR's
                               head exists only on the fork. Not identity *)
  configure_args : string;  (* from the runtime's variants, e.g.
                               --enable-flambda --enable-frame-pointers *)
}

(* What the command actually meant, echoed back so the user can catch a
   wrong resolution early. *)
type resolved = {
  baseline    : runtime_pin;        (* the PR's merge base by default *)
  candidates  : runtime_pin list;
  family      : family;
  features    : string list;
  input_sizes : string list;
  invocations : int;
  runner      : runner_name;
}

type links = { status : string; webview : string }

type accepted = {
  run_id           : string;
  queue_position   : int;
  estimate_seconds : int;
  resolved         : resolved;
  links            : links;
  ack_markdown     : string;        (* post this verbatim *)
}

type reused = {
  run_id       : string;            (* the completed run that already answers this *)
  run_key      : string;            (* why it matched (C) *)
  links        : links;
  ack_markdown : string;
}

type run_state =
  | Queued | Running | Publishing
  | Done | Failed | Timed_out | Cancelled

type execution_phase =
  | Preparing | Provisioning | Building | Measuring | Collecting | Aborted

type progress = {
  phase          : execution_phase;
  execution      : int;             (* which attempt; requeue increments *)
  programs_done  : int;
  programs_total : int;
  current : (string * string * int) option;  (* tool, program, invocation *)
}

type summary = { improved : int; regressed : int; unchanged : int; noisy : int }

type run_status = {
  run_id     : string;
  state      : run_state;
  progress   : progress option;     (* while Running *)
  runner     : runner_name;
  timestamps : (string * string) list;   (* state -> ISO-8601 *)
  completion : completion option;   (* once terminal *)
}
and completion = { report_url : string; dashboard_url : string; summary : summary }

type error_code =
  | Bad_command | Unauthorized | Forbidden | Over_cost_cap
  | User_queue_full | Unknown_runner | Runner_drained | Not_found
  | Internal
(* the code is for requester logic (retry, report, drop). Internal means the
   service failed, not the request: its markdown stays generic and carries a
   short id that indexes the full detail in the request server's log *)

type page = { limit : int; after : string option }
(* cursor pagination, newest first *)

type filter = {                     (* every field optional; conjunction *)
  pr        : string option;
  requester : string option;
  state     : run_state option;
  runner    : runner_name option;
  family    : family option;
}

type runner_status = {
  runner    : runner_name;
  drained   : bool;
  busy_with : string option;        (* run_id while an execution is running *)
}

(* The public, restricted view of a runner. Which details are safe to show
   publicly is TBD. *)
type runner_overview = {
  runner    : runner_name;
  available : bool;                 (* connected to ocluster and not drained *)
  running   : string option;        (* run_id of the current execution *)
  hardware  : (string * string) list;  (* e.g. CPU model, cores *)
  config    : (string * string) list;  (* e.g. kernel, governor *)
}

type cache_selector = All_caches | Runtime_cache of string  (* runtime name *)

type component = Running_ng | Macro_benches | Micro_benches | Olly
(* the bumpable version pins: everything the request server pins into run
   specs. The service components change by deploying, not bumping *)

type pin = {
  pinned_component : component;
  track     : string;          (* what a bare bump re-resolves: ref or tag *)
  commit    : string;          (* the adopted sha *)
  version   : string option;   (* X.Y.Z where the component declares one *)
  bumped_at : string;
  bumped_by : string;
}

type versions = {
  service : string;            (* the request server's own build *)
  pins    : pin list;
  runners : (runner_name * (string * string) list) list;
      (* runner -> versions reported by its bench agent (agent build, olly,
         kernel, ...) *)
}
```

`meta` is defined in C and `event` in E; API A returns them as they are.

TBD: with Cap'n Proto, the role could become which capability a client holds, which would remove `auth` from the signature.

### B. Run execution API

**Between:** the request server, the ocluster scheduler and the bench agent. B is ocluster's own protocol ([schema](https://github.com/ocurrent/ocluster/blob/master/api/schema.capnp)); this design adds only the execution description it carries, and its result.

Each runner is one ocluster worker in a pool.

| Step | Who | ocluster call |
|---|---|---|
| Register a runner | bench agent | `Registration.register (name, worker, capacity)`, with `capacity = 1`: one execution at a time, so measurements are isolated |
| Submit an execution | request server | `Submission.submit (pool, descr, urgent)`, where `descr.action` is `custom { kind; payload }` carrying an `execution` (below) |
| Take an execution | bench agent | `Queue.pop job`, which returns the `JobDescr` |
| Follow console output | request server | `Job.log` |
| Cancel | request server | `Ticket.cancel`, which cancels the execution once a worker has it |
| Finish | bench agent | `Job.result`: the encoded `execution_result`, or an error if the execution failed |
| Drain / undrain a runner | request server (admin A calls) | `PoolAdmin.drain` / `PoolAdmin.setActive` |
| Host metrics | request server | `Worker.metrics` (agent or host) |

Progress events and artifacts do not travel over B: the bench agent uploads them to the results store (C).

```ocaml
type execution_id = { run_id : string; execution : int }

type source = {
  name   : string;  (* "running-ng" | "macro-benches" | "micro-benches" | "olly" *)
  repo   : string;  (* clone URL *)
  commit : string;  (* sha resolved by the request server at submission, a
                       snapshot of the pins (A) at that moment *)
}

(* What to measure. Everything is resolved before submission: every source
   and runtime carries a sha, never a ref, so the run spec is executable and
   archivable as it is (it lands in the bundle as the run's provenance).
   Where things live on the runner and how the orchestrator is invoked are
   the bench agent's concern. *)
type run_spec = {
  spec_version : string;
  run_id       : string;
  run_key      : string option;     (* C; None until bench agents report the
                                       runner facts it hashes *)
  family       : family;
  sources      : source list;
  baseline     : runtime_pin;       (* exactly one, by construction *)
  candidates   : runtime_pin list;
  selection    : { features : string list; input_sizes : string list;
                   programs : int };
  measurement  : { invocations : int; configs : string list;
                   config_count : int;       (* configs x sweep points *)
                   sweeps : (string * string list) list };
  config       : { filename : string; md5 : string; contents : string };
                                    (* the orchestrator's config *)
  artifacts    : { fetch : string list; exclude : string list };
  warnings     : string list;
}

(* The ocluster custom payload: the run spec plus directives that belong to
   this execution only, and so never live in the run spec. *)
type execution = {
  id              : execution_id;
  spec            : run_spec;
  caches          : [ `Reuse | `Bypass ];  (* Bypass when the run came from `rerun` *)
  timeout_seconds : int;            (* from durations of matching earlier runs,
                                       with a floor covering cold compiler builds *)
}

type execution_result = {
  outcome      : [ `Done | `Failed | `Timed_out | `Aborted ];
      (* Timed_out is split from Failed: only the bench agent can tell them apart *)
  cells_passed : int;
  cells_failed : int;
  detail       : string option;     (* human-readable failure reason *)
}
```

TBD:
- The `kind` name, and how the `execution` is encoded in the `payload` and the result in `Job.result`'s output text.
- Whether `urgent` or `cacheHint` are used (see prioritisation in the request lifecycle).
- Reporting a runner's caches to admins, and delivering an admin `evict` to a runner. ocluster's `Worker` interface has no operations for either.

### C. Store

**Between:** the results store and its clients: the request server (index, reuse lookups, retention), the bench agent (uploads) and the webview (reads).

The results are stored behind an abstract interface so the implementation can be swapped. The storage backend and retention policy are TBD.

```ocaml
type artifact = { path : string; content : string }
(* one bundle-relative file, uploaded whole *)

module type STORE = sig
  (* called by the bench agent *)
  val post_events : execution_id -> event list -> (unit, error) result
      (* progress (E), while the execution runs *)
  val put_results : execution_id -> artifact list -> (unit, error) result
      (* the results, uploaded once when the execution completes; atomic *)

  (* called by the request server and the webview *)
  val put_run  : run_id:string -> bundle -> (unit, error) result
      (* the request server's parts of the bundle: meta, request, run spec *)
  val get_run  : run_id:string -> (bundle, error) result
  val get_meta : run_id:string -> (meta, error) result            (* cheap, for the index *)
  val find_by_run_key : run_key:string -> (string option, error) result
      (* "has this exact measurement already been made?" *)
  val list     : filter -> page -> (meta list, error) result
  val expire   : policy -> (string list, error) result
      (* retention; returns the run_ids it deleted from *)
end
```

**The bundle** is everything the results store keeps for one run:

| Part | Contents |
|---|---|
| meta | The index record (below) |
| run spec | The run spec as submitted (provenance) |
| request | Who asked, the PR or comment URL, the raw command, and timings per state |
| events | The full progress stream (E) |
| data contract | The normative results (D) |
| report | A rendered summary, readable even if the webview is down |
| console log | The orchestrator's stdout and stderr |
| raw | Per-cell logs and sidecars |

`meta` is the record the webview lists. It is denormalised on purpose, so the index never needs to open bundles:

```ocaml
type meta = {
  run_id           : string;
  state            : run_state;
  run_key          : string;        (* what find_by_run_key indexes *)
  pr_url           : string option;
  requested_by     : string;
  command          : string;
  runner           : runner_name;
  family           : family;
  baseline         : runtime_pin;
  candidates       : runtime_pin list;
  queued_at        : string;
  started_at       : string option;
  finished_at      : string option;
  duration_seconds : int option;
  cells_passed     : int;
  cells_failed     : int;
  summary          : summary option;
  links            : links;
}
```

**Result reuse.** A request whose run key matches a *completed* stored run is answered from the results store (the `Reused` outcome of `submit`); `rerun` forces fresh measurements. The key hashes everything that could change the numbers:

```ocaml
type run_key_fields = {
  runtimes          : runtime_pin list;
  family            : family;
  features          : string list;
  input_sizes       : string list;
  invocations       : int;
  sweeps            : (string * string list) list;
  benchmarks_commit : string;              (* macro-benches or micro-benches sha *)
  orchestrator_xy   : string;              (* orchestrator version truncated to X.Y *)
  contract_version  : string;              (* the data contract's schema version *)
  tool_versions     : (string * string) list;  (* olly, perf *)
  runner            : runner_name;
  env_fingerprint   : string;              (* digest of kernel, CPU model, governor *)
}
(* run_key = hash of the canonical encoding of these fields *)
```

- **The orchestrator enters the key as X.Y of its version.** X is for major changes, Y for changes that can affect results, and Z for changes that cannot (docs, tooling, refactors). A Z-only difference reuses results; an X or Y difference runs again.
- **The environment is part of the key** (runner name *and* fingerprint). A kernel update changes the numbers, so results from before it never answer a request from after it. Reuse becomes rarer, but never misleading.

### D. Data contract

**Between:** the orchestrator, which produces it, and the webview and any other consumer.

The data contract is the normative schema for benchmark results. It is a conceptual interface, likely to be a directory layout plus some metadata files; its concrete form is TBD. It holds:

- **One manifest per run:** the run's identity, the runner's facts (CPU model, cores, kernel, governor, isolated CPUs, turbo), tool versions, the configs that ran, the declared comparisons and the programs.
- **One measurement per cell** (program × config × invocation): the program (its tool and features), the config, the invocation, and a list of metrics, each with a name, value, unit, source (`olly` or `perf`) and layer.
- **Configs with explicit identity:** each config names its runtime explicitly (kind such as OCaml, OxCaml or OCaml with MMTk, version, commit and variants), never parsed out of a name, plus an open set of dimensions such as `space_overhead`.

Rules that keep the data contract stable:

- **A config's identity is a canonical content hash** of its normative fields, computed identically by every producer, so data from any conforming producer joins.
- **Open sets need no version bump.** Adding a metric or a sweep dimension is additive. The schema version changes only on a structural change: a major mismatch is refused, and a newer minor version is read with unknown fields preserved.
- **Identity lives in fields, never in file names.** File names are opaque storage keys.
- **Consumers read only the data contract.** Service files (meta, request, events) live beside it in the bundle, never inside it.

### E. Progress events

**Between:** the orchestrator and the bench agent (producers), the results store, and API A's `events` and the webview (consumers). Events belong to an **execution**.

```ocaml
type event = {
  seq       : int;      (* monotone per run *)
  ts        : string;   (* ISO-8601 *)
  run_id    : string;
  execution : int;      (* which attempt; a requeue increments this *)
  body      : event_body;
}
and event_body =
  | Phase of { phase : execution_phase; detail : string option }
      (* e.g. Provisioning, "switch ocaml-pr-14796-e5f6a7b (cold build)" *)
  | Program_started     of { tool : string; program : string }
  | Invocation_finished of { tool : string; program : string;
                             invocation : int; config : string; passed : bool }
  | Program_finished    of { tool : string; program : string }
  | Execution_finished  of { result : [ `Done | `Failed | `Timed_out | `Aborted ];
                             cells_passed : int; cells_failed : int }
(* tool is the macro tool, or the micro group *)
```

Producers, split by who can know what:

- **The orchestrator**, through a new progress plugin that maps running-ng's existing plugin hooks (start and end of each program and invocation, end of each config) onto events. No log parsing, and no changes to running-ng's core.
- **The bench agent** covers what the hooks cannot see: compiler provisioning (before the plugin loop starts), the build phase, timeouts, cancellation and process exit.

The stream also gives an honest ETA, `cells_done / cells_total × time so far`, which replaces the static per-cell estimate once a run is underway.

## Webview

The webview is the public face of the service. It has four parts:

**Runners.** A view of cluster health, derived from ocluster: which runners are available, what each is running, and its hardware and configuration. It reads through A's public `runner_overview`, a restricted view of the data.

**Results index.** One row per run, finished, queued or running, built from `meta` records (C):

- state;
- trigger (PR link or CLI);
- requester;
- baseline → candidates;
- runner;
- command;
- creation time;
- a link to the run's page.

**Run page.** One page per run, showing its dashboard, with the data that drives the dashboard available to download. Per-cell logs are not included: they are not needed, and they might leak details, since they include a dump of the orchestrator's environment.

**Documentation.** Pages describing the service, linking back to GitHub:

- the `/bench` command reference, generated from A's `help`;
- how to add benchmarks (see Benchmark extensibility);
- links to [running-ng](https://github.com/ocaml-bench/running-ng), [macro-benches](https://github.com/ocaml-bench/macro-benches) and [micro-benches](https://github.com/ocaml-bench/micro-benches).

## Operational metrics

Each component exports metrics to [Prometheus](https://prometheus.io), with a [Grafana](https://grafana.com) dashboard for the service, so we can monitor the health of the overall service. The metrics should answer questions such as:

- How long does a run take?
- How long does each stage of an execution take?
- How many runs are done per day or week?
- How many PRs do we comment on?

Tasks, in the style of [ocaml-ci#820](https://github.com/ocurrent/ocaml-ci/issues/820):

- [ ] Production dashboard in Grafana for the service.
- [ ] Runner: export the duration of each execution stage (preparing, provisioning, building, measuring, collecting) from the bench agent. ocluster workers already report host metrics from prometheus-node-exporter.
- [ ] Service: export run durations, runs by terminal state, and the number of PRs commented on, from the request server.
- [ ] Store: export the disk space used per run, the total space used, and the age of stored results. These inform pruning decisions; for example, results from a PR two years ago are unlikely to be wanted again.
- [ ] ocluster: set up the scheduler to export stats (it already supports Prometheus).

## Prior art

The service follows the same pattern as the prior art below: a service that coordinates work, and dedicated runners that only run benchmarks, because any other workload on a runner is noise in the results.

| Project | Language | What it benchmarks |
|---|---|---|
| [rustc-perf](https://github.com/rust-lang/rustc-perf) ([site](https://perf.rust-lang.org)) | Rust | Compiler performance, as compile times of crates, with runtime benchmarks kept separate |
| [Lean Radar](https://radar.lean-lang.org/repos/lean4) ([repo](https://github.com/leanprover/radar)) | Lean | Compiler performance (building the Lean toolchain and standard library, elaborating Lean files) and the runtime of compiled programs, with separate benchmark repos for projects such as mathlib4 |
| [VelCom](https://github.com/IPDSnelting/velcom) | Any | A general platform for continuously benchmarking git repositories; each project defines what is measured |
| [Go performance monitoring](https://go.dev/wiki/PerformanceMonitoring) ([site](https://perf.golang.org/)) | Go | Compiler and runtime performance, through end-to-end programs (Sweet) and micro-benchmarks (bent), on every commit |
| [MMTk CI performance testing](https://docs.rs/crate/mmtk/latest/source/docs/team/ci.md) | Rust (MMTk with OpenJDK) | GC and runtime performance, on every merged commit |
| [Codespeed](https://github.com/python/codespeed/) ([speed.python.org](https://speed.python.org/about), [speed.pypy.org](https://speed.pypy.org/about/)) | Python | Interpreter performance, as overall program runtime (CPython and PyPy) |
