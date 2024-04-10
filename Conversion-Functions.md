# Conversion Functions

> [!WARNING]  
> This page is under construction and thus incomplete. 

Below are the various conversions functions currently defined in Astrodynamics, including conversion between Keplerian orbital elements and Cartesian state vectors (and *vice-versa*) as well as more straightforward conversions:
* [Trajectory determination](#traj-det)
  - [Keplerian to Cartesian](#kep2cart)
  - [Cartesian to Keplerian](#cart2kep)
* [Anomaly conversion](#anomaly)
  - [Mean to true](#mean-true)
  - [Mean to eccentric](#mean-ecc)
  - [Mean to hyperbolic](#mean-hyp)

<a name="traj-det">

## Trajectory determination

Conversions between Cartesian the state vectors (position $`\vec{r}`$ and velocity $`\vec{v}`$) and the six Keplerian orbital elements (semi-major axis $`a`$, eccentricity $`e`$, inclination $`i`$, longitude of the ascending node $`\Omega`$, argument of periapsis $`\omega`$, and true anomaly $`\nu`$) are a fair bit more complicated conversions than those discussed later on this page, as they contain many more degrees of freedom.

The relevant sources for these functions will, of course, be provided, as neither of these functions are totally written from scratch by myself, though I have made fairly significant alterations to the original code to best suit this project.

<a name="kep2cart">

### Keplerian to Cartesian

The `keplerian_2_cartesian` (abbr. K2C) function takes a two-body system's standard gravitational parameter and a dictionary of Keplerian orbital elements and computes the equivalent Cartesian state vectors.

The first thing K2C does is verify that the signs of the semi-major axis and eccentricity are consistent with their implications:

$$\begin{align}
a > 0 &\implies e < 1  \tag{1.1} \\
a < 0 &\implies e > 1  \tag{1.2}
\end{align}$$


<a name="cart2kep">

### Cartesian to Keplerian

The `cartesian_2_keplerian` function takes a two-body system's standard gravitational parameter and a dictionary of Cartesian state vectors and computes the corresponding Keplerian orbital elements.


<a name="anomaly">

## Anomaly conversion

xyz

<a name="mean-true">

### Mean to true

xyz

<a name="mean-ecc">

### Mean to eccentric

xyz

<a name="mean-hyp">

### Mean to hyperbolic

xyz