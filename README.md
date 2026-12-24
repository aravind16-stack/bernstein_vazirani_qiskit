# Bernstein–Vazirani Algorithm

An intermediate-level quantum computing project implementing the Bernstein–Vazirani algorithm with Python, Qiskit, and Qiskit Aer.

## Objective
Recover a hidden binary string `s` for the oracle `f(x) = s · x (mod 2)` using one quantum oracle query.

## Files
- `Bernstein_Vazirani_Qiskit_Project.ipynb` — commented notebook with circuit, simulation, tests, histogram, and classical comparison.
- `bernstein_vazirani.py` — standalone Python implementation.
- `Bernstein_Vazirani_Project_Presentation.pptx` — project presentation.

## Install
```bash
python -m pip install qiskit qiskit-aer matplotlib
```

## Run
Open the notebook in Jupyter or Google Colab and run the cells in order.
For the script:
```bash
python bernstein_vazirani.py
```

Change `secret = "1011"` to any non-empty binary string to test another secret.

## Expected ideal result
For secret `1011` and 1,000 shots, the ideal simulator returns `{'1011': 1000}`.

## Concepts
Superposition, Hadamard gates, phase kickback, quantum oracle, measurement, and query complexity.

## References
- https://docs.quantum.ibm.com/
- https://qiskit.github.io/qiskit-aer/
- https://en.wikipedia.org/wiki/Bernstein%E2%80%93Vazirani_algorithm
