## Definition
**`channel = pywarraychannels.channels.Geometric(antenna_RX, antenna_TX, K = 128, f_c = 60e9, B = 1.760e9, filter = RCFilter(), bool_sync = True)`**

**Parameters**:
* `antenna_RX` (object)<br/>
Receiver antenna. See [antennas](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas) for more information.
* `antenna_TX` (object)<br/>
Transmitter antenna. See [antennas](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.antennas) for more information.
* `K` (int, optional)<br/>
Number of carriers.
* `f_c` (float, optional)<br/>
Central frequency.
* `B` (float, optional)<br/>
Bandwidth.
* `filter` (object, optional)<br/>
Time filter effect, by default a raised cosine filter with no rolloff, a.k.a. a sinc filter. See [filters](https://github.com/Joanguitar/pywarraychannels/wiki/pywarraychannels.filters) for more information.
* `bool_sync` (boolean, optional)<br/>
Whether or not the time of arrival of the earliest path is set to 0 or not. Not setting this to `True` can lead to unrealistic ranging applications, so use it under discretion.

## Methods:
### `build(rays)`
Builds the channel matrix for the selected rays, to be later considered for measurements.

**Parameters**<br/>
* `rays` (iterable or object)<br/>
If rays is not a Geometric rays object, then `rays[ii]` must contain the information of the `ii`-th path as a length-7 array_like sorted as (phase, time of flight, power gain (negative for loss), azimuth direction of arrival, elevation direction of arrival, azimuth direction of departure, elevation direction of departure).
The units are set to degrees, seconds and dBi.

### `measure(signal = [np.sqrt(K)], mode = "Pairs")`
Measures the channel using the antennas codebooks.<br/>

**Parameters**<br/>
* `signal` (array_like, optinal)<br/>
Transmitted signal, a signal pulse by default.

* `mode` (string, optinal)<br/>
`"Pairs"` for measuring all RX-TX codebook pair combinations or `"Sequential"` for measuring the diagonal pair combinations of beam-patterns, in this case the number of beam-patterns on both antenna codebooks must be equal.

**Returns**<br/>
* `measure` (numpy complex 2D or 3D array)<br/>
If `mode == "Pairs"` then `measure` is a numpy complex 3D array containing the measurement for the `ii_rx`-th receiving beam-pattern matched with the `ii_tx`-th transmitter beam-pattern at sample `ii_t` in `measure[ii_rx, ii_tx, ii_t]`.
Else if `mode == "Sequential"` then `measure` is a numpy complex 2D array containing the measurement for the `ii`-th receiving beam-pattern matched with the `ii`-th transmitter beam-pattern at sample `ii_t` in `measure[ii, ii_t]`.