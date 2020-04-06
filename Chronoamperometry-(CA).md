### Single pulse
Simulating chronoamperometry experiments with Soft Potato is very easy. Using the default parameters:

```python
## Import modules:
import waveforms as wf
import solver as sol
import plots as plot

## Generate potential waveform and time arrays:
t, E = wf.step()

## Solve:
i, x, cR, cO = sol.fd(t, E)

## Plot:
plot.ti(t, i)
```

### Multi pulse
The modular design of SP allows for the simulation of any number of consecutive pulses. This is done by generating a continuous potential waveform that includes all the pulses. Assuming that each pulse will last for 1 s, the first pulse will start at _t_ = 0 and the second pulse at _t_ = 1. To account for the different initial times of the pulses, the function _wf.step()_ contains the parameter _tini_ with a default value of 0. Then, each pulse needs to be created independently of the others and concatenated to create single continuos potential and time arrays:

```python
## Import modules:
import waveform as wf
import solver as sol
import plots as plot
import numpy as np

## Generate steps independently:
t1, E1 = wf.step(tini = 0)
t2, E2 = wf.step(tini = 1)

## Concatenate to create continuos waveform
t = np.concatenate([t1, t2])
E = np.concatenate([E1, E2])
```

In this way, the solver can be called in the typical way:

```python
## Solving:
i, x, cR, cO = sol.fd(t, E)

## Plotting:
plot.tE(t, E)
plot.ti(t, i)
```

