As of release 0.9.3.

### New Parameters
The new parameters set exclusions based on the minimum and maximum values
of d (lattice spacing), two theta, structure factor and powder intensity.
The new parameters are:
* `dmin`, `dmax`: limits for lattice spacing (d)
* `tthmin`, `tthmax`: limits for 2-theta
* `sfacmin`, `sfacmax`: limits on structure factor; values are ratio to maximum value
* `pintmin`, `pintmax`: limits on powder intensity; values are ratio to maximum value

The parameter `reset_exclusions` determines whether the exclusions are reset. It
can appear in either the material config or the fitgrains config. If 
false, then exclusions are not reset; current values of the exclusions are kept.
If true, the exclusions are reset according to the new cutoff parameters.


### Materials Config
The materials config loads the material. 
On loading, it creates a list of HKLs. The `dmin` parameter is used to truncate the
list of HKLs, not only to set exclusions. Of course, exclusions based on `dmin` are
not necessary since those HKLs are not in the full list.### 

If reset_exclusions is false then the exclusions read from the material file are used.
Otherwise, the parameters set the initial exclusions.

The old parameter `min_sfac_ratio` is deprecated. If specified, a warning is issued,
and it is treated as a default value of the new `sfacmin` parameter.
If only `min_sfac_ratio` is specified, it is used as the value of `sfacmin`.
If both are specified, the `sfacmin` value takes precedence.


   - fit-grains config
     - sets hkls to use in fit-grains
     - if reset_exclusions is False, then no exclusions are reset,
       just use the current exclusions, usually from the material config
     - if reset_exclusions is True, then reset according to the new parameters
       in the fit-grains config
     - special values: tth_max (note the undescore)
       + if tth_max is True, tthmax becomes instrument max
       + if tth_max is False, ignored
       + if a numerical value, then that overrides the tthmax value
     - 
   - process:
     - when material is instantiated, hkl list is generated and exclusions are set
     - when cli.fitgrains is called, new exclusions are set
   - recommendation
     - use new parameters
   - procedures
     - use GUI: use reset_exclusions=False

   you should update
