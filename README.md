# Numerical Machine Interface

**Design scaffold for an observe-first, explicitly authorized CNC interface.**

**Current status: documentation, an invariant-corpus record and its citation check. No executable MCP server, controller driver or qualified machine-motion interface is included in this checkout.** Earlier promotional wording described the intended direction, not demonstrated device or model-client support.

## Organization

**Notation Systems Inc** is a scientific computing and systems engineering company developing computational instruments, software, and interactive environments for understanding and building physical and virtual systems.

Its development direction connects measurement, state estimation and sensor fusion, scientific modelling, simulation, and execution, from materials and machines to interactive worlds.

As the parent organization, it operates through three divisions:

| Division | Focus |
| --- | --- |
| **Notations Gaming** | Games, graphics, world building, interactive environments, and gameplay simulation |
| **Notations Manufacturing** | Design, machinery integration, process development, fabrication, and production systems |
| **Notations Laboratories** | Research and experimental validation in scientific computing, measurement, physics and chemistry modelling, materials, and simulation |

**Repository role:** **Notations Manufacturing**. This repository documents a proposed observe-first MCP interface for CNC machines and token-gated motion. Its current contents are a description and invariant-corpus citation checks; machine runtime implementation, NET integration, calibrated measurement, and operational qualification remain development work.

## Instrument role

**Frontier Tooling and Instrumentation for Digital Futures.** We develop computational instruments and operational tooling connecting scientific methods, specialist computation and human expertise.

[Notations Systems Terminal](https://github.com/atomtrapping/Notations-Systems-Terminal) is the existing workbench. A future CNC adapter belongs at the machine boundary, not inside a replacement general runtime. [State Ledger](https://github.com/atomtrapping/Notations-State-Ledger) retains governed evidence/release responsibilities; [FrameMapper](https://github.com/atomtrapping/Notations-FrameMapper-RunTime) retains its representation role.

Notations Gaming develops interactive worlds, simulation technology and digital IP. Its game-production experiments do not qualify a machine interface. Public-interest tooling and private creative work establish no new legal status or licence grant. [Current organization](#organization).

## Intended boundary

A supported adapter would expose explicit observation and command contracts, source/job binding, declared capabilities and separately authorized execution. These are design requirements, not installed features. An agent plan, accepted simulation, MCP connection or token check does not establish machine safety or permission to move hardware.

NET / `net` / `ciw`, evidence, operation, attempt and verification identities remain distinct. Existing corpus material is retained; this README installs no commands, drivers, isolation mechanism or telemetry collector.

## Research profile

**Question:** how can a machine-facing interface distinguish observation, proposed action, authorization and actual execution? Start with contract tests and simulated/no-motion cases; actual hardware requires a separately scoped integration and qualification process.

Measure refusal behavior, identity binding and auditability before performance or autonomy. Software correctness, physical safety and production acceptance are different claims. CUDA and multilingual integration have no presumed benefit for this unimplemented boundary.

[Historical research protocol](https://github.com/atomtrapping/Notations-Systems-Terminal/blob/b41b84922d4963a9206202029afd1e78b9451f9c/RESEARCH_PROGRAMME.md).

## Existing material

- [Invariant-corpus citation](docs/invariant-corpus-cite-v1.md)
- [Invariant-corpus record](validation/invariant-corpus-v1.json)
- [Citation test](tests/test_corpus_cite.py)

No runtime, test, controller, permission, licence, repository visibility or deployment is changed. Public visibility is not a new open-source licence. No hardware or runtime qualification was performed for this documentation update.
