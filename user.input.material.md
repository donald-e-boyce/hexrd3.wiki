Material Input
================
This section tells which material to use and sets parameters related to the HKLs you want to use.
The `dmin` gives a hard cutoff on which rings to use and usually corresponds to the largest ring
on the detector. The `min_sfac_ratio` gives an initial selection of active HKLs.
The `tth_width` tells how wides a band about the rings to use for data processing.  

Keywords
------------

* `definitions` - path of the file with material definitions
* `active` - the name of the active material
* `tth_width` - (default=0.25) the two theta range **in degrees**; 
  this gives the angular distance about each diffraction ring to use for analysis
* `dmin`: (default=0.5) this sets the minimimum d-spacing **in angstroms** for diffraction rings; 
  this determines which HKLs are available for analysis
* `min_sfac_ratio`: (default=None, not used) this sets a minimum structure factor ratio, relative to the ring with highest structure factor; 
  HKLs with below this value will be marked as inactive

Example
----------
This example comes from a calibration using a ruby crystal.

```
material:
  definitions: materials.h5
  active: ruby
  dmin: 0.7
  tth_width: 0.2 # defaults to 0.25 degrees
  min_sfac_ratio: 0.05
```
