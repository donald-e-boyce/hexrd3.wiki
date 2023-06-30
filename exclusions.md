As of release 0.9.3.

### New parameters
The new parameters set exclusions based on the minimum and maximum values
of d (lattice spacing), two theta, structure factor and powder intensity.

     - dmin, dmax: limits for d
     - tthmin, thhmax: limits for 2-theta
     - sfacmin, sfacmax: limits on structure facttor (ratio to max)
     - pintmin, pintmax: limits on powder intensity (ratio to max)
     - min_sfac_ratio: deprecated (only in material config)

   - added reset_exclusions parameter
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
