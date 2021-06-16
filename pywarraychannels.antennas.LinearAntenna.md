## Definition
**`antenna = pywarraychannels.antennas.LinearAntenna(N, dir = [1, 0, 0], uncertainty = Static())`**

**Parameters**:
* `N` (int)<br/>
Number of antenna elements.
* `dir` (array_like, optional)<br/>
3D vector indicating the separation between antenna elements.
The ii-th antenna element will correspond to the location `ii*np.array(dir)`.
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
Sets the antenna codebook to a reduced codebook of `n` beam-patterns based in the sector beam-pattern design in [repository](https://github.com/Joanguitar/beam-patterns).

**Parameters**:
* `n` (int)<br/>
Number of beam-patterns in the codebook.
* `overlap` (boolean)<br/>
Whether or not the codebook design must consider a slight overlap between beam-patterns.