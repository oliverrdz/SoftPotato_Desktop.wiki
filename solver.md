### Finite differences for planar diffusion
```python
>>>import solver as sol
>>>help(sol.fd)
Help on function fd in module solver:

fd(t, E, n=1, A=1, E0=0, COb=0, CRb=5e-06, DO=1e-05, DR=1e-05, ks=1000.0, alpha=0.5)
    Solves the Fick's laws for planar diffusion using explicit finite differences.
    Returns the calculated arrays of the current (i), distance (X) and concentration profiles of O and R (CO and CR respectively)
        
    Parameters
    ----------
    t:      s, time numpy array
    E:      V, potential numpy array
    n:      number of electrons (n = 1)
    A:      cm2, geometrical area of the electrode (A = 1 cm2)
    E0:     V, standard potential (E0 = 0 V)
    COb:    mol/cm3, bulk concentration of species O (0 mol/cm3)
    CRb:    mol/cm3, bulk concentration of species R (5e-6 mol/cm3)
    DO:     cm2/s, diffusion coefficient of species O (1e-5 cm2/s)
    DR:     cm2/s, diffusion coefficient of species R (1e-5 cm2/s)
    ks:     cm/s, standard rate constant for electron transfer (1e3 cm/s)
    alpha:  transfer coefficient (0.5)
    
    Returns
    -------
    i:      A, current array
    X:      cm, distance array
    CR:     mol/cm3, concentration matrix of species R [X, t]
    CO:     mol/cm3, concentration matrix of species O [X, t]
    
    Examples
    --------
    >>>import solver as sol
    >>>i, X, CR, CO = sol.fd(t, E, n, A, E0, COb, CRb, DO, DR, ks, alpha)
```
### Finite differences to solve the Randless circuit with planar diffusion

```python
>>>import solver as sol
>>>help(sol.fd_CdRu)
Help on function fd in module solver:

fd_CdRu(t, E, n=1, A=1, E0=0, COb=0, CRb=5e-06, DO=1e-05, DR=1e-05, ks=1000.0, alpha=0.5, Cd = 20e-4, Ru = 100)
    Solves the Randless circuit with planar diffusion using explicit finite differences.
    Returns the calculated arrays of the current (i), distance (X) and concentration profiles of O and R (CO and CR respectively)
        
    Parameters
    ----------
    t:      s, time numpy array
    E:      V, potential numpy array
    n:      number of electrons (n = 1)
    A:      cm2, geometrical area of the electrode (A = 1 cm2)
    E0:     V, standard potential (E0 = 0 V)
    COb:    mol/cm3, bulk concentration of species O (0 mol/cm3)
    CRb:    mol/cm3, bulk concentration of species R (5e-6 mol/cm3)
    DO:     cm2/s, diffusion coefficient of species O (1e-5 cm2/s)
    DR:     cm2/s, diffusion coefficient of species R (1e-5 cm2/s)
    ks:     cm/s, standard rate constant for electron transfer (1e3 cm/s)
    alpha:  transfer coefficient (0.5)
    Cd:     F, capacitance (20e-4 F)
    Ru:     ohms, solution resistance (100 ohms)
    
    Returns
    -------
    i:      A, current array
    X:      cm, distance array
    CR:     mol/cm3, concentration matrix of species R [X, t]
    CO:     mol/cm3, concentration matrix of species O [X, t]
    
    Examples
    --------
    >>>import solver as sol
    >>>i, X, CR, CO = sol.fd_CdRu(t, E, n, A, E0, COb, CRb, DO, DR, ks, alpha, Cd, Ru)
```