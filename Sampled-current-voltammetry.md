Scripts and figures used in this page:
* Examples/SCV.py
* Figs/SCV_Et.png
* Figs/SCV_it.png
* Figs/SCV_Ei.png

### Sampled current voltammetry
Sampled current voltammograms (SCVs) are constructed by first recording chronoamperograms obtained at different potential steps and then sampling the current at a specific time and plotting it against its respective potential. Using Soft Potato, the simulation of SCVs is easy, as it requires only to iterate over different potential steps. First, importing the required modules and definining the input parameters:

```python
## Import required modules:
import numpy as np
import matplotlib.pyplot as plt

import waveforms as wf
import solver as sol
import plots as plot

## User parameters for the potential waveform:
Eini = -0.3     # V, initial potential
Efin = 0.5      # V, final potential
nE = 80         # number of potential steps
ttot = 1        # s, total time for each step
dt = 0.01       # s, time step
```

In order to create the potential waveform, it is required to first define all the potentials that are needed. This can be done by simply listing them with Estep = np.array([-0.5, -0.4, ... 0, ..., 0.4, 0.5]). A better way would be to use the linspace() function from numpy, as it creates an array of evenly spaced values:

```python
## Creates array of potentials:
nt = int(ttot/dt) # number of time elements, required to create E and i arrays
Estep = np.linspace(Eini, Efin, nE)
E = np.zeros([nt, np.size(Estep)]) # Creates E array
i = np.zeros([nt, np.size(Estep)]) # Creates i array
```

Now, Estep contains the different potentials that will be used for the simulation, 80 in this case and from -0.3 to 0.5 V. Then, to solve and create the potential waveform one would need to iterate over the different potentials defined on Estep:

```python
## Iterate over each potential step:
for e in range(0, np.size(Estep)):
    ## Creating potential waveform:
    t, E[:,e] = wf.step(Estep[e], ttot = ttot, dt = dt)
    
    ## Solving:
    i[:,e], x, cR, cO = sol.fd(t, E[:,e])
```

And plotting:

```python
## Plotting

plot.Et(t, E) # Waveform
plot.it(t, i) # Chronoamperograms
plot.iE(E.T, i.T) # SCVs, .T transposes the matrices to have the appropriate shape for plotting
```

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/SCV_Et.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/SCV_it.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/SCV_iE.png]]