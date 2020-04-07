Scripts and Figures used in this page:
* Validation/Randles_Sevcik.py
* Figs/CVs_dE10mV.png
* Figs/CVs_validation.png

### Varying scan rate
To simulate a cyclic voltammogram with the defaul parameters it is enough to use the code shown in the [home](https://github.com/oliverrdz/SoftPotato/wiki). A more typical experiment consits on varying the scan rate to either test reversibility or knowing if the species are diffusion controlled or surface bound species. The simulation using SP involves creating an array of the different scan rates as well as iterating over them to call the solver. See the Validation folder for the full example.

As always, import the modules and define the parameters:

```python
## Import modules:
import waveforms as wf
import solver as sol
import numpy as np

## Parameters, the rest of the parameters were left as defaults
Eini = -0.7                         # V, initial potential
Efin = 0.7                          # V. final potential
dE = 0.01                           # V, potential step
ns = 2                              # number of sweeps

A = 1                               # cm2, area
CRb = 5e-6                          # mol/cm3, bulk concentration of R
DR = 1e-5                           # cm2/s, diffusion coefficient of R
ks = 1e3                            # cm/s, standard rate constant

F = 96485                           # C/mol, Faraday constant
R = 8.315                           # J/mol K, Gas constant
T = 298                             # K, Temperature
```

Then, we need to create the array of scan rates, this can be done with:

```python
sr = np.array([0.001, 0.01, 0.1, 1, 10, 100, 1000])
```

or even better, with the _np.logspace()_ function that creates logarithmically spaced values:

```python
sr = np.logspace(-3, 3, 7) # Creates an array from 1 mV/s to 1kV/s logarithmically spaced
```

To generate the waveform first we need to initialise the matrices, for this, we need to know the number of elements in _t_ and _sr_ beforehand. This can be done with:

```python
Ewin = abs(Efin - Eini)             # V, potential window
nt = int(Ewin/dE)*ns                # number of time and potential elements
nsr = np.size(sr)                   # number of scan rates to iterate over

## Create arrays with the correct shapes
t = np.zeros([nt, nsr])             
E = np.zeros([nt, nsr])
i = np.zeros([nt, nsr])
```

We need to generate one potential waveform and one solution for each scan rate by iterating. Here, we are only obtaining the current _i_ so _x_, _cR_ and _cO_ will be overwritten after every iteration, if those results are needed then the matrices with the appropriate sizes need to be created beforehand. The plot is shown afterwards.

```python
for nu in range(0, nsr):
    t[:, nu], E[:, nu] = wf.sweep(Eini = Eini, Efin = Efin, sr = sr[nu], dE = dE, ns = ns)
    i[:, nu], x, cR, cO = sol.fd(t[:,nu], E[:,nu], CRb = CRb, DR = DR, ks = ks)

```
[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/CVs_dE10mVs.png | alt = CVs"]]

### Validation
To test the results of the simulation, we can compare with the Randles-Sevcik equation:
```python
iP_RS = 0.4463*F*A*CRb*np.sqrt(F*sr*DR/(R*T))
```
The following figure shows the plots of the maximum anodic peaks obtained from the simulation as well as the result expected according to the Randles-Sevcik equation. As a comparison, the plot shows the results with values of _dE_ of 10 and 1 mV; it can be seen that the smaller the potential step, the more precise the simulation, although with the corresponding increase in computational time (8 s against 7 min respectively).

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/CVs_validation.png]]