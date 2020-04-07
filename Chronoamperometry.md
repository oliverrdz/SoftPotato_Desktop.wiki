Scripts and figures used in this page:
* Validation/Cottrell.py
* Figs/CA_validation.png
* Figs/CA_error.png

### Chronoamperometry
Simulating chronoamperometry experiments with Soft Potato is very easy. Using the default parameters:

```python
## Import modules:
import waveforms as wf
import solver as sol
import plots as plot

## User parameters for the potential waveform:
Estep = 0.5     # V, potential step
tini = 0        # s, initial time
ttot = 10       # s, total time
dt = 0.1        # s, time step

## User parameters for the simulation
n = 1           # number of electrons
F = 96485       # C/mol, Faraday constant
A = 1           # cm2, geometrical area
CRb = 5e-6      # mol/cm3, bulk concentraion of R
DR = 1e-5       # cm2/s, diffusion coefficient of O

## Generate potential waveform and time arrays:
t, E = wf.step(Estep = Estep, tini = tini, ttot = 10, dt = dt)

## Solve:
i, x, cR, cO = sol.fd(t, E, n = n, A = A, CRb = CRb, DR = DR)

## Plot:
plot.it(t, i, nFig = 1)
```
### Validation
We can use the Cottrell equation and compare it with the simulation:
```python
## Cottrell equation
iCot = n*F*A*CRb*np.sqrt(DR)/np.sqrt(np.pi*t[1:])
```

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/CA_validation.png | alt = Validation]]

The  % error can be calculated as 100*(_iSimulation_ - _iCotrell_)/_iCottrell_:

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/CA_error.png]]

We can see that the simulation converges at around 1 s, which with _dt_ = 0.1 as defined, corresponds to the 10th data point. That is, to ensure precision in the simulations, one should use results from the 10th point onwards, as recomended for finite differences.