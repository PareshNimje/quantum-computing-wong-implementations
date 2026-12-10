# quantum-computing-wong-implementations
# Introduction to Classical and Quantum Computing — Implementations & Notes

Self-contained Qiskit implementations, statevector verifications, and noise experiments based on **Thomas G. Wong's** *Introduction to Classical and Quantum Computing* (prepared ahead of research work in Quantum Information and Quantum Error Correction).

## Repository Roadmap

| Notebook | Book Reference | Core Concepts Verified |
| :--- | :--- | :--- |
| `01_reversible_gates_and_single_qubits.ipynb` | Chapters 1–3 | Reversible logic (CNOT, Toffoli, Fredkin), Bloch sphere rotations, single-qubit gates ($X, Y, Z, H, S, T$), measurement probabilities |
| `02_multi_qubit_and_adder.ipynb` | Chapter 4 (Sec 4.1–4.6) | Tensor products, Bell states, circuit identities, Quantum Ripple-Carry Adder |
| `03_three_qubit_error_correction.ipynb` | Chapter 4 (Sec 4.7) | 3-qubit bit-flip and phase-flip codes, syndrome extraction, recovery operations |
| `04_teleportation_and_chsh.ipynb` | Chapters 5 & 6 | Superdense coding, Quantum Teleportation, CHSH inequality violation ($2\sqrt{2}$) |
| `05_oracle_algorithms.ipynb` | Chapter 7 (Sec 7.1–7.5) | Phase kickback, Deutsch-Jozsa, Bernstein-Vazirani, Simon's algorithm |
| `06_grover_qft_and_noise.ipynb` | Chapters 7 & 8 | Grover's search, Quantum Fourier Transform (QFT), Phase Estimation, depolarizing noise fidelity analysis |

## Tools Used
* **Python 3 / Qiskit / Qiskit Aer** (`Statevector` exact simulation & shot-based sampling)
* All circuits are first derived and state-traced by hand before code verification.
