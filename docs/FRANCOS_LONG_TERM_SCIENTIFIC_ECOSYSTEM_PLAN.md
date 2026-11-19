# FrancOS: Long-Term Scientific Computing and Research Ecosystem Plan

> **Status:** Proposed architectural plan; **not** an implementation claim or a release contract.
>
> **Prepared:** 2026-11-19. **Repository baseline reviewed:** `main` at `3e926060c12ae3492b396ba482b424dc1d0af0aa`, before this document was added.
>
> **Project objective:** Build a personally owned, open-source, self-hosting scientific computing ecosystem whose language, numerical foundations, applications, research state, and AI assistance can evolve together. Economics/econometrics and mineral, energy, and water-resource research are the primary early workloads; physics, chemistry, hydrology, geology, engineering, simulation, and machine learning become reusable capabilities on a common platform.
>
> **Scope:** Long-range design and sequencing. The current, narrower experimental OS release acceptance criteria remain in [FRANCOS_V1_RELEASE_CANDIDATE.md](FRANCOS_V1_RELEASE_CANDIDATE.md), [FRANCOS_V1_DUAL_TRACK_ROADMAP.md](FRANCOS_V1_DUAL_TRACK_ROADMAP.md), and the active [self-hosting/parity plan](SELF_HOSTING_AND_PARITY_PLAN.md). Where historical documents conflict, verify the current source and QEMU evidence before making implementation claims.

## 0. Executive thesis

FrancOS is not primarily a proposed replacement product for Linux, Stata, MATLAB, Python, R, or Julia. It is a **personally controlled scientific laboratory**:

1. **Franc** owns the low-level language/runtime, numeric contracts, native toolchain, and OS interfaces.
2. **FrancLite** makes general software and mathematical programs readable, typed, and convenient.
3. **FrancLiteG** is a declarative/graphical application layer **on FrancLite**, not a second disconnected execution engine.
4. A **shared scientific runtime** provides data structures, numerics, linear algebra, econometrics, optimization, physical/chemical solvers, differentiable programming, and optional neural computation.
5. **Franctxt** supplies canonical descriptions and identities for system/research objects; content-addressed artifact storage carries large datasets, binaries, and model weights.
6. **FrancAI** is a local-first, hotkey-invoked, context-aware, **unprivileged** assistant that can inspect authorized application/runtime state and invoke capability-checked tools.
7. **FrancOS** ultimately runs these tools natively, while a **hosted Franc runtime** on macOS/Linux remains a first-class route to useful scientific work during the longer OS development journey.

The project's central advantage for its owner is **directional control and compounding utility**. Reimplementing a well-understood estimator or numerical primitive can be valuable when it improves understanding, inspectability, maintainability, or freedom to evolve the tool. However, scientific correctness and meaningful research use outrank claims of novelty, purity, or zero dependencies.

### The end-state experience

Open a research workspace; import economic and physical data; build a model in FrancLite; inspect interactive charts, maps, and simulations in FrancLiteG; run numerical and econometric analyses; record predictions; later ingest physical observations; calculate residuals exactly where representable; investigate errors; calibrate/optimize the model; optionally accelerate expensive work with a validated neural surrogate; ask FrancAI for help with full **authorized structured context**; and preserve every significant input, assumption, method, result, approval, and revision through verifiable records.

A new research project should be capable of leaving behind a reusable library, visual component, solver, connector, or validated model for the next project.

---

## 1. As-built baseline: source evidence and hard boundaries

This section describes **code and repository documentation**, not aspirational features. Specific past tests are evidence for their stated scope; this plan does not represent a newly executed build or benchmark.

| Area | As-built evidence | Limitation relevant to the plan |
| --- | --- | --- |
| Language/kernel | [README](../README.md), [repository architecture](REPO_ARCHITECTURE.md), [`kernel/main.frac`](../kernel/main.frac), [`runtime/abi.S`](../runtime/abi.S) | Experimental x86-64, QEMU-focused, with trusted kernel-privilege REPL/apps |
| Compiler/self-hosting | [`compiler/native/compiler.frac`](../compiler/native/compiler.frac), [`compiler/aot.frac`](../compiler/aot.frac), [build/test guide](BUILD_AND_TEST.md) | Does not yet provide a mature general-purpose high-level compiler/runtime |
| Numeric model | [mathematical foundation](MATHEMATICAL_FOUNDATION.md), [`tests/arith/vectors.txt`](../tests/arith/vectors.txt) | Normalized signed-64-bit rational pairs; bounded exactness; unusual infinity/bottom semantics |
| Numerical parity | [self-hosting and parity record](SELF_HOSTING_AND_PARITY_PLAN.md), [`tests/arith/run_native.sh`](../tests/arith/run_native.sh) | The work log documents prior hosted/native mismatches and fixes; retain a live conformance gate |
| Approximate math | [`lib/float.frac`](../lib/float.frac), [`lib/iv.frac`](../lib/iv.frac), [`lib/dd.frac`](../lib/dd.frac), [`lib/bignum.frac`](../lib/bignum.frac) | Binary64 *decoding* is not a floating-point math engine; interval division is not rigorous across zero; bignum is not arbitrary-precision signed rational arithmetic |
| FrancLite seed | [`lib/litetofrac.frac`](../lib/litetofrac.frac) | Integer infix `+ - * / ( )` translator, ~2 KiB output buffer and shared non-reentrant scratch; not a statement language |
| Graphics/UI | [`lib/ui.frac`](../lib/ui.frac), [`lib/graphics.frac`](../lib/graphics.frac), [FrancUI design](FRANCUI_DESIGN.md), [UEFI boot](../boot/uefi/README.md) | VGA-style primitives and UEFI GOP workspace, not a retained-mode window toolkit, mouse compositor, scientific charts, or GPU stack |
| Applications/IDE | [native apps guide](../apps/native/README.md), [`lib/ide.frac`](../lib/ide.frac), [`apps/native/workspace.frac`](../apps/native/workspace.frac) | Limited editor/file size and output capture; no data notebook or full IDE |
| Persistent storage | [`drivers/storage/storage.frac`](../drivers/storage/storage.frac), [release candidate](FRANCOS_V1_RELEASE_CANDIDATE.md) | FRANCFS1 has 12 slots and 2,047-byte files; not journaled or suited to datasets/model weights |
| Isolation | [`kernel/process/user_compiled.S`](../kernel/process/user_compiled.S), [`SECURITY.md`](../SECURITY.md), [release candidate](FRANCOS_V1_RELEASE_CANDIDATE.md) | Protected Ring 3 exists for a **narrow audited user-code subset**; full JIT/native app code still executes privileged |
| Networking | [`drivers/network/net.frac`](../drivers/network/net.frac), [`drivers/network/udp.frac`](../drivers/network/udp.frac), [security policy](../SECURITY.md) | e1000/IPv4/UDP/DNS foundations, no general TCP/HTTP/TLS system services |
| Franctxt | [`franctxt/README.md`](../franctxt/README.md), [`lib/franctxt.frac`](../lib/franctxt.frac), [`franctxt/__init__.py`](../franctxt/__init__.py), [`franctxt/index.js`](../franctxt/index.js) | v1 is a small declarative canonical configuration/state format, **not** a big-data format or authorization system |
| Native reproducibility | [`build/seed_sources.list`](../build/seed_sources.list), [`build/app_sources.list`](../build/app_sources.list), [`franctxt/seed.lock.franctxt`](../franctxt/seed.lock.franctxt) | Strong source/build identity foundation; does not itself guarantee correct scientific results |

**Important evidence discipline:** Older notes may say UEFI GOP visuals or later toolchain work were not implemented; newer [FrancUI documentation](FRANCUI_DESIGN.md), current source, and [self-hosting/parity plan](SELF_HOSTING_AND_PARITY_PLAN.md) should be evaluated together. An accepted demonstration or a CI run proves only the particular behavior tested on its commit. This proposal does not silently upgrade an experimental feature into a production guarantee.

## 2. Architecture and separation of responsibilities

```text
                                  PERSON / RESEARCHER
                                           |
                    +----------------------+---------------------+
                    |                                            |
             FrancLiteG applications                      FrancAI hotkey UI
             notebooks, dashboards,                       assistant / planner
             charts, maps, IDE                                    |
                    |                                authorized context / tools
                    +----------------------+---------------------+
                                           |
                            FrancLite language + typed IR
                                           |
              +----------------------------+------------------------+
              |                            |                        |
       Scientific runtime            Model/execution DAG      Research object API
       numerics, arrays,             reactive scheduling,    datasets, studies,
       solvers, estimation,           autodiff/optimization   models, evaluations
       tensors/NNs                          |                        |
              +----------------------------+------------------------+
                                           |
                         Franctxt manifest + artifact store
                   identities, schemas, provenance, histories
                                           |
                              Franc core runtime / ABI
                                           |
                        +------------------+------------------+
                        |                                     |
                 Hosted adapters                       Native FrancOS
                 macOS / Linux                         Ring 3 userland
                 files, GPU, APIs                       capabilities / IPC
                        |                                     |
                 host operating OS                   Franc kernel + drivers
```

**Design rule:** The **OS kernel** manages protection, memory, scheduling, device access, IPC, and capabilities. It must **not** contain econometric estimators, neural training loops, AI prompts, or arbitrary model logic. Scientific and AI engines are libraries/services in user space. Franctxt is a *data description/identity protocol*, not a privileged authority.

There are **two execution targets**, sharing specifications and conformance suites:

- **Hosted:** Run FrancLite, FrancLiteG, scientific libraries, and AI services on macOS/Linux first. This matters particularly for Apple Silicon development; current native FrancOS is x86-64, so native ARM64 would be a separate port.
- **Native:** Run the same portable language semantics and application objects inside FrancOS as memory management, userspace, I/O, graphics, and accelerator support mature. Record target-specific numerical and rendering differences explicitly.

### Dependency graph: what unlocks what

- Typed values, memory management, array ABI, errors, and numeric conformance unlock **every** scientific library.
- The typed FrancLite IR unlocks **model graph construction, automatic differentiation, reactive computation, and FrancLiteG**.
- Dataset storage, versioned manifests, and results objects unlock **real econometrics and empirical evaluation**.
- A proper Ring 3 capability/IPC boundary unlocks **safe native plugins, scientific apps, and native AI actions**.
- Tensor operations and accelerator APIs unlock **efficient numerical linear algebra and neural inference**; actual neural *approximations* should follow measured expensive workloads.
- An application semantic tree and authorized runtime-query API unlock **AI assistance based on more than screenshots**.

## 3. Franc core: evolve the systems and mathematical substrate

### 3.1 Typed runtime and language contracts

Specify, then implement:

- Distinct `Int`, `BigInt`, `Rational`, `BigRational`, `Decimal` (scale and rounding policy), `Float32`, `Float64`, `Complex`, `Bool`, `String`, `Bytes`, `Option`/`Missing`, `Result`/typed errors, `Vector`, `Matrix`, `Tensor`, `Table`, `Series`, and `Quantity<Unit>`.
- Versioned type/ABI layouts, alignment, ownership/lifetime and allocation rules, safe slices/views, shapes/strides, and bounds checks.
- Explicit conversion operators: rational -> float may lose information; decimal/rational -> money requires rounding policy; zero-denominator/infinity/bottom must not masquerade as observational missingness.
- Domain errors, nonconvergence, infeasible optimization, overflow, invalid units, NaN, and absent data must remain **distinguishable**.
- Reproducible evaluation modes (deterministic reductions, seeds, declared numeric backend where feasible); do not promise bit-identical results across CPU/GPU architectures without evidence.

Retain the current rational ABI for compatibility while adding **tagged or separately typed numeric objects**. Treat the current wheel-inspired exceptional arithmetic as an explicit legacy/advanced semantic domain; do not allow it to silently define float, statistics, or interval behavior. See [mathematical foundation](MATHEMATICAL_FOUNDATION.md) and [`runtime/abi.S`](../runtime/abi.S).

### 3.2 Floating point and physical machine state

- Implement IEEE-754 arithmetic and conversions (hosted first; native CPU FPU/SSE paths later) with rounding and exception semantics tested on edge cases.
- For native context switches, preserve **FPU/SIMD state** correctly (appropriate x86-64 save/restore mechanism, feature detection, task ownership); do not enable user-space vectorized numerical code before this contract exists.
- Develop scalar/reference and vectorized kernels with property tests for aliasing, alignment, tails, NaN, infinities, signed zero, overflow and underflow.
- Retain rational exactness for representable inputs; add true multiprecision when needed; never label [`lib/dd.frac`](../lib/dd.frac) a general high-precision float.

### 3.3 Linear algebra and numerical algorithms

Establish a stable `NumericBackend` abstraction:

- `dot`, matrix multiplication, transpose/views, norm, reductions, factorizations (`QR`, `LU`, `Cholesky`, `SVD`), sparse matrix formats, eigenvalue algorithms, solvers for linear/nonlinear systems.
- Prefer numerically stable least-squares solvers (QR/SVD rather than direct normal-equation inversion for general OLS).
- Return conditioning, convergence/iteration, residual norms, and error estimates, not only numeric answers.
- Start with reference CPU implementations and/or explicit hosted adapters. Compare against established reference implementations and certified values before migrating algorithms into native Franc.

**Acceptance:** Cross-target scalar semantics pass a language-neutral conformance suite; matrix kernels pass residual/conditioning tests and performance benchmarks against a stated baseline. Any acceleration path must preserve declared error contracts.

## 4. FrancLite: the general high-level language

The current [`lib/litetofrac.frac`](../lib/litetofrac.frac) is a valuable infix prototype, not a base to overload indefinitely.

### 4.1 Compiler architecture

```text
source
  -> lexer/parser -> AST
  -> name/type/unit/shape checking
  -> typed intermediate representation (IR)
  -> optimizations / dependency extraction / optional AD
  -> lowering: hosted runtime, Franc native AOT/JIT, optional backends
```

Proposed language capabilities:

- Modules/packages; functions and closures; lexical scope; structured control flow; collections, records and typed errors.
- Type inference where safe, explicit effects for I/O, nondeterminism and mutations, and scientific literals with units.
- Tables, time series, panels, spatial data, functions over arrays, model and experiment objects.
- First-class scientific notation that can lower to validated numerical APIs; user-defined domain libraries should not require compiler changes.
- A **stable FFI/adapter contract**, with precise ownership, conversion, error, and reproducibility rules.

**Illustrative future syntax (not executable):**

```franclite
study mine_costs {
    data = import.csv("production.csv")
    recovered = data.tonnes * data.grade * data.recovery
    cashflow = recovered * price - processing - energy
    regression = ols(cashflow ~ ore_grade + electricity_price, data=data)
    present regression.summary
}
```

A formula is not automatically a sound statistical design. The type checker can catch units, shapes and missing-value policies; it cannot prove causal identification.

### 4.2 Validation gates

- Parser tests; malformed code and diagnostics with stable source spans.
- Typed-IR snapshot tests; compilation reproducibility; round-trip numeric serialization.
- Host/native conformance for the supported subset and intentional feature-gated behavior for unsupported targets.
- Sandboxed execution with memory/CPU quotas for untrusted programs.

## 5. FrancLiteG: graphical applications, not a second runtime

**FrancLiteG** should be a declarative UI language/framework **implemented in terms of FrancLite objects and the Franc runtime**. [FrancUI](FRANCUI_DESIGN.md) and [`lib/ui.frac`](../lib/ui.frac) are the starting primitives, not a completed toolkit.

### 5.1 Components and render architecture

- Declarative component tree: windows, docking panels, forms, editors, lists, tables, plots, geospatial layers, 2D/3D scientific viewers, dialogs, accessibility metadata.
- Layout: constraints/flex/grid, text shaping, clipping, scrolling, focus/navigation, high DPI, event routing, input-method handling, keyboard shortcuts, undo/redo.
- Retained scene graph, incremental layout/drawing invalidation, fallback software renderer; later GPU-backed renderer with feature parity tests.
- Typed **state bindings** connect a component to a model object, not to arbitrary pixel positions.
- Semantic UI tree exposes roles, labels, selected data objects and available actions; screenshot/framebuffer context is complementary, not primary.

**Illustrative future syntax (not executable):**

```franclite
app MineWorkbench {
    state case = open_study("copper-case")
    window "Copper Mine" {
        sidebar {
            number "Ore grade" bind case.grade
            slider "Recovery" bind case.recovery
        }
        tabs {
            chart case.sensitivity
            map case.water_constraints
            table case.profit_forecast
        }
    }
}
```

### 5.2 Application contracts

- `AppManifest`: required permissions, provided views/commands, dependencies, data schemas, settings/migrations.
- `ViewState`: current project/object selections, active viewport, filter, and rendered semantic relationships.
- `Action`: typed inputs, side-effect category, precondition, authorization requirement, result schema, undo possibility.
- Normal application events can trigger reactive graph invalidation; never imply an AI may bypass normal user permissions to call them.

**Acceptance:** A visually substantial scientific app runs hosted, is keyboard-usable, reports semantic context, and updates plots after parameter changes without full recomputation. Native renderer parity is a later gate.

## 6. Data, units, and scientific model objects

The science stack needs one composable definition of **scientific objects**, not one custom format per discipline.

| Object | Required semantics |
| --- | --- |
| `Quantity` | magnitude, unit, numeric type, significant-figure/measurement metadata where applicable |
| `Dataset/Table` | schema, missingness, categories, partitions/chunks, immutable source identity |
| `TimeSeries/Panel` | frequency, timezone/calendar, entity keys, sampling/revision/vintage semantics |
| `GeoData` | coordinates/CRS, geography/boundary versions, spatial join provenance |
| `Model` | equations/functions, parameter schema, assumptions, backend, numerical settings |
| `Experiment/Run` | dependency identities, execution target, environment, random seed, results |
| `Prediction` | model version, prediction issuance time, forecast horizon, frozen inputs |
| `Observation` | measured result, capture time, source, units, uncertainty and correction history |
| `Evaluation` | matched prediction/observation IDs, residuals, metrics, evaluation protocol |

### 6.1 Storage and interoperability

- Replace/augment FRANCFS1 for research with scalable files, transactional metadata, integrity checks and recoverability. Keep old files/migration tools; do not assume the 12-slot source store can scale.
- Use separate **immutable artifact blobs** (tables, Arrow-compatible arrays, model weights, outputs) and **small canonical manifests** (Franctxt or schema-specific metadata).
- Study [Apache Arrow's columnar format and C Data Interface](https://arrow.apache.org/docs/format/CDataInterface.html) for efficient interchange; hosted analytical engines can be adapters, not mandatory permanent authorities.
- Optional integrations should preserve input versions and semantics (e.g., vintage dates for revised economic series, boundary versions for geographic joins).
- Network import should verify transport security/authentication as appropriate, checksum the **actual returned bytes**, store retrieval metadata, and separate raw downloads from transformed research datasets.

### 6.2 Dimensional and semantic safety

Unit checking can catch `tonnes + dollars` and `m3/s + acre-ft` without conversion; it cannot infer that a legally recorded water right is physically available water. Model metadata must distinguish **physical observation**, **legal entitlement**, **estimate**, **assumption**, and **counterfactual**.

## 7. Franctxt 2: canonical research-state protocol

**Preserve Franctxt v1.** It already specifies ASCII canonicalization, normalized rational fields, a `franctxt/1` domain-separated SHA-256 identity, parent references, and nonexecuting parsing across native Franc/Python/Node. See [specification](../franctxt/README.md), [cross-language tests](../franctxt/tests/test_conformance.py), and [native adapter](../lib/franctxt.frac).

A future **Franctxt 2** must be a separately versioned specification and set of implementations. It should be **declarative, nonexecuting, and insufficient by itself to grant permissions**.

### 7.1 Proposed schema features

- Bounded canonical nested records, arrays, maps, typed references, content hashes, schema versions, and explicit unknown-field policy.
- Numeric types: `rational`, `decimal`, `float-bits` (if needed), units and tagged missing/error types; define canonical NaN/-0 behavior rather than depending on locale or host repr.
- A deterministic identity formula with **new version/domain separation**, explicit encoding and canonical ordering; no v1 identity reinterpretation.
- References to external immutable artifact blobs with verified byte hashes, sizes, media/schema types, and optional chunked/Merkle structures for large data.
- Content identity separate from creator identity, authenticity, scientific correctness, and trust.
- Versioned migration tooling, portable schema conformance, and malformed/adversarial parser tests.

### 7.2 Canonical research records

Suggested object graph:

```text
SourceArtifact -> DatasetVersion -> Transformation -> ModelSpec
                                            |              |
                                            +----> Run -----+
                                                     |
                               Prediction (issued/frozen BEFORE observation)
                                                     |
                                        Observation (measured later)
                                                     |
                                   Evaluation / residual metrics
                                                     |
                             ModelRevision / optimization / explanation
```

Give each object an identity and typed cross-references. Track the difference between a **historical graph** (immutable events/lineage), a **computational dependency graph** (recalculation), and an **automatic differentiation graph** (derivatives). Do not conflate them.

**Conceptual manifest only; NOT valid Franctxt v1 syntax:**

```text
franctxt 2
object.kind = "evaluation"
object.id = sha256:...
model.ref = sha256:...
prediction.ref = sha256:...
observation.ref = sha256:...
error.signed = -1/5
error.unit = "tonne"
numeric.mode = "exact-rational"
evaluation.method = "observed-minus-predicted"
```

### 7.3 AI and UI context through Franctxt

Represent **authorized context references**, not a limitless memory dump: active app and selection; relevant model identities; available tools; open problems; referenced documents; runtime errors and diagnostics; semantic UI nodes. The context broker resolves them, enforces data minimization and authorization, and can attach screenshots when needed.

**Security invariant:** A Franctxt field saying `permissions = ["write"]` grants *nothing*. A kernel/user-space security broker must independently validate the authenticated principal, scoped capability, resource, and operation at the moment of execution.

**Acceptance:** New v2 documents round-trip canonically across at least two independent implementations; v1 parsing and identity tests remain untouched; forged references, stale capability descriptors and hostile nested objects cannot trigger execution or permission elevation.

## 8. Econometrics as a native, validated scientific library

The desired endpoint is **owning implementation and interfaces** where worthwhile, not merely wrapping another product indefinitely.

**Proposed capability sequence:**

1. Descriptive statistics, exact vs approximate aggregation, weighted estimates, distribution functions, tests.
2. Stable OLS/WLS using QR/SVD where warranted; robust/heteroskedasticity-consistent inference; diagnostics, leverage, ill-conditioning and rank-deficiency handling.
3. Panel/time-series structure, lag operators, fixed effects, clustered/HAC covariance estimators, stationarity tests, ARIMA-like models.
4. Instrumental variables, GMM and constrained optimization; multi-equation systems.
5. Modern causal-inference estimators with explicit estimands, identification assumptions, and sensitivity diagnostics.
6. Economic forecasting, scenario simulation, regional/resource-economics libraries and spatial modeling.

**Acceptance criteria for each estimator:** Formal input contract; numerical/reference tests (including difficult cases); convergence/error diagnostics; testable statistical definitions (degrees of freedom, weighting and standard-error variants); reproducible example; and parity checks against reputable external implementations. **NIST Statistical Reference Datasets** provide certified statistical test cases: https://www.nist.gov/itl/sed/products-services/statistical-reference-data-sets-strd .

Maintain a strict distinction between **statistical association**, **causal identification**, **physical laws**, and **scenario assumptions**. No language feature or AI summary should blur these.

## 9. Physics, chemistry, hydrology and integrated resource economics

Build **shared model/solver interfaces** first; prioritize domains that matter to real projects.

### 9.1 Shared physical model protocols

- Parameter and state vectors with units; initial/boundary conditions; conservation laws and constraints.
- ODE/PDE/DAE solvers as appropriate; stiff and nonstiff methods, sparse Jacobians, convergence metrics.
- Model stepping, checkpoints, deterministic replays when feasible, event handling, external solver/coupled simulation adapters.
- Uncertainty propagation, sensitivity analysis and calibration.
- Track versioned scientific data assumptions, domain validity and measurement quality.

Study the **Functional Mock-up Interface (FMI) 3.0** model exchange/co-simulation standard for interoperability: https://fmi-standard.org/docs/3.0/ .

### 9.2 Resource-economics priorities

**Mining/processing:** ore mass and grade, material balances, recovery, throughput, energy intensity, reagent usage, water demand, costs, CAPEX/OPEX, commodity prices, discounting.

**Water/hydrology:** flow/discharge measurements, diversions, groundwater, watershed geography, allocations vs actual water availability, seasonal and regulatory constraints.

**Energy:** demand and generation, thermodynamic/efficiency models, tariffs, price forecasting, plant constraints.

**Chemistry:** reaction equilibrium/kinetics, aqueous chemistry, treatment and processing pathways, with error-controlled domain models.

The initial scientific-reference/adapter targets can include **USGS MODFLOW 6** (https://www.usgs.gov/software/modflow-6-usgs-modular-hydrologic-model), **USGS PHREEQC** (https://www.usgs.gov/software/phreeqc-version-3), and other established numerical engines. The goal is to reproduce selected capabilities *after* validated wrappers and reference cases exist, not casually reimplement mature geochemistry or groundwater solvers without a verification suite.

## 10. Graph computation, differentiation and optimization

**This is the most immediately reusable "neural-adjacent" foundation**. It is useful even if no neural network is ever trained.

### 10.1 Three related but distinct graphs

1. **Dependency/execution graph:** what must recompute when a dataset or parameter changes; can cache unaffected pure results and drive FrancLiteG views.
2. **Differentiation graph:** how gradients/Jacobians are calculated for differentiable operators (forward/reverse mode, custom derivatives, differentiation through solvers when valid).
3. **Historical provenance DAG:** immutable lineage, versions, execution environment, source identities, and audits.

Share stable object identifiers and schemas, not necessarily identical in-memory graphs or lifecycles.

### 10.2 Execution engine

- Nodes declare shapes, dtypes, units, purity/effects, backend requirements, caching rules and numeric tolerances.
- Invalidate only downstream dependent nodes; never cache nondeterministic/external effects without explicit policies.
- Optimization API exposes objectives, parameters, constraints, gradients or derivative-free methods, tolerances and stopping conditions.
- Non-differentiable, stochastic, discrete and discontinuous operations must be explicitly declared; do not claim universal gradients.
- Profile first: optimize data movement and reuse, CPU vectorization and matrix kernels before considering neural substitution.

**Acceptance:** Changing one FrancLiteG parameter recomputes only dependent pure nodes, update order is deterministic where promised, and an autodiff example matches symbolic/finite-difference checks within declared tolerances.

## 11. Neural computation: an optional but useful scientific backend

Native neural-network math should **build on** FrancTensor/arrays, numerical kernels, model objects, graph execution and automatic differentiation.

### 11.1 Distinguish three promises

- **Fast tensor operations:** kernels, SIMD and GPU backends can accelerate ordinary scientific computation *without a neural network*.
- **Learned modeling:** neural inference/training can represent flexible relationships and residual corrections.
- **Surrogate models:** a learned approximation may replace an expensive repeated simulation within a documented, validated input domain.

A neural network is rarely an improvement over an ordinary scalar arithmetic instruction. Surrogate training/validation has a cost, and learned approximations introduce errors.

### 11.2 Safe surrogate policy

A replacement candidate must carry: source solver/model ID, training data/vintages, input domain, split strategy, validation metrics (including difficult or shifted inputs), error policy, numerical backend, version, and expiration/revalidation requirements.

- Never silently replace a scientific reference solver for publication-grade or safety-sensitive outputs.
- Mark results as `reference`, `numerical`, or `learned-surrogate`; carry accuracy evidence separately.
- Fall back outside validated bounds; conduct periodic reference checks and record disagreements.
- Compare **total** cost including training, inference, validation, data movement and error consequences.
- Use independent held-out and prospective data. Avoid contamination from observations not available when the prediction was issued.

[ONNX Runtime's execution-provider architecture](https://onnxruntime.ai/docs/reference/high-level-design.html) is a useful external reference for partitioning computational graphs across hardware backends. It is **not** a claim of native FrancOS ONNX support.

## 12. Exact empirical residuals, numerical uncertainty and model evaluation

A core workflow is **predict -> freeze prediction -> observe -> calculate exact discrepancy where possible -> evaluate -> improve -> validate again**.

### 12.1 Definitions

For recorded prediction `p` and observed value `y`:

- Signed residual: `e = y - p`.
- Absolute error: `|e|`.
- Squared error: `e^2`.
- If `y != 0`, absolute relative error: `|y-p| / |y|`.
- MAE: `(1/n) sum |e_i|`; MSE: `(1/n) sum e_i^2`; RMSE requires square root and may be approximate.
- Bias: mean signed residual; calibration/coverage requires additional probabilistic modeling.

**Example:** `p = 117/10` tonnes, `y = 23/2` tonnes, so `e = -1/5` tonne exactly; absolute relative error = `2/115`. Those are exact *computations over the recorded values*, provided they are encoded exactly and arithmetic fits. They do **not** prove the physical measurement has zero uncertainty or the model generalizes to future observations.

### 12.2 Engineering rules

- Persist prediction identity, creation time, horizon, units, model/code hash, input snapshot, and version **before** the observation; never retroactively revise historical forecasts.
- Persist raw observations and measurement method/uncertainty; corrections create new linked versions.
- For bounded rationals, detect overflow; escalate to big-rational or report failure without silently substituting zero/bottom.
- Separate measurement uncertainty, discretization/solver error, statistical predictive uncertainty, and exact representation/rounding error.
- Keep model assessment out-of-sample; compare baseline and revised models on the same held-out or prospective observations.

### 12.3 AI's role

AI can propose diagnostic tests, classify residual patterns as hypotheses, draft FrancLite adjustments, and request authorized comparisons. **Franc's verified computation** produces numerical outputs. The user or an independently validated protocol decides whether a model revision is acceptable. Feature attribution or an AD gradient is not a causal proof.

## 13. FrancAI: a first-class, unprivileged runtime service

**Goal:** Press a hotkey from any supported FrancLiteG/FrancOS application and ask a local assistant about the current work. It should understand documentation, authorized runtime/application state, selected chart objects, dataset/model relationships, recent errors, and available actions.

### 13.1 Proposed architecture

```text
hotkey -> assistant overlay
        -> context broker (documentation + semantic UI + selected runtime objects)
        -> local model inference process
        -> plan / structured tool requests
        -> capability broker (principal, resource, effect, approval, quota)
        -> user-space tools -> results -> audit/provenance -> UI update
```

- **Context sources:** documentation index, exact version of language/runtime, system/service descriptions, active application's semantic tree, selected objects, error/log spans, permitted project files, relevant Franctxt links; screenshot only when semantic context is insufficient.
- **Actions:** query model, inspect data, run read-only analytics, generate code in a draft buffer, create an isolated visualization, propose experiment changes, request approval for persistent writes.
- **Local-first model:** hosted on macOS/Linux initially; native Franc inference only when user-space memory, storage, tensor kernels and resource scheduling support it.
- **Attribution:** show which tool calls executed and their returned artifact identities; preserve model response separately from verified numerical results.
- **UI:** quick overlay, explain current selection, produce inspectable commands, preview diffs, allow undo where supported.

### 13.2 Security invariants

- Run the model **outside Ring 0**; no kernel/JIT dictionary pointers, unbounded physical-memory reads, or privileged syscalls.
- Capabilities are checked **at the action boundary**, not inferred from prompts or a document's purported permissions.
- Treat external docs, datasets, web pages, source comments, retrieved text and model outputs as **untrusted input**; prompt injection can occur through any of these.
- Separate read-only analysis from write/system operations; require explicit approval or a narrow, revocable scope for persistent changes.
- Bound CPU/memory/time, filesystem and network scope; log authorizations and denials; do not expose secrets through the context broker.
- Generated code executes in an isolated sandbox/user process with explicit resource grants, never through the privileged REPL.
- Denied actions must fail closed; a malicious document cannot promote itself from context into instruction authority.

The current [security policy](../SECURITY.md) and [restricted CPL3 admission code](../kernel/process/user_compiled.S) show why **general-purpose Ring 3 userland plus a capability broker** is a prerequisite for a native AI operator. OWASP's [excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) and [prompt-injection guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) are threat-model references.

**Acceptance:** A local assistant can inspect a selected model and explain an error from structured context; can run a permitted read-only diagnostic; cannot mutate persistent data or read unauthorized project material; malicious context fixtures and attempted privilege escalation are rejected; every executed tool call is auditable.

## 14. The native FrancOS convergence track

The native OS should remain a first-class long-term goal without blocking early scientific use.

### Required OS foundations

1. General isolated Franc user processes beyond the current sealed template; syscall ABI and stable capability handles.
2. Scalable virtual/physical memory, allocation, copy-on-write/shared memory where useful, safe cleanup, fault containment and per-process stacks.
3. Correct x86-64 integer and FPU/SIMD context saving during scheduling; tested CPU-feature detection.
4. Real filesystem/storage with crash recovery, large files, directories and checksums; explicit migration from FRANCFS1.
5. Proper I/O and secure networking (or a deliberately documented offline-only design); timer/event scheduling and bounded IPC.
6. Application input, font/text, windowing/compositing, screenshots/accessibility, CPU rendering first, graphics acceleration later.
7. Trusted boot/update/package/signature policy as appropriate, independent of bare hashes.
8. Portable architecture boundary; x86-64 native first, ARM64/Apple Silicon native only as an explicit later port.

Preserve the source-identity and historical-stage structure described in [repository architecture](REPO_ARCHITECTURE.md). Avoid breaking [`build/seed_sources.list`](../build/seed_sources.list), [`build/app_sources.list`](../build/app_sources.list), existing [QEMU acceptance](BUILD_AND_TEST.md) and parity tests during refactors.

**Important:** "AI native to runtime" means a **first-class service API** with documented isolation and semantics, not AI training inside the kernel.

## 15. First flagship application: Resource Economics Laboratory

A single end-to-end application should validate the architecture more effectively than isolated demos.

### Example: copper mining operation and water-energy constraints

**Inputs:** ore tonnage/grade, recovery assumption, process chemistry assumptions, water intensity/availability, energy intensity and price, labor/OPEX/CAPEX, commodity price, discount rate, observational dates.

**Modules:**
- Physics/process: throughput, material/energy/water balances.
- Chemistry: recovery/treatment sensitivity, optionally through external validated engines.
- Economics: cash flow, NPV, cost curves, econometric estimators or scenarios.
- FrancLiteG: editable model panels, timeline, scatter/residual charts, uncertainty bands, project map.
- Franctxt: dataset and model version identities, simulation settings, prediction/observation/evaluation records.
- FrancGrad/optimizer: sensitivities and feasible configurations, with constraints.
- FrancNeural (optional): surrogate only if a measured slow simulation and quality gate justify it.
- FrancAI: authorized inquiry and diagnostic assistance.

**Acceptance journey:** import versioned data -> open research study -> edit an assumption -> recompute affected graph nodes -> view charts -> save frozen prediction -> enter later observation -> compute exact representable residual -> compare versions out-of-sample -> ask AI to diagnose -> run an authorized test -> preserve replayable result and full audit. Reopen after restart and reproduce all deterministic claims within documented tolerances.

Start with a **toy, explicit, auditable** resource model; only label an output as technically defensible after its physical and economic assumptions are validated.

## 16. Roadmap: engineering milestones and release gates

These milestones are **dependency-ordered, not promises of calendar dates**. Work can proceed in hosted/native parallel tracks when semantics are pinned and conformance tests exist.

| Phase | Objective | Concrete deliverables | Hard exit gate |
| --- | --- | --- | --- |
| **P0 — Baseline and specifications** | Protect existing work | Current source/test inventory; numerical/type/ABI design notes; hosted/native compatibility policy; scope/risks | Current native build/QEMU/arithmetic/toolchain checks retained; claims reconciled with source |
| **P1 — Scientific primitives** | Make Franc useful for real numbers and arrays | Typed scalar/error model, F64, dynamic allocation/arrays, matrix kernels, units | Reference numerical tests, cross-target conformance for implemented subset, memory safety tests |
| **P2 — FrancLite language** | Usable general programming | Lexer/parser/AST, typed IR, functions/modules/data structures, source diagnostics, backend abstraction | Run a real dataset analysis and validated OLS program on hosted target |
| **P3 — Research object model and Franctxt 2** | Versioned, portable work | Artifact storage, datasets, immutable manifests, model/run/prediction/observation IDs, migrations | Canonical cross-language IDs; replay deterministic demo; no v1 breakage |
| **P4 — FrancLiteG** | Professional interactive software | Components, reactive bindings, tables/plots, app lifecycle, semantic UI tree | Complete keyboard-accessible research workbench; reactive-update performance gate |
| **P5 — Econometrics and cross-domain science** | Real scientific work | Statistical library; physical quantities; solver adapters; mining/water/energy example | Certified statistical tests and physically meaningful benchmark examples |
| **P6 — Differentiable/adaptive computation** | Shared mathematical optimization | Dependency DAG, AD, optimizer, tensor kernels, optional NN inference/training and surrogate registry | Sensitivity correctness + optimization improvement + surrogate accuracy/cost gate |
| **P7 — FrancAI hosted integration** | Context-aware help under control | Local model, hotkey UI, context broker, versioned tools, capability service, audit | Read-only live assistance, safe draft/test workflow and adversarial permission tests |
| **P8 — Native convergence** | Move useful ecosystem into FrancOS | Full isolated userland, scalable storage, FPU/SIMD state, UI, IPC/network, native services | Same flagship study runs in native QEMU FrancOS with stated feature parity |
| **P9 — Daily driver/portability** | Make it sustainable as a personal system | Real hardware support, performance, recovery, updates, optional ARM64, polished apps | Repeated daily personal use; reliability, backup/restore and safety criteria met |

### First incremental slices (do not start everything at once)

- **Slice A:** An explicit `Float64` + typed `Result` path and a tiny shape-checked vector/matrix object, with test vectors and no OS semantic regression.
- **Slice B:** FrancLite lexer/parser/typed IR for variables, functions and numeric expressions; lower to a minimal hosted runtime.
- **Slice C:** Import CSV + table columns + an OLS reference implementation with residual diagnostics and a NIST comparator.
- **Slice D:** A v2 research manifest prototype that hashes dataset/model/result identities and freezes a prediction before observation.
- **Slice E:** One FrancLiteG interactive regression/residual view, connected to recomputation dependencies.
- **Slice F:** A local AI **read-only** context/query prototype against the same model/semantic tree, with a denied-write test.
- **Slice G:** Expand native Ring 3/runtime/storage enough to port one slice, preserving exact tests.

Each slice should produce a runnable, independently verified artifact before another large abstraction is introduced.

## 17. Verification and quality gates

The existing project's discipline of validating the **actual guest** should continue. See [build/testing](BUILD_AND_TEST.md), [architecture verification](REPO_ARCHITECTURE.md), [arithmetic conformance](../tests/arith/vectors.txt), [Franctxt tests](../franctxt/tests/), and [QEMU suites](../tests/).

**Every significant feature should declare:**

- **Contract:** types, units, precision/error mode, effects, permissions, supported targets.
- **Correctness:** property tests, reference cases, boundary cases, malformed input and stress tests.
- **Provenance:** source/implementation version, data hashes, configuration, seeds, runtime details.
- **Performance:** baseline CPU, input size, elapsed time, memory, data movement, repeated-run variance, and accuracy tradeoff.
- **Resilience:** crash recovery, failure modes, cancellation, partial writes and resource exhaustion.
- **Security:** effective privilege boundary and negative tests, especially around AI-generated code and data imports.
- **Usability:** one real user journey, error feedback, recoverability, keyboard operation, semantic context.

### Scientific gates

- **Statistics:** NIST certified regression/statistics cases plus independently implemented comparators; explicitly document tolerance.
- **Numerical:** verify stable factorizations, residual norm, condition number awareness, convergence and ill-conditioning.
- **Physics/chemistry:** conservation laws, benchmark solutions, domain validity, units, solver convergence and uncertainty.
- **Differentiation:** symbolic/finite-difference cross-checks, non-differentiable case policy.
- **Neural:** training/validation separation, drift/out-of-domain checks, fallback, and benchmarked total compute cost.
- **Empirical predictions:** freeze prior to observation, evaluate prospectively or on held-out data; never present retrospective fit as prospective forecast skill.

### Evidence classification

Use the words **implemented**, **source-reviewed**, **CI-tested**, **QEMU-tested**, **validated against reference**, **experimental**, **proposed** with their precise meanings. Avoid announcing an entire domain "complete" when one demo passes.

## 18. Risks, decisions and non-goals

| Risk | Mitigation |
| --- | --- |
| Overbuilding the OS before using it | Host the scientific environment first and keep native parity as a separate track |
| Multi-language/runtime drift | One typed FrancLite IR, versioned ABI, shared conformance suite and explicit target differences |
| Rational overflow or invalid interval proofs | Explicit numeric types, big arithmetic where needed, rigorous error semantics and reference tests |
| Scientifically incorrect results | Certified datasets, benchmark models, peer-reviewable definitions and visible uncertainty |
| Franctxt becoming a database or policy engine | Keep it canonical/typed/identity-oriented; put blobs in artifact store and authority in OS broker |
| UI becoming a collection of bespoke renderers | Declarative components, retained scene graph and semantic application protocol |
| Neural acceleration not actually helping | Performance gate and error gate; ordinary algorithm/cache/GPU paths first |
| AI prompt injection/overprivilege | Ring 3 isolation, per-tool capability validation, approvals, read-only defaults and adversarial tests |
| Unsafe data migrations and power loss | Transactional writes, checksums, recovery plans, migrations and cold-reboot tests |
| Dependency/licensing conflicts | Record license and provenance; prefer maintainable APIs and independently validated ports; audit GPL obligations |
| Too many half-built subsystems | One flagship workload and incremental, acceptance-gated milestones |

**Non-goals for initial versions:** Reimplement every econometric estimator, prove all physical models correct, make every calculation differentiable, replace scalar arithmetic with neural nets, execute arbitrary AI-generated code in Ring 0, run an LLM inside the kernel, or promise full hardware compatibility before evidence.

## 19. Project governance, documentation and contribution policy

The ecosystem remains **open source**; personal usefulness is the primary product metric.

- Keep small, reviewable changes and verified rollback paths. Do not rewrite immutable historical snapshots or release tags.
- Make stable public contracts for `NumericValue`, `Tensor`, `Model`, `Dataset`, `ComputationNode`, `ViewState`, `FranctxtRef`, and `Capability` before promising broad integrations.
- Maintain ADRs (architecture decision records) for choices such as numeric ABI, v2 canonicalization, data layout, backend selection, and native vs hosted priorities.
- Maintain a per-subsystem capability matrix: **proposed / prototype / tested hosted / tested native-QEMU / validated reference / production-eligible**.
- License-review borrowed code and examples; Franc's [MIT license](../LICENSE) does not automatically make third-party libraries permissive.
- Prefer explicit, documented extension points so contributors can add statistical estimators, chemistry solvers, UI widgets, importers or AI tools without forked runtimes.
- Evaluate progress by **real, repeatable research tasks** and by whether new work adds reusable capabilities to the ecosystem.

## 20. What success looks like

The decisive milestone is not merely that FrancOS boots on a physical computer, or that it can run a neural network. It is that the owner can conduct an actual resource-economics study, inspect and adapt the calculations down to the relevant implementation layer, build a sophisticated native-feeling UI, record predictions and observed outcomes, validate numerical and statistical claims, ask a locally hosted AI to perform authorized diagnostics, and replay the study later.

At that point the project is simultaneously:

- an **operating system** with controlled processes, storage, graphics and services;
- a **language ecosystem** (Franc, FrancLite, FrancLiteG);
- a **scientific runtime** (numerics, econometrics, physics/chemistry, simulation, optimization, neural tools);
- a **research memory and verification system** (Franctxt, immutable artifacts, prediction/residual lineage);
- an **intelligent workstation** (FrancAI with authorized context and action);
- and a **personally owned, openly extensible laboratory** that improves as new research methods and applications are built.

The distinguishing value is not a claim that no existing software can do these things. It is **end-to-end ownership, a shared mathematical/data/application model, reproducible research state, and freedom to evolve the entire toolchain**.

---

## Appendix A. Repository evidence index

All links below point to source or documentation present at the reviewed baseline; they are citations for the **starting state**, not future-feature evidence.

1. [Overview, architecture and current features](../README.md)
2. [Canonical repository subsystem layout](REPO_ARCHITECTURE.md)
3. [Current native compiler](../compiler/native/compiler.frac)
4. [Native kernel entry/workspace](../kernel/main.frac)
5. [Current rational ABI and primitives](../runtime/abi.S)
6. [Mathematical contracts and limits](MATHEMATICAL_FOUNDATION.md)
7. [Parity/self-hosting implementation plan](SELF_HOSTING_AND_PARITY_PLAN.md)
8. [Arithmetic conformance corpus](../tests/arith/vectors.txt)
9. [Float64 bit decoding (not arithmetic)](../lib/float.frac)
10. [Interval arithmetic with current limitation](../lib/iv.frac)
11. [Two-component rational-sum helper](../lib/dd.frac)
12. [Current FrancLite infix translator](../lib/litetofrac.frac)
13. [FrancUI design](FRANCUI_DESIGN.md) and [UI primitives](../lib/ui.frac)
14. [UEFI GOP/boot contract](../boot/uefi/README.md)
15. [App and IDE inventory](../apps/native/README.md) and [source editor](../lib/ide.frac)
16. [FRANCFS1 source store](../drivers/storage/storage.frac)
17. [Experimental restricted Ring 3 compiler admission](../kernel/process/user_compiled.S)
18. [Security policy/known trust boundaries](../SECURITY.md)
19. [Franctxt v1 specification and build authority](../franctxt/README.md)
20. [Franctxt cross-language conformance](../franctxt/tests/test_conformance.py)
21. [Native app bundle manifest](../build/app_sources.list)
22. [Native build and QEMU test procedures](BUILD_AND_TEST.md)
23. [Experimental release candidate and limits](FRANCOS_V1_RELEASE_CANDIDATE.md)

## Appendix B. External standards and scientific references (design inputs, not Franc features)

- [Apache Arrow — C Data Interface](https://arrow.apache.org/docs/format/CDataInterface.html): interoperable, typed columnar data.
- [Functional Mock-up Interface 3.0](https://fmi-standard.org/docs/3.0/): model exchange and coupled simulation.
- [NIST Statistical Reference Datasets](https://www.nist.gov/itl/sed/products-services/statistical-reference-data-sets-strd): certified statistical correctness benchmarks.
- [USGS MODFLOW 6](https://www.usgs.gov/software/modflow-6-usgs-modular-hydrologic-model): groundwater numerical modeling.
- [USGS PHREEQC](https://www.usgs.gov/software/phreeqc-version-3): aqueous geochemistry reference.
- [ONNX Runtime architecture](https://onnxruntime.ai/docs/reference/high-level-design.html): graph partitioning and execution-provider ideas.
- [OWASP Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) and [LLM prompt-injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html): autonomous-tool security boundaries.

**Maintenance note:** Revisit proposed interfaces and roadmap phase gates as actual working research programs expose weaknesses; update this document by new reviewed commits, rather than treating the initial conceptual design as immutable.
