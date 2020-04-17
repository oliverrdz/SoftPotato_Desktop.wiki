Soft Potato is an open source electrochemistry simulator written in Python; it is based on the Modelling in Electrochemistry lectures given by [Dr. Guy Denuault](https://www.southampton.ac.uk/chemistry/about/staff/gd.page) (to whom I thank and acknowledge for his many comments and long discussions). Soft Potato uses finite differences to simulate potential steps and potential sweep experiments as well as any combination of both. At the moment it assumes:
+ Planar diffusion.
+ Only O present in solution at t = 0.
+ Butler-Volmer kinetics.
+ Double layer capacitance and solution resistance.

It requires:
+ Python 3+
+ Numpy
+ Scipy
+ Matplotlib

Its modular nature allows for the construction of specific potential waveforms as well as the simulation of varying parameters. The following techniques are explained in their respective wiki pages:
+ Chronoamperometry
+ Cyclic voltammetry
+ Multi pulse
+ Sampled current voltammetry
+ Combination of sweeps and steps

The general usage is as follows:
```python
# 1.- Import modules:
import waveforms as wf
import solver as sol
import plots as plot

# 2.- Add parameters (optional):
DR = 1e5 # cm2/s, diffusion coefficient of R
DO = 1e5 # cm2/s, diffusion coefficient of O

# 3.- Generate waveform:
t, E = wf.sweep() # creates waveform with default values

# 4.- Solve:
i, X, CR, CO = sol.fd(t, E, DR = DR, DO = DO)

# 5.- Plot:
plot.iE(E, i)

```
The previous code produces the following plot:

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/CV_home.png]]
