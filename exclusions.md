As of release 0.9.3.

In hexrd each material has a list of _HKLs_, which are material directions where
diffraction might be possible. One method of selecting HKLs is by setting _exclusions_,
i.e. by marking certain HKLs as inactive.  In particular, when running the `fit-grains`
operation, you want to use as many HKLs as you can to get the best fit, but you also want to
exlude the ones with the weakest signal or not on the detector, so it makes sense to pick the 
ones to exclude.

When running the command line, exclusions are used in two input (config) sections: the materials
config and the fit-grains config. When a material is loaded, it already has a list of hkls and 
exclusions.  If the material config has a `dmin` parameter, then all hkls with `d < dmin ` are 
eliminated from the HKL list; they are not excluded, which would keep them in the list but mark
them as inactive, so those HKLs are never available. In previous versions, there is a `min_sfac_ratio`
parameter that excludes (marks as inactive) any with structure factor less than the specified value.
After the material is loaded, another option was available when running `fit-grains`.  That was
the `tth_max` parameter, which excludes HKLs which are off the detector.

In this update, we have added new parameters for setting exclusions, and we also allow for the 
possibility of using the saved list of HKLs and exclusions without change.  This is because HKLs
can selected manually in the GUI and saved, and there needs to be a way to use the saved list and
set of exclusions.


### New Parameters
The new parameters set exclusions based on the minimum and maximum values
of d (lattice spacing), two theta, structure factor and powder intensity.
The new parameters are:
* `dmin`, `dmax`: limits for lattice spacing (d)
* `tthmin`, `tthmax`: limits for 2-theta
* `sfacmin`, `sfacmax`: limits on structure factor; values are ratio to maximum value
* `pintmin`, `pintmax`: limits on powder intensity; values are ratio to maximum value

The parameter `reset_exclusions` determines whether the exclusions are reset. It
can appear in either or both the material config or the fitgrains config. If 
false, then exclusions are not changed; current values of the exclusions are kept.
If true, the exclusions are reset according to the new cutoff parameters.
The default value of `reset_exclusions` is true.


### materials Config
The materials config loads the material. 
On loading, it creates a list of HKLs. The `dmin` parameter is used to truncate the
list of HKLs, not only to set exclusions. Of course, exclusions based on `dmin` are
not necessary since those HKLs are not in the full list.

If `reset_exclusions` is false then the hkl list and the exclusions read from the material file are used;
note that the `dmin` parameter is ignored in this case.
This is useful in particular for a material saved from the GUI.
If `reset_exclusions` is true, the hkl list is truncated according to `dmin`, and the 
other exclusion parameters set the initial exclusions.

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
If `tth_max` is true (the default value, if not specified explicitly), the new parameter `tthmax` is set to instrument max.
If it is a numerical value, then that overrides the new parameter `tthmax` value.

Also note that using a `dmin` value less than the value in the material config will have no
effect on the exclusions since there are no HKLs in the list with d-value below the material
config value.

### Recommendations
When running hexrd release 0.9.3 or later, we recommend that you use the new parameters
and be explicit in each section. 
* Explicitly set the `reset_exclusions` parameter
* Use the new parameters in both the material and fitgrains config files
* Stop using the `min_sfac_ratio` parameter
* Use the old `tth_max` as needed, but set it explicitly.

### Examples
In this example, the material is instantiated with a minimum d-spacing of 0.7 angstroms.  
If the reset_exclusions parameter were false, the `dmin` parameter would be ignored, and
the HKL list and exclusions from the material file would be used.
```
material:
  definitions: materials.h5
  active: ruby
  reset_exclusions: true
  dmin: 0.7
```
In this example, the fit-grains is run using HKLs with a structure factor 
at least 5% the maximum and with a two-theta value less than the instrument
maximum.
```
fit_grains:
  reset_exclusions: true
  sfacmin: 0.05
  tth_max: true
```
This is how to run using a material with saved HKLs, as might be exported from the GUI.
```
material:
  definitions: materials.h5
  active: ruby
  reset_exclusions: false

fit_grains:
  reset_exclusions: false
  ...
```

