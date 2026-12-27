# Research Decisions

## 2026-10-28: Operational Identity Foundation Baseline

## Repositories

- [Operational Identity: Paper 210](https://github.com/structural-explainability/paper-210-operational-identity/)
- [Operational Identity: theory](https://github.com/structural-explainability/se-theory-operational-identity/)
- [Operational Identity: verification](https://github.com/structural-explainability/se-verification-operational-identity/)

## Decisions

The current theory, paper, and verification releases
constitute the baseline for the SBOM pilot.
Empirical results may expose gaps requiring revisions.

## Architecture

### 1. Persistence constructs; Operational Identity audits.

Persistence supplies identity-generation semantics, including step-level licences.
Operational Identity compares a declared identity relation with implementation-induced treatment.
This reuse is intentional (it is not duplication).

### 2. Formalization informs scientific claims.

Lean exposed incorrect assumptions about history extension and
insufficient restrictions on implementation uses.
Corrections have been reflected in Paper 210.
Future changes must be reflected in both formal results and manuscript claims.

### 3. Verification is layered.

The independent oracle, optimized checker, and edge checker provide executable comparisons.
Paper cases, properties, seeded faults, and generated Lean vectors supply additional checks.
Agreement provides evidence, not proof of empirical adequacy or completeness.

## Open

### 1. NEXT TASK - OI-E1: Empirical audit input

Establish a reproducible mapping from actual records,
declared identity commitments, transformation history,
mechanism values, and observed uses into the audit model.
Report warrants, verdicts, and divergence witnesses without
treating supplied warrants as independently verified.

Repository: SBOM pilot initially, then
generalize reusable components into `se-verification-operational-identity`
when justified.

Status: Next task.

### 2. OI-V1: Licensed-history Lean vectors

Extend generated conformance vectors to exercise `Declared.ofLicence`,
including licensed and unlicensed steps.
Compile the generated vectors against the Lean theory.

Repository: `se-verification-operational-identity`.

Status: Temporarily deferred; not a pilot prerequisite.

Update 2026-12-27: CI compiles the current vectors against v0.2.0 of the theory.
The extension to `Declared.ofLicence` remains deferred.

### 3. OI-L1: Disclosure propositions

Consider formalizing the omitted-use and omitted-surface propositions
(`oi.prop.refutes-use` and `oi.prop.refutes-family`) using existing Lean definitions.

Repository: `se-theory-operational-identity`.

Status: Temporarily deferred; not a pilot prerequisite.
