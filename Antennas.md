pywarraychannels.antennas

## Antenna
Generic antenna array defined by the position of its elements
<details><summary>Usage</summary>

**`antenna = pywarraychannels.antennas.Antenna(antenna_elements, uncertainty = Static())`**
### Parameters:
* **`antenna_elements`: array_like**<br/>antenna_elements[ii] must contain the position of the ii-th antenna element. Units are in half wave length.
* **`uncertainty`: object, optional**<br/>Defines an uncertainty of the antenna, the default value is pywarraychannels.uncertainties.Static().

### Methods:
* **`update_uncertainty()`**: applies the update method to the chosen uncertainty.
* **`set_codebook(codebook)`: codebook:array_like**: updates the antenna codebook (DFT based by default) to the one defined by `codebook`. Note that the shape of codebook in the first dimension must be equal to the number of antenna elements.
* **`steering_vector(dir)`: dir: array_like**: computes the steering vector of the antenna in the direction(s) defined by `dir`. Note that `dir` must either be 

</details>

## LinearAntenna
Uniform linear antenna array, the orientation and spacing of the antenna can be defined

## RectangularAntenna
Uniform rectangular antenna array, the orientation and spacing of each dimension can be defined