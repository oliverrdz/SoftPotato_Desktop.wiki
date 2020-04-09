The powerful capabilities of the modular nature of Soft Potato are evidenced in this example. The waveform module has functions to construct sweeps and steps that can be later concatenated to one after another to form a specific potential waveform. As an example, a combination of several sweeps followed by two potential steps is presented here. First, import the needed modules:

```python
## Import required modules:
import numpy as np
import waveforms as wf
import solver as sol
import plots as plot
```

Now, each section of the final potential waveform needs to be created independently. To make sure that the time is correctly calculated and not reseted for every section, the functions have an extra parameter tini with a default value of 0:

```python
## Creating potential waveform by sections:
t1, E1 = wf.sweep(Eini = -0.5, Efin = 0.5, sr = 0.5, dE = 0.01, ns = 5, tini = 0)
t2, E2 = wf.step(Estep = 0.5, tini = t1[-1], ttot = 2, dt = 0.01)
t3, E3 = wf.step(Estep = -0.5, tini = t2[-1], ttot = 2, dt = 0.01)
```

One can see that the sweep starts at t = 0, while the first step starts at the last time of the sweep and the second step starts at the last time of the first step. This is defined with tini = 0, tini = t1[-1] and tini = t2[-1] respectively. Now, it is only a matter of joining the potentials and times of each section:

```python
## Assembling potential waveform
t = np.concatenate([t1, t2, t3])
E = np.concatenate([E1, E2, E3])
```

Solving and plotting are done in the typical way:

```python
## Solving:
i, x, cR, cO = sol.fd(t, E) # The rest of the parameters left with their default values

## Plotting:
plot.Et(t, E) # Waveform
plot.it(t, i) # Current vs t
plot.iE(E1, i[0:np.size(E1)]) # CVs
plot.it(t2, i[np.size(E1):np.size(E1) + np.size(E2)]) # First step
plot.it(t3, i[np.size(E1) + np.size(E2):]) # Second step
```

Note that to obtain the plot for each section, the appropriate indexes for the arrays have to be used, that is, the initial and final time for each section need to be identified. This can be done as shown with the _np.size()_ function.

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/Comb_Et.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/Comb_it.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/Comb_CVs.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/Comb_it1.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/Comb_it2.png]]