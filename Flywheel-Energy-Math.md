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

## $\text{Density Coefficient} = \frac{3439 * \pi^3}{4500000} * \rho$

| Material  | Density (kg/m^3) | Density Coefficient (kg*m^2) | Max Energy (kg * m^2 * s^-2) (256rpm) |
| ------------- | ------------- | ------------- | ------------- |
| Andesite Casing  | 850 | 20  |  1,310,720  |
| Brass Casing  | 8500 | 200  |  13,107,200  |
| Train Casing  | 17000 | 400  |  26,214,400  |

The andesite casing is based on wood's real life density and brass casing is brass's density.