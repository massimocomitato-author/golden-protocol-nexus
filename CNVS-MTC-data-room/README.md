# CNVS MTC Data Room

**CNVS MTC Data Room** contains the Monte Carlo Test Suite, executable evaluation environments, figures, reports, and provenance material for the **Closed Native Verification Systems (CNVS)** framework.

Author: **Massimo Comitato** Repository scope: **CNVS, Monte Carlo Test Suite: Executable Validation Report, Monte Carlo simulations, executable structural tests, interactive dashboards, figures, outputs, and provenance records.**

---

## Purpose

This repository documents the numerical, projective, interactive, and executable evaluation layer of the CNVS framework.

The MTC suite is designed to evaluate the operational behavior of CNVS under explicit formal assumptions, including:

- critical fragmentation cardinality `m`;
- adversarial verifier fraction `q`;
- residual min-entropy margin `h_min`;
- hidden invariant binding `C_int`;
- topological refresh;
- Global Veto;
- executable separation between local admissibility and global validity.

  The suite also includes a dedicated repository of engineerable prototypes in the `python/protocol_engineering_tests/` directory.

The tests do **not** replace the formal proof of the CNVS theory and do **not** establish unconditional security. They provide numerical, projective, and executable support under the stated CNVS assumptions.

---

## Repository Structure

```text
cnvs-mtc-data-room/
├── README.md
├── LICENSE-DOCS.md
├── LICENSE-CODE.md
├── CITATION.cff
├── CHANGELOG.md
├── AI_USE_STATEMENT.md
├── MANIFEST.md
├── ENGINEERING_LIMITATIONS.md
│
├── reports/
│   ├── CNVS_Monte_Carlo_Test_Suite_Executable_Validation_Report.pdf
│   └── ing_mtc_report_eng_v4.pdf
│
├── python/
│   ├── projective_tests/
│   │   ├── test_01_statistical_projection_min_entropy.py
│   │   ├── test_02_dynamic_entropy_erosion.py
│   │   ├── test_03_slashing_expected_value.py
│   │   ├── test_04_topological_refresh_sybil_purge.py
│   │   ├── test_05_mmin_design_formula.py
│   │   ├── figures/
│   │   └── log/
│   │
│   ├── empirical_tests/
│   │   ├── test_09_structural_poc.py
│   │   ├── test_10_full_structural_semantic_model.py
│   │   ├── test_11_fragmentation_sensitivity.py
│   │   ├── test_12_entropy_calibrated_topology_invariant_leakage.py
│   │   ├── figures/
│   │   ├── log/
│   │   └── test_12_entropy_outputs/
│   │
│   └── protocol_engineering_tests/
│       ├── test_13_engineering_hardened_256bit_fragmentation.py
│       ├── test_14_semantic_end_to_end_cnvs_full_pipeline.py
│       ├── test_15_cnvs_m_sensitivity_full_pipeline.py
│       ├── test_13_figures/
│       ├── test_13_outputs/
│       ├── test_14_full_pipeline_outputs/
│       └── test_15_m_sensitivity_outputs/
│
├── html-js/interactive_tests/
│   ├── test_06_expected_value_dashboard.html
│   ├── test_07_reconstruction_decay_dashboard.html
│   └── test_08_dynamic_entropy_erosion_dashboard.html
│
├── provenance/
│   ├── timestamp_manifest.md
│   ├── hashes_sha256.txt
│   └── opentimestamps/
│
└── archive/
    ├── deprecated_tests/
    └── old_reports/
```

---

## Current Main Reports

```text
reports/CNVS_Monte_Carlo_Test_Suite_Executable_Validation_Report.pdf
```

SHA-256 entry:

```text
SHA256: 366c7786f1387fb0f44ce776292ef55133fe8f2bd5b7b3210ff7348eba3ffb78
Size: 6.693.414 byte
```

```text
reports/ing_mtc_report_eng_v4.pdf
```

SHA-256 entry:

```text
SHA256: d9129d1c295ce3bf6e2a0e0a952ff7bd1fd084f8949f6abd2ab6398593c589b3
Size: 3.841.513 byte
```

---

## Test Categories

1. **Statistical Projection Tests** — Monte Carlo engines that simulate network behavior assuming the formal validity of the CNVS equations.
2. **Interactive Statistical Projection Tests** — HTML/JS dashboards for real-time exploration of risk surfaces.
3. **Minimum Critical Fragmentation Test** — design-formula stress test for the minimum critical fragmentation threshold `m_min`.
4. **Executable Demonstrative & Engineering Tests** — structural execution environments testing `V_L`, `Cons_R`, `Inv_C`, `V_G`, hidden invariant binding, topological refresh, fragmentation sensitivity, and full-pipeline end-to-end limits.

---

## Important Scientific Notice

The MTC suite is not a formal proof of CNVS.

It should be read as:

```text
numerical, projective, interactive, and executable support
under explicit CNVS assumptions.
```

In particular:

- the tests do not establish unconditional security;
- the tests assume preservation of `C_int` outside the adversarial view unless an explicit leak-control scenario is being tested;
- executable tests illustrate the separation between local admissibility and global validity;
- the Global Veto depends on hidden invariant binding, non-reducible global validation, and preservation of the ordinary CNVS threat model.

---

## Licensing

Documentation, reports, diagrams, and textual materials are licensed under the terms described in:

```text
LICENSE-DOCS.md
```

Source code, Python scripts, JavaScript dashboards, and executable environments are licensed under the terms described in:

```text
LICENSE-CODE.md
```

Commercial use is not authorized without prior written permission from the author.

---

## Citation

Please cite this repository and the associated Technical Reports as:

```text
Comitato, M. (2026). CNVS MTC Data Room: Monte Carlo Test Suite and Executable Evaluation Environment for Closed Native Verification Systems. Version 7.0.
```

---

## Author

**Massimo Comitato** Copyright © 2026, Massimo Comitato.
