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
The default value of reset_exclusions is true.


### materials Config
The materials config loads the material. 
On loading, it creates a list of HKLs. The `dmin` parameter is used to truncate the
list of HKLs, not only to set exclusions. Of course, exclusions based on `dmin` are
not necessary since those HKLs are not in the full list.

If reset_exclusions is false then the exclusions read from the material file are used.
This is useful in particular for a material saved from the GUI.
Otherwise, the parameters set the initial exclusions.

The old parameter `min_sfac_ratio` is deprecated. If specified, a warning is issued,
and it is treated as a default value of the new `sfacmin` parameter.
If only `min_sfac_ratio` is specified, it is used as the value of `sfacmin`.
If both are specified, the `sfacmin` value takes precedence.

### fitgrains Config

This sets the HKLs to use in fit-grains.
If reset_exclusions is false, then no exclusions are reset, even if 
the exclusion parameters are specified; it will just use the current exclusions, 
usually those from the material config.
If reset_exclusions is True, then the exclusions are reset according to the new parameters
in the fitgrains config.

One special value, not new to this release, is possible: `tth_max` (note the underscore).
If `tth_max` is false, it is ignored.
If `tth_max` is true, the new parameter `tthmax` is set to instrument max.
If it is a numerical value, then that overrides the new parameter `tthmax` value.

### Process:
     - when material is instantiated, hkl list is generated and exclusions are set
     - when cli.fitgrains is called, new exclusions are set
   - recommendation
     - use new parameters
   - procedures
     - use GUI: use reset_exclusions=False

   you should update
