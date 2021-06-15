## Definition
**`antenna = pywarraychannels.antennas.Antenna(antenna_elements, uncertainty = Static())`**

**Parameters**:
* `antenna_elements` (array_like)<br/>
`antenna_elements[ii]` (array_like) must contain the 3D position of the ii-th antenna element. Units are in half wave length.
* `uncertainty` (object, optional)<br/>
Defines an uncertainty of the antenna, the default value is pywarraychannels.uncertainties.Static().

## Methods:
### `update_uncertainty()`
applies the update method to the chosen uncertainty.
### `set_codebook(codebook)`
updates the antenna codebook (DFT based by default) to the one defined by `codebook`.

**Parameters**<br/>
* `codebook` (array_like)<br/>
`numpy.shape(codebook)` must be `[Na, Nb]` for `Na` equal to the number of antennas ante `Nb` equal to the number of beam-patterns in the codebook.

### `steering_vector(dir)`
computes the steering vector of the antenna in the direction(s) defined by `dir`.<br/>

**Parameters**<br/>
* `dir` (array_like)<br/>
direction(s) the steering vector will be computed for must be either a 3D-like array_like or each element `dir[ii]` must be a 3D-like array_like. Normalization is applied previous to calculation.

**Returns**<br/>
* `strv` (numpy complex 1D or 2D array)<br/>
If `dir` is a 3D-like array_like then `strv[ii_a]` has the weight of the ii_a-th antenna correponding to the sterring vector in the direction defined by `dir`. Else, `strv[ii_a, ii_d]` has the weight of the ii_a-th antenna correponding to the sterring vector in the direction defined by `dir[ii_d]`.

### `array_factor(dir)`
computes the array factor of the antenna in the direction(s) defined by `dir`.<br/>

**Parameters**<br/>
* `dir` (array_like)<br/>
direction(s) the array factor will be computed for must be either a 3D-like array_like or each element `dir[ii]` must be a 3D-like array_like. Normalization is applied previous to calculation.

**Returns**<br/>
* `arrf` (numpy complex 1D or 2D array)<br/>
If `dir` is a 3D-like array_like then `arrf[ii_b]` has the weight of the ii_b-th beam-pattern correponding to the array factor in the direction defined by `dir`. Else, `arrf[ii_b, ii_d]` has the weight of the ii_b-th beam-pattern correponding to the array factor in the direction defined by `dir[ii_d]`.