# Qiskit Learning

My notes and practice notebooks as I learn quantum computing with [Qiskit](https://github.com/Qiskit/qiskit), IBM's open-source Python toolkit for quantum circuits.

I'm working through IBM Quantum Learning's [Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information) course and implementing the ideas from each lesson in code.

## Repository Structure

- `notebooks/` — Practice notebooks numbered in course order.
- `images/` — Shared assets containing all images used across the notebooks.

## Notebooks

Everything is in the [`notebooks`](notebooks) folder, numbered in course order. Supporting visuals are stored in [`images`](images).

### 01: Single systems

How one qubit works on its own.

- Representing quantum states as vectors of complex numbers
- Measuring a state, and how its amplitudes set the probability of each outcome
- Applying unitary operations (gates) such as X, Z, and Hadamard

### 02: Multiple systems

How several qubits behave as one combined system.

- Building multi-qubit states with tensor products
- Measuring only some of the qubits, and how that affects the rest
- Applying multi-qubit operations such as controlled-NOT
- Entangled states, such as the Bell states

### 03: Quantum Circuits

Create and interacting with different quantum circuits in Qiskit

- Building single and multi-qubit circuits
- Experimenting with different gates, conditional gates, and classical bits
- Learning how to create entangled Bell states on a Quantum Circuit

### 04: Entanglement Protocols

Qiskit implementation of core entanglement-based protocols from the *Entanglement in action* section.

- Quantum Teleportation
- Superdense coding
- CHSH game

## Running them yourself

You need Python 3.11 or newer and Git.

1. Clone the repo:

   ```bash
   git clone https://github.com/justinokorie/Qiskit-Learning.git
   cd Qiskit-Learning
   ```

2. Create and activate a virtual environment.

   Windows (PowerShell):

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   Mac or Linux:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the packages:

   ```bash
   pip install "qiskit[visualization]" qiskit-aer ipykernel
   ```

4. Open the folder in VS Code with the Python and Jupyter extensions installed, open a notebook, and select `.venv` as the kernel.
