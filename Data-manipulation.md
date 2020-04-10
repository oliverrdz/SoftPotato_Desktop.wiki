### Exporting data to a txt file
```python
import waveforms as wf
import solver as sol
import plots as plot
import numpy as np
import matplotlib.pyplot as plt

t, E = wf.sweep()
i, x, cR, cO = sol.fd(t, E)
plot.iE(E, i)

## Saving data:
data = np.array([E, i]).T # Transposed matrix to export E and i in columns
header = "Cyclic voltammetry at 1 V/s. E / V, i / A" # Comment at the beginning of the file

np.savetxt("CV.txt", data, delimiter = ",", header = header)
```

### Importing data from a .txt file
```python
dataLoaded = np.loadtxt("CV.txt", delimiter = ",") 
# "CV.txt" has two columns, they need to be separated for E and i:
Eloaded = dataLoaded[:,0]
iLoaded = dataLoaded[:,1]
```

### Plotting data
```python
fig1 = plt.figure(1)
ax = plt.subplot(111)
ax.plot(E1, i1, '--r', label = "CV 1")
ax.plot(E2, i2, '-b', label = "CV 2")
plt.xlabel("$E$ / V", fontsize = 18)
plt.ylabel("$i$ / A", fontsize = 18)
plt.xticks(fontsize = 14)
plt.yticks(fontsize = 14)
plt.grid()
plt.tight_layout()
ax.legend(fontsize = 14)
plt.show()
```

### Exporting plot to .png
```python
fig1.savefig("CVs.png")
```

[[https://github.com/oliverrdz/SoftPotato/blob/master/Figs/DM_CVs.png]]

