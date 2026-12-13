# The two-site Hubbard model: exact solution and thermodynamics

The Hubbard model describes electrons that hop between atoms (amplitude $t$) and repel each other when two of them sit on the same atom (energy $U$). It is the basic model of strongly correlated electrons, behind phenomena such as Mott insulators and magnetism caused by electron repulsion. On large lattices it cannot be solved exactly, but on **two sites with two electrons** it can, and this small system already shows the main physics.

This repository contains a course project in Statistical Physics on the Hubbard model and strongly correlated systems, by **Morgana Mendes** (Physics, UFRN, Brazil).

## The notebook

[hubbard_dimer.ipynb](notebooks/hubbard_dimer.ipynb) goes through:

1. the Hamiltonian and its 6 energy levels at half filling, checked against a direct numerical diagonalization built from fermion operators (Jordan–Wigner);
2. the thermodynamics in the canonical ensemble: energy, specific heat, double occupancy, entropy and magnetic susceptibility;
3. the ground state as a function of $U/t$, with the weak- and strong-coupling expansions;
4. the temperature dependence for $U/t = 0, 4, 12$ and $24$;
5. the numbers that summarize the physics.

Units: $t = 1$, $k_B = 1$.

## Main results

* As $U/t$ grows, double occupancy is suppressed and each site carries a local magnetic moment (97% of the maximum already at $U/t = 12$).
* At large $U$ the low-energy physics is that of two spins coupled by the exchange $J \approx 4t^2/U$; for $U/t = 24$ the exact susceptibility at low temperature equals that of the Heisenberg model to machine precision.
* The separation between the spin scale $J$ and the charge scale $U$ appears as a plateau $k_BT\chi/(g\mu_B)^2 \approx 1/2$ (two free spins) and as two peaks in the specific heat:

![Specific heat of the two-site Hubbard model](figures/specific_heat.png)

## How to run

The notebook already contains its outputs and can be read directly on GitHub. To run it yourself:

```bash
pip install -r requirements.txt
jupyter notebook
```

The notebook writes the data to `data/` and the figures to `figures/`.

## Repository structure

```
├── data/          thermodynamic quantities as CSV files (written by the notebook)
├── figures/       figures (written by the notebook)
├── notebooks/     hubbard_dimer.ipynb
└── requirements.txt
```

The code is released under the MIT License.
