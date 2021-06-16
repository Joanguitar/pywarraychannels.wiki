## Definition
**`antenna = pywarraychannels.antennas.RectangularAntenna(N, dir = [[1, 0, 0], [0, 1, 0]], uncertainty = Static())`**

**Parameters**:
* `N` (int)<br/>
Length-2 iterable of int's indicating the number of antenna elements in each dimension.
* `dir` (array_like, optional)<br/>
length-2 iterable of 3D vectors indicating the separation between antenna elements in each dimension.
The `(ii_0*N[1]+ii_1)`-th antenna element will correspond to the location `ii_0*np.array(dir[0])+ii_1*np.array(dir[1])`.
* `uncertainty` (object, optional)<br/>
Defines an uncertainty of the antenna, the default value is pywarraychannels.uncertainties.Static().

## Methods:
### `update_uncertainty()` [Inherited](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas.Antenna#update_uncertainty)
applies the update method to the chosen uncertainty.

### `set_codebook(codebook)` [Inherited](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas.Antenna#set_codebook)
updates the antenna codebook (DFT based by default) to the one defined by `codebook`.

### `steering_vector(dir)` [Inherited](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas.Antenna#steering_vector)
computes the steering vector of the antenna in the direction(s) defined by `dir`.<br/>

### `array_factor(dir)` [Inherited](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas.Antenna#array_factor)
computes the array factor of the antenna in the direction(s) defined by `dir`.<br/>

### `set_reduced_codebook(n, overlap = True)`
Sets the antenna codebook to a reduced codebook of `n[0]*n[1]` beam-patterns based in the sector beam-pattern design in [repository](https://github.com/Joanguitar/beam-patterns).

**Parameters**:
* `n` (array_like)<br/>
2-length array_like of int's indicating the number of beam-patterns in each dimension for the codebook.
The total number of elements of the codebook is thus given by `n[0]*n[1]`
* `overlap` (boolean)<br/>
Whether or not the codebook design must consider a slight overlap between beam-patterns.