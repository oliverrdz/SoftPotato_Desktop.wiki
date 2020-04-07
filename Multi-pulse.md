Scripts and figures used in this page:
* Examples/MultiPulse.py
* Figs/MP_Et.png
* Figs/MP_it.png
* Figs/MP_qt.png

The modularity of SP allows for the simulation of specific potential waveforms. This is demonstrated here with a multi pulse potential sequence. 

First, import the required modules:
```python
## Import modules:
import waveforms as wf
import solver as sol
import plots as plot
import numpy as np
from scipy.integrate import cumtrapz
```

The key to simulating the multi pulse technique consists in assembling the potential waveform, as the function _sol.fd()_ takes any time dependent perturbation as input. For this, we need to create each pulse separately with the appropriate value for the _tini_ parameter.

```python
t1, E1 = wf.step(Estep = -0.5, tini = 0, ttot = 0.5)
t2, E2 = wf.step(Estep = 0.5, tini = t1[-1], ttot = 2)
t3, E3 = wf.step(Estep = 0, tini = t2[-1], ttot = 2)

t = np.concatenate([t1, t2, t3])
E = np.concatenate([E1, E2, E3])
```

Solving and plotting are done in the typical way:

```python
## Solving:
i, x, cR, cO = sol.fd(t, E)

q = cumtrapz(i, t) # C, cumulative charge

## Plotting:
plot.Et(t, E, nFig = 1)
plot.it(t, i, nFig = 2)
Plot.qt(t[1:], q, nFig = 3)
```

The previous code produces the following figures:

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/MP_Et.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/MP_it.png]]

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/MP_qt.png]]