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


     - min_sfac_ratio: deprecated (only in material config)

   - added parameter
   - materials config
     - sets basic set of material exclusions
     - if reset_exclusions is False, then no exclusions are reset,
       use the exclusions read from the file
     - if reset_exclusions is True, then reset according to the new parameters
       in the material config
     - special values: dmin, which is used in instantiating the material
       and eliminates any hkls with dmin below threshold; other parameters
       only set exclusions; note that dmin is not speical in fit-grains config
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
