---
story_id: story_7280fd86
title: China Team Milestones Surface-Code Quantum Logic
date: '2026-12-13T04:42:00Z'
meta_description: Chinese researchers used a 107-qubit chip to demonstrate a full
  surface-code logical gate set, a key step toward fault-tolerant quantum computing.
slug: china-surface-code-quantum-logic-milestone
read_time_minutes: 4
word_count: 645
tags:
- quantum computing
- quantum error correction
- surface code
- Zuchongzhi
- China science
- China
categories:
- Science
- Technology
style: formal_news
draft: false
---
# China Team Milestones Surface-Code Quantum Logic

A research collaboration led by the University of Science and Technology of China (USTC) has built a reusable set of fault-tolerant logical operations on surface-code logical qubits using the 107-qubit superconducting processor "Zuchongzhi 3.2," the team [told](http://edu.people.com.cn/n1/2026/1211/c1006-40849445.html) the state-run Science and Technology Daily. The work, published in the journal *Science*, marks the first complete demonstration of surface-code logical operations on a superconducting platform, according to the report — a milestone toward a general-purpose, fault-tolerant quantum computer.

## Context and Background

Quantum computing faces a fundamental obstacle: physical qubits are fragile, easily perturbed by environmental noise, and lose the information they hold within fractions of a second. Quantum error correction aims to solve this by encoding one protected "logical" qubit across many physical qubits, so that errors can be detected and corrected without destroying the underlying quantum state.

The surface code is among the most mature error-correction schemes. But it carries a well-known limitation. As the USTC report notes, the surface code restricts which logical gates can be implemented directly and transversally — meaning the operations needed to actually compute, not merely store information, are hard to perform while keeping data encoded.

Two techniques — code deformation and lattice surgery — offer a way around this, allowing quantum information to be processed while it remains encoded. Both had been demonstrated individually on ion-trap, neutral-atom, and superconducting platforms. But unifying them into a single reusable toolkit, then combining that into a complete Clifford gate set, had remained out of reach.

## Key Developments

The team, working with a group at Tsinghua University, first implemented and calibrated a shared set of operating primitives on the two-dimensional qubit array of the Zuchongzhi 3.2 processor. These included the preparation and measurement of logical Pauli states, the merging and splitting of code blocks, the expansion and contraction of blocks, and code deformation mediated by domain-wall and twist defects.

The researchers then "compiled" these primitives into modular logical instructions. On the same fixed chip layout, they sequentially carried out logical state routing, a logical controlled-NOT (CNOT) gate, a logical Hadamard gate, and a logical phase gate. Logical state tomography and logical process tomography both produced the expected results, together forming a complete generating set of logical Clifford gates.

The collaboration included USTC researchers Pan Jianwei, Zhu Xiaobo, Peng Chengzhi, and Chen Fusheng, alongside the Tsinghua group of Chen Jianxin. The result was published in *Science*.

## Analysis and Implications

In error correction, a key goal is demonstrating operations on logical qubits — not just preserving them. The value of this work lies in moving superconducting experiments from "protected logical storage" toward "active fault-tolerant logical computation," a distinction the report emphasizes.

The architectural significance may be as important as the raw results. The same primitive set supports both the routing of logical qubits and the full suite of gate operations generating the logical Clifford group. Because surface-code logical gates can be compiled, calibrated, decoded, and benchmarked like instructions, the approach offers an operational blueprint for building a general-purpose, fault-tolerant quantum computer based on the surface code.

This is a genuine, peer-reviewed step forward, and it advances China's broader national push in quantum computing, communication, and sensing. It remains, however, a demonstration on a single processor at code distance 3 — an enabling milestone on the road to fault tolerance rather than its arrival. Full fault-tolerant computation will require scaling to larger code distances, higher logical gate fidelities, and multi-logical-qubit entanglement.

## What's Next

The coming challenge is to push beyond a single device and a small code distance. If the team's compiled-pipeline approach can extend to deeper circuits and larger surface codes, the surface code becomes a credible foundation for a full fault-tolerant machine. For now, the milestone establishes a reusable logical-instruction framework, and the focus shifts to whether it can scale into a system capable of doing useful, error-corrected computation.
