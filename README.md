# Aircraft Electronic System Fault Propagation Modeling and Simulation

[中文版本](README.zh.md)

This repository documents a project on fault propagation modeling and MWorks-based simulation for typical aircraft electronic systems. The project focuses on converting component-level faults, circuit behavior, signal degradation, and system structure into analyzable system-level fault propagation models for reliability, safety, and PHM research.

## Project Background

Aircraft electronic systems are highly integrated, multi-level, redundant, and feedback-coupled. A local fault in a device, circuit, module, data bus, or power path may propagate through functional dependencies and eventually affect system-level behavior. Traditional expert-driven fault trees are useful, but they often struggle to describe multi-path propagation, delayed effects, redundant loops, and cross-system interactions in a quantitative and reusable way.

This project studies how to build structured fault propagation models from system design models, simulation models, reliability data, and fault-physics knowledge. The goal is to support fault path analysis, model-based reliability assessment, safety verification, and PHM-oriented diagnosis.

## Project Scope

- Multi-level structure modeling for typical electronic systems, covering device, circuit, functional module, equipment, and system layers.
- Fault propagation characteristic analysis, including hierarchy, propagation reach, fan-out behavior, correlation, and time delay.
- Directed-graph and fault-tree-oriented modeling logic for cross-level and cross-system fault paths.
- MWorks simulation cases for fault injection, propagation observation, and model validation.
- Receiver communication degradation analysis under injected faults, using bit-error-rate increase as an observable system response.
- Simulation evidence organization for typical electronic-system fault propagation and reliability-safety analysis.

## Technical Approach

The work combines model-based safety analysis, model-based reliability analysis, graph modeling, fault-tree reasoning, and simulation-driven validation.

Key steps include:

1. Parse the system hierarchy and identify redundant, feedback, and closed-loop structures.
2. Map component and module faults to possible functional, signal, bus, and power propagation channels.
3. Represent propagation paths with directed graphs and fault-tree-compatible structures.
4. Inject representative faults in simulation models.
5. Compare simulated fault responses with the expected propagation logic and refine the model.

## Demonstration Results

### Receiver Bit-Error-Rate Fault Injection

The receiver case demonstrates how an injected fault can degrade communication performance and raise the observed bit error rate.

![Receiver bit-error-rate fault injection simulation](assets/receiver-ber-fault-injection.png)

### Typical Electronic-System Fault Propagation

The electronic-system case illustrates how a local fault propagates through a modeled system structure and affects downstream behavior.

![Typical electronic-system fault propagation simulation](assets/electronic-system-fault-propagation.png)

## Skills and Tools

- Fault propagation modeling
- Model-based safety and reliability analysis
- Directed graph and fault-tree modeling
- Fault injection simulation
- MWorks simulation
- PHM and reliability engineering
- Aircraft electronic system modeling

## Project Value

This project provides a reusable workflow for connecting low-level fault mechanisms with system-level reliability and safety analysis. It helps make fault propagation paths more explicit, simulation evidence easier to inspect, and model validation more systematic for complex electronic systems.
