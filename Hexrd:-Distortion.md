# Distortion in Hexrd

The abstract base class for distortion is `DistortionABC`, located in the `hexrd.distortion` package.
A distortion class has `apply` and `apply_inverse` methods. The `apply` method applies the distortion
correction, and `apply_inverse` applies the distortion to a corrected field. 
Each class also has a `maptype` attribute that gives a name to the particular subclass and is used 
in a dictionary to lookup distortion classes by name.

The `apply` method is used in convert Cartesian coordinate to angles, and `apply_inverse` is used in convertings
angles back to Cartesian coordinates. 
The distortion is used in a few other places as well, such as computing pixel angles and sizes and simulating
a Laue pattern.

## GE41RT
The main distortion class available in hexrd is the GE41RT. 
This class models the distortion on the GE detector as a barrel distortion.
Barrel distortion is a radial rescaling, but the GE41RT modifies this somewhat.

The model for distortion correction is this.
If $(x, y)$ is an input point and $(\bar{x}, \bar{y})$ are the corrected values, then the rescaling is given by 
```math
(\bar{x}, \bar{y}) = f(r, \eta) (x, y),
```
where
```math
f(r, \eta) = 1 + c_1 \rho^{\alpha_1} \cos(2\eta) + c_2 \rho^{\alpha_2}\cos(4\eta) + c_3\rho^{\alpha_3})
```
In the above equation, $\rho = r/r_{max}$ with $r = \sqrt{x^2 + y^2}$; $r_{max}$ is the maximum value of $r$ 
for the detector; $\eta$ is the polar angle of $(x, y)$; and $c_1, c_2, c_3, \alpha_1, \alpha_2,$ and $\alpha_3$ are model parameters.


## Barrel Distortion
Barrel distortion is a type of distortion that arises when a lens magnifies less as you move radially from the center,
while pincushion distortion is when the lens magnifies more as you move radially from the center.

There are several models for barrel distortion, but a standard one 

### References
1. [wikipedia](https://en.wikipedia.org/wiki/Distortion_(optics))
2. [Brown's distortion model](https://www.foamcoreprint.com/blog/what-are-calibration-targets)
3. [Drap, Lefevere, 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4934233/)## Discussion

