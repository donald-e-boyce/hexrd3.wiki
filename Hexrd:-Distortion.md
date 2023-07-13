# Distortion in Hexrd

The abstract base class for distortion is `DistortionABC`, located in the `hexrd.distortion` package.
A distortion class has `apply` and `apply_inverse` methods. The `apply` method applies the distortion
correction, and `apply_inverse` applies the distortion to a corrected field. 
Each class also has a `maptype` attribute that gives a name to the particular subclass and is used 
in a dictionary to lookup distortion classes by name.

