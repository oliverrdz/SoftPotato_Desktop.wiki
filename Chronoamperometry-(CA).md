### Chronoamperometry
Simulating chronoamperometry experiments with Soft Potato is very easy. Using the default parameters:

```python
## Import modules:
import waveforms as wf
import solver as sol
import plots as plot

## Define parameters, the rest left as defaults
n = 1           # number of electrons
F = 96485       # C/mol, Faraday constant
A = 1           # cm2, geometrical area
CRb = 5e-6      # mol/cm3, bulk concentraion of R
DR = 1e-5       # cm2/s, diffusion coefficient of O

## Generate potential waveform and time arrays:
t, E = wf.step()

## Solve:
i, x, cR, cO = sol.fd(t, E, n = n, A = A, CRb = CRb, DR = DR)

## Plot:
plot.ti(t, i)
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