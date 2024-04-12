This page covers the various functions defined to compute specific physical quantities, and are largely defined for convenience. Also included on this page are the two functions related to making patched-conic approximations when a simulated satellite crosses a celestial body's gravitational [sphere of influence](https://en.wikipedia.org/wiki/Sphere_of_influence_(astrodynamics)) (SOI).

> [!WARNING]
> This page is still under construction and thus incomplete.

* [Conic patching functions](#patched-conics)
   - [Escaping a SOI](#escape)
   - [Entering a SOI](#encounters)
* [Physical quantities](#physical-quantities)

<a name="patched-conics"/>

## Conic patching functions

The [conic patching](https://en.wikipedia.org/wiki/Patched_conic_approximation) functions are defined to streamline the otherwise tedious process of copying a system and computing the new trajectory of a satellite which has crossed a massive object's SOI.

For sake of clarity, we will refer to the dominant gravitational source as a star ($`\odot`$), the secondary gravitational source as a planet ($`\oplus`$), and the object on an escape trajectory is the satellite ($`\oslash`$). Despite being referred to as planets/stars, the function produces similar results with a satellite escaping the SOI of a moon, a moon's moon, etc.

<a name="escape"/>

### Escaping a SOI

The `escape` function takes two `Satellite` objects (one is the object on an escape trajectory (the satellite), the other is the initial primary of the former (the planet)) and computes the new state of the system at the time of a satellite escaping a more massive satellite's SOI, and finally returns a new `System` object with the relevant conic sections patched.

Making the patched conic approximation for a satellite escaping a SOI is pretty straightforward vector addition, though admittedly, it is difficult to represent mathematically in a neat fashion:

$$\begin{align}
\vec{r}_{\oslash \text{ wrt } \odot} &= \vec{r} _{\oslash \text{ wrt } \odot} + \vec{r} _{\oslash \text{ wrt } \oplus} \tag{1.1}
\end{align}$$

$$\begin{align}
\vec{v}_{\oslash \text{ wrt } \odot} &= \vec{v} _{\oslash \text{ wrt } \odot} + \vec{v} _{\oslash \text{ wrt } \oplus} \tag{1.2}
\end{align}$$

Translated to English, the position of the satellite with respect to (abbr. wrt) the star is the sum of the position of the planet to the star and the position of the satellite with respect to the planet, and same goes for finding the velocity vector. From here, the trajectory parameters are calculated using the [`cartesian_2_keplerian`](Conversion-Functions#cart2kep) function, which returns the six Keplerian orbital elements of the satellite in its trajectory relative to the star.

<a name="encounters"/>

## Entering a SOI

When it comes to a satellite on a trajectory around a star, when the satellite enters (encounters) the SOI of a planet, the patched conic approximation dictates that the satellite is only influenced by the gravitational force of the planet. In reality, this is inaccurate; any object with mass experiences the gravitational force from another object with mass regardless of the distance between the two. In practice, the scale of the numbers we're working with is so great that the force of gravity from a more distant, more massive body is effectively negligible for short-term considerations. Conversely, this discrepancy *does* play a role in the long-term evolution of a multiple-body system, like those resulting in the evolution of planetary orbits over the course of millions of years, or the very gradual increase of the [Moon's semi-major axis](https://www.nasa.gov/missions/laser-beams-reflected-between-earth-and-moon-boost-science/) in it orbit around Earth.

<a name="physical-quantities"/>

## Physical quantities


