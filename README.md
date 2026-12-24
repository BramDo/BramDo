# Hi, I'm Bram 👋

📍 Utrecht, the Netherlands | ⚛️ Quantum computing | 🧪 Reproducible research | 📚 Qiskit Advocate

I build and document quantum-computing experiments that test where real quantum hardware can reach a useful answer sooner than a declared classical workflow with the evidence, limitations, and claim boundaries kept visible.

## Start Here

- ⚡ **[Pro Student Quantum Advantage List](https://github.com/BramDo/pro-student-quantum-advantage-list)** — the central, open evidence register for my student-scale quantum experiments, timing comparisons and diagnostic results. Every entry records the hardware route, classical baseline, timing definition, uncertainty, and the exact boundary of the claim.

<!-- advantage-list:start -->
### Current projects in the evidence register

8 active project reports, including diagnostic results and execution-metric comparisons with explicit limits.

| Project | Scale | Primary quantum timing | Classification |
|---|---:|---:|---|
| [1D Fermi-Hubbard](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/fermi-hubbard-120q.json) | 120 qubits / 60 sites | 33.148928 s | Local time-to-answer separation |
| [SU(2) hadron dynamics](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/su2-hadron-120q.json) | 120 qubits / 60 sites | 1.425408 s | Paper-aligned local separation |
| [Operator Loschmidt Echo Q80](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/operator-loschmidt-echo-q80.json) | 80 qubits | 328 s | Local runtime lower bound |
| [Random Graph Sampling](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/random-graph-sampling-70q.json) | 70 qubits | 19 s | Diagnostic only |
| [Floquet-Ising 51q](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/floquet-ising-51q.json) | 51 qubits | 41 s | Partial task-specific time-to-signal advantage of 8.93x; accuracy is not matched |
| [2D Hubbard Nighthawk](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/fermi-hubbard-2d-nighthawk-72q.json) | 72 qubits / 36 sites | 7 s | Local execution-metric ratio; accuracy unvalidated |
| [Nighthawk RCS](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/nighthawk-rcs-61q.json) | 61 qubits | 19 s | Local execution-metric ratio; process fidelity unvalidated |
| [XXZham](https://github.com/BramDo/pro-student-quantum-advantage-list/blob/main/entries/xxzham-80q.json) | 80 qubits / 80 sites | 13.4544 s (Chicago) · 76 s (Kingston) | Local execution metrics · Nighthawk vs laptop Majorana and MPS |

Timing scopes differ by project. Each linked record states the clock scope, classical baseline, accuracy limits and source checkpoint.

Register version 1.4.0; evidence through 2026-12-23; synchronized 2026-12-24.
<!-- advantage-list:end -->

## What Connects These Projects

- A real quantum-hardware execution rather than simulation alone.
- A named classical competitor aimed at the same declared task or observable.
- Separate timing scopes for QPU execution, cloud workflow, and local classical computation.
- Archived circuits, settings, job identifiers, results, and analysis artifacts.
- Explicit accuracy, convergence, finite-sample, and scaling limitations.
- Claims that become weaker when the evidence is not matched — never stronger.

## Contribute or Challenge a Result

The list is designed as an open target. A faster tensor-network contraction, better use of symmetry, stronger GPU implementation, or improved analysis should update the comparison.

- 📋 [Browse the current entries](https://github.com/BramDo/pro-student-quantum-advantage-list#current-entries)
- ➕ [Add or challenge an entry](https://github.com/BramDo/pro-student-quantum-advantage-list#add-or-challenge-an-entry)
- 🌐 [Read the public Edukaizen version](https://edukaizen.nl/pro-student-quantum-advantage-list/)

## More Quantum Work

- 🧮 [Hartree-Fock computational chemistry](https://github.com/BramDo/Hartree_fock)
- 🧪 Reproducible Qiskit notebooks, educational models, and hardware-validation experiments across my repositories.
- ✍️ Project explanations and quantum-computing articles on [Edukaizen](https://edukaizen.nl/).

## More Software & ICT

Alongside quantum research, I work on web platforms, developer tools, APIs, and AI-assisted applications.

- 🌐 **[Edukaizen](https://github.com/BramDo/edukaizen)** — custom WordPress themes, plugins, development tooling, and documentation for the Edukaizen platform.
- 🧰 **[qcapi](https://github.com/BramDo/qcapi)** — a lightweight Python client and CLI for testing IBM Quantum Runtime REST endpoints without loading the full Qiskit SDK.
- 📊 **[QGraph Scout](https://github.com/BramDo/qgraph-scout)** — a dependency-free public results site with compact, sanitized summaries from a hardware-verification project.
- 🟡 **[Quantum Gold 24q](https://github.com/BramDo/relativistic-gold-24q)** — a reproducible 24-qubit electronic-dynamics experiment in elemental gold with classical validation and archived hardware evidence.
- 🌌 **[HaPPY Gravity Quantum Advantage](https://github.com/BramDo/happy-gravity-quantum-advantage)** — gravity-inspired dynamic HaPPY-circuit research with explicit classical baselines and strict quantum-advantage claim boundaries.

## Connect

- 🌐 [Edukaizen](https://edukaizen.nl/)
- 💼 [LinkedIn](https://www.linkedin.com/in/bram-dobbelaar-50100921/)

> Open to constructive challenges, stronger classical baselines, and collaborations that make quantum results easier to verify.

