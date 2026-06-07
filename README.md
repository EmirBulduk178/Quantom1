# Quantom1

Et introduksjonsprosjekt innen quantum computing utviklet med Python og Qiskit.

Prosjektet utforsker grunnleggende konsepter som qubits, superposition, entanglement, Bell States og kjøring av kvantekretser på simulator og IBM Quantum.

## Hva prosjektet inneholder

- Opprettelse av qubits
- Quantum gates (H, X, Z og CNOT)
- Superposition
- Bell States
- Entanglement
- Målinger og histogrammer
- Kjøring med Qiskit
- Eksperimenter på simulator og IBM Quantum

## Teknologier

- Python
- Qiskit
- Qiskit Aer
- IBM Quantum Runtime
- Jupyter Notebook

## Bell State

Bell State er en av de mest kjente kvantetilstandene innen quantum computing.

I dette prosjektet brukes en Hadamard-gate og en CNOT-gate for å skape entanglement mellom to qubits. Målingene viser at qubitene opptrer korrelert, noe som er et sentralt fenomen innen kvantemekanikk.

## Resultater

Prosjektet demonstrerer hvordan en Bell State kan opprettes ved hjelp av Hadamard- og CNOT-gates.

Forventede måleresultater:

- 50 % |00⟩
- 50 % |11⟩

Dette viser at qubitene er sammenfiltrede (entangled) og oppfører seg som ett kvantesystem.

## Bilder

### Bell State Circuit

![Bell Circuit](images/bell_circuit.png.jpg)

### Histogram

![Histogram](images/histogram.png.jpg)

## Installasjon

Installer nødvendige pakker:

```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime qiskit[visualization]
```

## Kjøring

Start Jupyter Notebook:

```bash
jupyter notebook
```

Åpne notebookene og kjør cellene for å utforske quantum-kretsene og resultatene.

