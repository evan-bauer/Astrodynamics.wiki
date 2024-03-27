# Trajectory Simulation

This page covers the procedures used when simulating satellites' motion about primary objects and the formulae used to arrive at these individual solutions.

Below are the methods for determination of a satellite's motion based on the type of trajectory (circular, elliptical, parabolic, hyperbolic):
* [ODE integration (any trajectory)](#ode-integration)
* [Analytical (circular)](#analytical)
* [Bessel summation (elliptical)](#bessel)
* [Newton-Raphson (hyperbolic)](#newton)

<a name="ode-integration"/> 

## ODE Integration - Any Trajectory

Simulating a satellite's orbit using ordinary differential equation integration is the most physically intuitive method for estimating the motion of the satellite, as it relies on Newtonian gravitational physics. However, ODE integration is also subject to fluctuation as each subsequent data point is dependent on the solution to the previous points.

The only data necessary to compute the motion of a satellite is the system's [standard gravitational parameter](https://en.wikipedia.org/wiki/Standard_gravitational_parameter) $`\mu`$, the Cartesian state vectors for position $`\vec{r}`$ and velocity $`\vec{v}`$ and a continuous array of times to perform integration for.

From the initial position $`\vec{r_0}`$ and velocity $`\vec{v_0}`$ of the satellite, the change in velocity after $`\Delta t`$ is given by:

$$\begin{align}
\tag{}
r_0 &= x_0 \hat{x} + y_0 \hat{y} + z_0 \hat{z} \\
\ddot{x} &= - \frac{\mu x_0}{|\vec{r}|^3} \\
\ddot{x} &= - \frac{\mu x_0}{|\vec{r}|^3} \\
\end{align}$$

<a name="analytical"/> 

## Analytical - Circular Trajectories

Circular trajectories are the simplest orbits to predict as it is a special case of an elliptical orbit.

First, circular trajectories are unique in that the eccentricity $`e=0`$, and therefore the semi-major axis $`a`$ is identical to the satellite's radial distance $`r`$ from the system's center of mass. This necessarily implies that the magnitude of the orbital velocity $`|\vec{v}|`$ is constant.

From Kepler's Third Law, the orbital period of a satellite in a bound orbit ($`e<1`$) is proportional to $`a^3`$:

$$\begin{equation}
\tag{}
T^2 \propto a^3
\end{equation}$$

The mean angular motion of the satellite in its circular orbit is then closely related to the above, and is therefore useful in determining the true anomaly $`\nu`$ of the satellite along its orbit after $`\Delta t`$ span of time from $`\nu_0`$. Given that the mean anomaly $`M`$ is equivalent to the true anomaly, the mean angular motion $`n`$ of the satellite is proportional to the system's standard gravitational parameter $`\mu`$:

$$\begin{equation}
\tag{}
n = \sqrt{\frac{\mu}{a^3}}
\end{equation}$$

Then, Kepler's equation can be used in conjunction with the equation for mean angular motion to determine the true anomaly of the satellite from its initial mean anomaly $`M_0`$ (which in the case of circular orbits is identical to $`\nu_0`$) after length of time $`\Delta t`$:

$$\begin{align}
\tag{}
M - M_0 &= n (t - t_0) \\
\nu - \nu_0 &= n (t - t_0) \\
\nu &= n \Delta t + \nu_0
\end{align}$$

Finally, the Cartesian state vectors representing the position and velocity vectors is calculated by supplying the `keplerian_2_cartesian` function with $`\mu`$ and the dictionary of Keplerian orbital elements for each increment of time.

<a name="bessel"/> 

## Bessel Summation - Elliptical Trajectories




<a name="newton"/> 

## Newton-Raphson Method - Hyperbolic Trajectories