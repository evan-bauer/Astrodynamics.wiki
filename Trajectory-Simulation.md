# Trajectory Simulation

This page covers the procedures used when simulating satellites' motion about primary objects and the formulae used to arrive at these individual solutions.

Below are the methods for determination of a satellite's motion based on the type of trajectory (circular, elliptical, parabolic, hyperbolic):
* [ODE integration (any trajectory)](#ode-integration)
* [Analytical (circular)](#analytical)
* [Bessel summation (elliptical)](#bessel)
* [Newton-Raphson (hyperbolic)](#newton)

<a name="ode-integration"/> 

## ODE Integration - Any Trajectory

Simulating a satellite's orbit using ordinary differential equation integration is perhaps the most physically intuitive method for estimating the motion of the satellite, as it relies on Newtonian gravitational physics. However, ODE integration is also subject to fluctuation as each subsequent data point is dependent on the solution to the previous points.

The only data necessary to compute the motion of a satellite is the system's [standard gravitational parameter](https://en.wikipedia.org/wiki/Standard_gravitational_parameter) $`\mu`$, the Cartesian state vectors for position $`\vec{r}`$ and velocity $`\vec{v}`$ and a continuous array of times to perform integration for.

From the initial position $`\vec{r_0}`$ and velocity $`\vec{v_0}`$ of the satellite, the change in velocity in each direction is given by:

$$\begin{align}
r_0 &= x_0 \hat{x} + y_0 \hat{y} + z_0 \hat{z}  \tag{1.1} \\
\ddot{x} &= - \frac{\mu}{|\vec{r}|^3} x_0 \hat{x} \tag{1.2} \\
\ddot{y} &= - \frac{\mu}{|\vec{r}|^3} y_0 \hat{y} \tag{1.3} \\
\ddot{z} &= - \frac{\mu}{|\vec{r}|^3} z_0 \hat{z} \tag{1.4} \\
\end{align}$$

Which then is fed back into the [SciPy `odeint` function](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.odeint.html) along with the initial velocity $`\vec{v_0}`$ for integration to determine the position and velocity vectors after time $`\Delta t`$. The "new" state vectors are then fed back into the equations for acceleration to continue the integration for every increment in the range of times being simulated.

Lastly, though not necessary for plotting, the Cartesian state vectors are used to determine the eccentricity vector $`\vec{e}`$:

$$\begin{align}
\tag{2}
\vec{e} = \frac{1}{\mu} \vec{v} \times (\vec{r} \times \vec{v}) - \frac{\vec{r}}{|\vec{r}|}
\end{align}$$

Which can be used to determine the true anomaly $`\nu`$ of the satellite:

$$\begin{align}
\tag{3}
\theta &= \arccos \left( \frac{\vec{e} \cdot \vec{r}}{|\vec{e}| |\vec{r}|} \right)
\end{align}$$

$$\begin{align}
\tag{4}
\nu &= \begin{cases}
   \theta & \text{if  $\vec{e} \cdot \vec{r} < 0$ or $\vec{e} \ge 1$} \\
   360 - \theta & \text{otherwise}
\end{cases}
\end{align}$$

And the rest of the Keplerian elements can be computed using the `cartesian_2_keplerian` function.

<a name="analytical"/> 

## Analytical - Circular Trajectories

Circular trajectories are the simplest orbits to predict as it is a special case of an elliptical orbit.

First, circular trajectories are unique in that the eccentricity $`e=0`$, and therefore the semi-major axis $`a`$ is identical to the satellite's radial distance $`r`$ from the system's center of mass. This necessarily implies that the magnitude of the orbital velocity $`|\vec{v}|`$ is constant.

From Kepler's Third Law, the orbital period of a satellite in a bound orbit ($`e<1`$) is proportional to $`a^3`$:

$$\begin{equation}
\tag{5}
T^2 \propto a^3
\end{equation}$$

The mean angular motion of the satellite in its circular orbit is then closely related to the above, and is therefore useful in determining the true anomaly $`\nu`$ of the satellite along its orbit after $`\Delta t`$ span of time from $`\nu_0`$. Given that the mean anomaly $`M`$ is equivalent to the true anomaly, the mean angular motion $`n`$ of the satellite is proportional to the system's standard gravitational parameter $`\mu`$:

$$\begin{equation}
\tag{6}
n = \sqrt{\frac{\mu}{a^3}}
\end{equation}$$

Then, Kepler's equation can be used in conjunction with the equation for mean angular motion to determine the true anomaly of the satellite from its initial mean anomaly $`M_0`$ (which in the case of circular orbits is identical to $`\nu_0`$) after length of time $`\Delta t`$:

$$\begin{align}
M - M_0 &= n (t - t_0)  \tag{7.1} \\
\nu - \nu_0 &= n \Delta t  \tag{7.2} \\
\nu &= n \Delta t + \nu_0 \tag{7.3}
\end{align}$$

Finally, the Cartesian state vectors representing the position and velocity vectors is calculated by supplying the `keplerian_2_cartesian` function with $`\mu`$ and the dictionary of Keplerian orbital elements for each increment of time.

<a name="bessel"/> 

## Bessel Summation - Elliptical Trajectories

Elliptical trajectories are most accurately calculated by determining the initial mean eccentric anomaly $`M_{E_0} = E_0`$ and using the mean angular motion to estimate the eccentric anomaly. The mean anomaly $`M`$
in terms of the eccentric anomaly $`E`$ is given by:

$$\begin{align}
M  &= E - e \sin{E} \tag{8}
\end{align}$$

And thus there is not an analytical solution to solve for the eccentric anomaly as a function of time and must be solved numerically. If it is assumed $`t_0 = 0`$, the initial eccentric anomaly $`E_0`$ can be computed from the initial true anomaly $`\nu_0`$, which in turn can be expressed as the initial mean anomaly $`M_0`$:

$$\begin{align}
E_0 &= \arctan \left( \sqrt{1 - e^2} \frac{\sin \nu_0}{e + \cos \nu_0} \right) \tag{9.1} \\
M_0 &= E_0 - e \sin{E_0} \tag{9.2}
\end{align}$$

Which can be substituted into Kepler's equation:

$$\begin{align}
M - M_0 &= n (t - t_0) \tag{10.1} \\
M - M_0 &= E - \sin{E} - \left(E_0 - \sin{E_0} \right) \tag{10.2}
\end{align}$$

Due to the lack of a closed-form solution, the relations can be solved via the Newton-Raphson root-finding method and expressed as a Fourier series including a [Bessel function](https://en.wikipedia.org/wiki/Bessel_function) of the first kind $`J_x`$ as such:

$$\begin{align}
E &= M(t) + 2 \sum^{\infty}_{x=1}{\frac{J_n(xe)}{x} \sin(xM(t))} \tag{11}
\end{align}$$

<a name="newton"/> 

## Newton-Raphson Method - Hyperbolic Trajectories