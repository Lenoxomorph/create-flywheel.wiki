To find the kinetic energy of a flywheel given the dimensions, the density, and the rpm:

## $E_{rotational} = \frac{\pi}{4} * \rho * h * (r^4 - r_i^4) * \omega^2$

where:
* $h$ = height of the flywheel (height of cylinder) $(m)$ (0.5)
* $r$ = Radius of flywheel $(m)$ (2)
* $r_i$ = Radius of flywheel hole $(m)$ (1.8)
* $\rho$ = density of flywheel material $(kg/m^3)$
* $\omega$ = current angular velocity of flywheel $(rad/sec)$
* $rpm$ = current rotations per minute of the flywheel $(rot/min)$

Plugging in the flywheel dimensions gives: (and converting angular velocity to rpm)



## $E_{rotational} = \frac{3439 * \pi^3}{4500000} * \rho * {rpm}^2$

The fraction times the density is what the 'density coefficient' is in the config

$\text{Density Coefficient} = \frac{3439 * \pi^3}{4500000} * \rho$

But, this density coefficient equation is for standard SI units, so converting to SU*min, gives

$\text{Density Coefficient} = \frac{3439 * \pi^3}{1054687500} * \rho$

| Material  | Density (kg/m^3) | Density Coefficient (SU*min * s^-2) | Max Energy (SU*min) |
| ------------- | ------------- | ------------- | ------------- |
| Andesite Casing  | 850 | 0.085  |  5,898.24  |
| Copper Casing  | 4500 | 0.45  |  58,982.4  |
| Brass Casing  | 8700 | 0.88  |  58,982.4  |
| Train Casing  | 17400 | 1.76  |  117,964.8  |

The andesite casing is based on wood's real life density and brass casing is brass's density.

In attempt to make the numbers nice though, the density coefficients have been adjusted to this:

| Material | Density Coefficient (SU*min^-1) | Max Energy (SU*min) |
| ------------- | ------------- | ------------- |
| Andesite Casing | 0.125  |  8,192  |
| Copper Casing  |  0.5  |  32,768  |
| Brass Casing | 1  |  65,536  |
| Train Casing | 2  |  131,072  |