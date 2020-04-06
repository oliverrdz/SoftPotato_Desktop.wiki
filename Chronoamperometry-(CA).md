Simulating chronoamperometry experiments with Soft Potato is very easy:
```python
## Import required modules:
import waveforms as wf
import solver as sol
import plots as plot

## User parameters for the potential waveform:
Estep = 0.5     # V, potential step
tini = 0        # s, initial time
ttot = 10       # s, total time
dt = 0.1        # s, time step

## User parameters for the simulation:
n = 1           # number of electrons
A = 1           # cm2, geometrical area
E0 = 0          # V, standard potential
COb = 0         # mol/cm3, bulk concentration of O
CRb = 5e-6      # mol/cm3, bulk concentraion of R
DO = 1e-5       # cm2/s, diffusion coefficient of O
DR = 1e-5       # cm2/s, diffusion coefficient of R
ks = 1e3        # cm/s, standard rate constant
alpha = 0.5     # transfer coefficient

## Creating potential waveform:
t, E = wf.step(Estep, tini, ttot, dt)

## Solving:
i, x, cR, cO = sol.fd(t, E, n, A, E0, COb, CRb, DO, DR, ks, alpha)

## Plotting:
plot.tE(t, E) # Waveform
plot.ti(t, i) # Chronoamperogram
plot.xC(x, cR) # Concentration profile for R
```
The previous code produces the following figures:

![Potential waveform for chronoamperometry.](https://oliverrdz.xyz/wp-content/uploads/2020/04/Fig1_Et-1.png)

![Chronoamperogram simulated with SP.](https://oliverrdz.xyz/wp-content/uploads/2020/04/Fig2_it.png)

![Concentration profiles of species R simulated with SP.](https://oliverrdz.xyz/wp-content/uploads/2020/04/Fig3_xCR.png)