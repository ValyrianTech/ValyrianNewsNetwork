---
story_id: story_21dbf28c
title: China's Team Reaches Quantum Error-Correction Milestone
date: '2026-12-11T04:47:02Z'
meta_description: A Chinese team demonstrated a complete set of surface-code logical
  operations on a 107-qubit chip—a key step toward fault-tolerant quantum computing.
slug: china-quantum-error-correction-surface-code-milestone
read_time_minutes: 4
word_count: 693
tags:
- quantum computing
- quantum error correction
- China
- USTC
- science
categories:
- Science
- Technology
style: formal_news
draft: false
---
# China's Team Reaches Quantum Error-Correction Milestone

A research team at the University of Science and Technology of China (USTC), working with a group from Tsinghua University, has demonstrated a complete and reusable set of fault-tolerant logical operations on a superconducting quantum processor—an advance the team describes as a key technical foundation for universal fault-tolerant quantum computing. The results, published in the journal *Science*, mark the first time such a suite of surface-code logical operations has been shown on a superconducting system, according to [Xinhua](https://www.news.cn/tech/20261211/a5562e2412d64604a7153dd4af629c71/c.html), citing Science and Technology Daily.

## What the Team Achieved

The work builds on the 107-qubit "Zuchongzhi 3.2" processor. Led by Pan Jianwei, Zhu Xiaobo, Peng Chengzhi and Chen Fusheng of USTC, together with Chen Jianxin's theoretical group at Tsinghua, the team constructed a reusable library of fault-tolerant "logical operation primitives" on a code-distance-3 rotated surface code.

The researchers first implemented and calibrated a shared set of primitives—logical Pauli state preparation and measurement, code-block merging and splitting, block expansion and contraction, and code deformation mediated by domain walls and twist defects. They then compiled these primitives into modular logical instructions, and on a single fixed chip layout executed logical state routing, a logical controlled-NOT (CNOT) gate, a logical Hadamard gate and a logical phase (S) gate—together forming a complete logical Clifford generating gate set.

## Why It Matters

Quantum error correction is essential to building reliable, large-scale quantum computers. A logical qubit spreads fragile quantum information across many physical qubits so errors can be detected and corrected without collapsing the computation. The surface code is the leading scheme for superconducting hardware because it requires only nearest-neighbor interactions and tolerates relatively high error rates.

The significance, as Xinhua reported, is a shift from "protected logical storage" to "active fault-tolerant logical computation"—the difference between safeguarding information in a vault and actually computing with it. The same primitive set supports both logical-qubit routing and the full Clifford gate set, meaning surface-code logical gates can be "compiled, calibrated, decoded and benchmarked like instructions," providing an operational blueprint for a future fault-tolerant quantum computer.

## The Numbers Behind the Milestone

The reported fidelities tell a story of an architectural advance rather than a finished machine. Logical-state routing achieved decoded fidelities of 0.84 to 0.91. The logical CNOT reached Bell-state fidelities of 0.550 to 0.624 across six input states—all above the 0.5 separability bound, proving logical entanglement—with an average process-tomography gate fidelity of 0.643. The logical Hadamard gate averaged 0.854 and the logical S gate 0.846, both including state-preparation and measurement error.

As specialist outlet [Pandaily](https://pandaily.com/ustc-tsinghua-zuchongzhi-3-2-surface-code-logical-operations-science) noted, the result is still a distance-3 demonstration, not a scalable fault-tolerant universal quantum computer. Code distance 3 is the smallest useful surface-code size; larger distances would be needed for genuinely low logical error rates at scale. The team's own circuit-level simulations indicate that basic physical error rates would need to be roughly halved before these logical gates show clear error suppression as distance increases.

## A Step in a Global Race

The result fits into a fast-moving international effort. In 2022, Hefei National Laboratory produced a first distance-3 surface-code logical qubit on the earlier Zuchongzhi 2. Google reported distance-5 error correction in 2023, and in December 2025 both Google and Hefei reported below-threshold logical memory at distance 7—a separate achievement from the current Science paper. The latest work is distinct: it concerns logical *operations*, not below-threshold scaling of memory.

Progress in quantum error correction is closely watched as a measure of national standing in the global quantum race, with the United States (Google, IBM) and China (USTC and Hefei National Laboratory) as the leading superconducting players. The team's achievement signals that China is keeping pace—and in this specific architectural respect, matching—its international rivals.

## What's Next

Completing a universal fault-tolerant machine still requires high-fidelity non-Clifford "magic-state" preparation and distillation, which the team flags as future work. Extending logical operations to larger code distances, and halving physical error rates to unlock distance-scaling of gate fidelity, are the key milestones to watch. For now, the work offers a concrete blueprint: a single chip that can route logical qubits and run the full Clifford gate set—an important step on the long road to practical quantum computers.
