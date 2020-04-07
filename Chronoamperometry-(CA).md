### Chronoamperometry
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
### Validation
