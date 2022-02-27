# Project Finished
**arXiv:2201.09173**

**We present the state-of-the-art lattice QCD calculation of the pion and kaon light-cone distribution amplitudes (DAs) using large-momentum effective theory.**

## Fitting
1. Form a list of all data we expect to have 
* Consolidate all data into a single file 

People: Andre

2. Re-fit the following correlators:
* pion 

Also fit the quantity:
* `a/w_0`

2a. Update scale setting 

2b. Numerical analysis of strange quark mass mistuning 

2c. Reproducible bootstrapping routine

People: Nolan, Grant, Malcolm, Andre

## EFT 
Goal: Complete, cross-checked M_n expression at n2lo for both FV and IV 
1. Agree on all feynman graphs 

 * Streamlined process taking the general Lagrangian -> set of feynman diagrams
 * Formalize our conventions for m_pi, f_pi expressions 

2. Evaluate, cross-check infinite volume expressions for M_n 
See eq. 2.60 of https://c51.lbl.gov
* match with literature:
 - FLAG https://arxiv.org/pdf/1902.08191.pdf

3. In eq. 2.60, express each term as ``(prefactor) * f(eps_pi)`` for some function that includes fv and iv expressions (Andre denotes as I(m_pi) 

In essence, massage 2.60 into lattice friendly, dimensionless terms in order to perform extrapolation to physical pion mass
 
* Absorb f_pi into definition of ``I(m_pi)`` 
 

## Extrapolation 
1. List of models to use:
* M_pi


Flags(on/off):
* strange quark mistuning
* physical units 

## Public-facing code 
Get analysis code into working order to publish on github repo so critics can reproduce and obtain same results 
