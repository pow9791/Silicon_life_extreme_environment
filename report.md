# Metallosilicon Extreme-Condition Simulation Report

## Execution Summary
- Date/Unix time: 1771343328
- Python: /Library/Frameworks/Python.framework/Versions/3.12/bin/python3.12
- xTB available: False
- Optimization fallback used: True
- Hardware target: <= 8 GB RAM, low FP64 throughput

## Methods
- Structures built with ASE `Atoms` objects for three classes:
  - Thiosilicate framework
  - Phosphosilane network
  - Si-S-P-metal cluster
- Geometry optimization:
  - Primary: GFN2-xTB via `tblite` when available
  - Fallback: PySCF-PBE(sto-3g) via ASE gradients
- Electronic properties: HOMO-LUMO gap, Mulliken charges, dipole
- Thermodynamics (200-500 C): harmonic Gibbs free energies from PySCF Hessians
- Material-property proxies: finite-strain bulk modulus + dipole-strain piezo proxy

## Candidate Results
| Candidate | Formula | Opt Method | Converged | Gap (eV) | Max |q| (e) | Bulk Proxy (GPa) | Piezo Proxy (C/m^2) |
|---|---|---|---|---:|---:|---:|---:|
| thiosilicate_framework | Si2S4H4 | ASE-LJ-fallback | True | -0.068 | 0.376 | 0.000 | 8.721e-03 |
| phosphosilane_network | Si2S2P2H6 | ASE-LJ-fallback | True | -0.235 | 0.295 | 0.000 | 3.949e-05 |
| si_s_p_metal_cluster | AlSi2S2PH8 | ASE-LJ-fallback | True | -0.062 | 0.419 | 28.900 | 1.423e-02 |

## Thermodynamic Stability (Gibbs Free Energy, kJ/mol)
### thiosilicate_framework (Si2S4H4)
- Thermo method: entropy_proxy_fallback
- Thermo warning: Harmonic thermochemistry failed: Krylov solver failed to converge.
| T (C) | G (kJ/mol) | H (kJ/mol) | S (J/mol/K) |
|---:|---:|---:|---:|
| 200 | -5638344.78 | -5638266.71 | 165.00 |
| 250 | -5638345.53 | -5638259.21 | 165.00 |
| 300 | -5638346.28 | -5638251.71 | 165.00 |
| 350 | -5638347.03 | -5638244.21 | 165.00 |
| 400 | -5638347.78 | -5638236.71 | 165.00 |
| 450 | -5638348.53 | -5638229.21 | 165.00 |
| 500 | -5638349.28 | -5638221.71 | 165.00 |
- Imaginary modes: -1

### phosphosilane_network (Si2S2P2H6)
- Thermo method: entropy_proxy_fallback
- Thermo warning: Harmonic thermochemistry failed: can't multiply sequence by non-int of type 'float'
| T (C) | G (kJ/mol) | H (kJ/mol) | S (J/mol/K) |
|---:|---:|---:|---:|
| 200 | -5345294.89 | -5345210.19 | 179.00 |
| 250 | -5345294.84 | -5345201.19 | 179.00 |
| 300 | -5345294.79 | -5345192.19 | 179.00 |
| 350 | -5345294.74 | -5345183.19 | 179.00 |
| 400 | -5345294.69 | -5345174.19 | 179.00 |
| 450 | -5345294.64 | -5345165.19 | 179.00 |
| 500 | -5345294.59 | -5345156.19 | 179.00 |
- Imaginary modes: -1

### si_s_p_metal_cluster (AlSi2S2PH8)
- Thermo method: entropy_proxy_fallback
- Thermo warning: Harmonic thermochemistry failed: can't multiply sequence by non-int of type 'float'
| T (C) | G (kJ/mol) | H (kJ/mol) | S (J/mol/K) |
|---:|---:|---:|---:|
| 200 | -5091067.17 | -5090975.85 | 193.00 |
| 250 | -5091066.32 | -5090965.35 | 193.00 |
| 300 | -5091065.47 | -5090954.85 | 193.00 |
| 350 | -5091064.62 | -5090944.35 | 193.00 |
| 400 | -5091063.77 | -5090933.85 | 193.00 |
| 450 | -5091062.92 | -5090923.35 | 193.00 |
| 500 | -5091062.07 | -5090912.85 | 193.00 |
- Imaginary modes: -1

## Notes
- `tblite` was not importable, so true GFN2-xTB was not executed in this run.
- All optimizations completed with a PySCF fallback to keep the workflow runnable offline.
- These are cluster-scale proxies, not periodic condensed-phase calculations.
