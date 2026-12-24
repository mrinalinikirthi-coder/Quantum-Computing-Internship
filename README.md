# Quantum-Computing-Internship
# Quantum Random Number Generator Using Qiskit

## Project Overview

The **Quantum Random Number Generator** is a beginner-level quantum computing project that demonstrates how quantum superposition and measurement can be used to generate random bitstrings and decimal numbers.

The project uses Qiskit to create quantum circuits and Qiskit Aer to simulate their execution. A Hadamard (H) gate is applied to each qubit to create an equal superposition of the computational basis states. When the qubits are measured, the simulator returns classical bits that can be combined into binary strings and converted into decimal numbers.

**Note:** This project uses a classical quantum-circuit simulator. It demonstrates the probability behaviour of an ideal quantum circuit; it does not obtain randomness from physical quantum hardware.

## Objectives

- Understand the basic concepts of qubits, superposition and measurement.
- Build a one-qubit quantum coin-flip circuit.
- Simulate repeated measurements and examine the average distribution of 0s and 1s.
- Extend the circuit to multiple qubits to generate bitstrings.
- Convert binary measurement outcomes into decimal numbers.
- Create a reusable Python function for generating random numbers.
- Visualise and test the distribution of generated numbers.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## How It Works

### 1. Single-Qubit Quantum Coin Flip

The circuit starts with one qubit in the state |0⟩. A Hadamard gate is applied to place it in an equal superposition of |0⟩ and |1⟩. The qubit is then measured, and the result is stored in a classical bit.

For an ideal circuit, the probability of measuring either outcome is 50%.

### 2. Simulation and Probability Analysis

The one-qubit circuit is executed repeatedly using Qiskit Aer. The measurement counts are collected and converted into percentages.

In one 10,000-shot simulation, the observed results were:

| Measurement Outcome | Count | Percentage |
|---|---:|---:|
| 0 | 5,010 | 50.1% |
| 1 | 4,990 | 49.9% |
| **Total** | **10,000** | **100%** |

The results are close to the expected 50/50 distribution. The exact counts can vary between simulation runs. Across repeated runs, the average distribution is expected to approach the theoretical probabilities as the number of shots increases.

### 3. Multi-Qubit Random Number Generation

The project is extended to a four-qubit circuit. A Hadamard gate is applied to each qubit, and all four qubits are measured into four classical bits.

Each execution produces a four-bit binary string, such as `1011`.

Four bits allow 2⁴ = 16 possible outcomes, ranging from
