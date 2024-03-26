# Classes

* [Body](#body)
* [System](#system)
* [Trajectory](#trajectory)
* [Satellite](#satellite)
* [Predict](#predict)

<a name="body"/> 

## Body

A class used to represent a celestial body, like a planet, star, or moon.

### Parameters

> **data** : ***dict***
> * Dictionary containing values for at least `name` and `mass`.
> * Supported keys: `name`, `mass` (in kilograms), `radius` (in meters), `color` (for plotting purposes).
>
> **negligible** : ***bool*** 
> * Whether or not the body's mass and radius is considered to be negligible (for use with artificial satellites) (default: `False`).

### Attributes and Properties

> **body_name** : ***str***
> * Name of the body.
>
> **name** : ***str***
> * Name of the body.
>
> **body_mass** : ***float***
> * Mass of the body (kg).
>
> **mass** : ***float***
> * Mass of the body (kg).
>
> **body_radius** : ***float, optional***
> * The radius of the body (m) (default 1000).
>
> **radius** : ***float, optional***
> * The radius of the body (m) (default 1000).
>
> **color**: ***str, optional***
> * The color to fill the radius of the body with when plotting.
>
> **negligible** : ***bool***
> * Whether or not the body's mass and radius is considered to be negligible (for use with artificial satellites) (default: `False`).
> * If `True`, the `body_mass` and `mass` attributes will return a mass of 1kg.

<a name="system"/> 

## System

A class used to represent a system of satellites, e.g. the Earth-Moon system, Solar System, etc.

### Parameters

> **primary** : ***Body***
> * [Body](#body) object serving as the primary gravitational presence of the system.
>
> **inclination** : ***str***
> * The reference plane for inclination measurements (default: 'ecliptic').
> * Supported inclination reference planes: `ecliptic` (relative to the Earth's ecliptic), `sun_eq` (relative to the Sun's equator), `invariable_plane` (relative to the invariable plane)

### Attributes and Properties

> **primary** : ***Body***
> * Primary gravitational presence of the system.
>
> **satellites** : ***dict***
> * Dictionary of all satellites in the system.
>
> **system_mass** : ***float***
> * Total mass of the system (kg).
>
> **system_name** : ***str***
> * The name of the system and its constituent satellites.

### Methods

#### **System.add_satellite(secondary, kwargs)**

Method for adding a satellite to a System object.

Parameters

> **secondary** : ***Body***
> * The celestial body to assign a trajectory to.
>
> **kwargs** : ***dict***
> * Dictionary of trajectory parameters including combinations of the following:
> > **a** : ***float***
> > * Semi-major axis (m).
> >
> > **e** : ***float***
> > * Eccentricity.
> >
> > **inc** : ***float***
> > * Inclination (degrees) relative to the system's .
> >
> > **arg_periapsis** : ***float***
> > * The argument of periapsis (degrees).
> >
> > **long_asc_node** : ***float***
> > * The longitude of the ascending node (degrees).
> >
> > **true_anomaly** : ***float***
> > * The true anomaly (degrees).
> >
> > **position** : ***array***
> > * Cartesian position state vector (m).
> >
> > **velocity** : ***array***
> > * Cartesian velocity state vector (m s$`^{-1}`$).

Raises

> ValueError
> * If the satellite is more massive than the primary body.

#### **simulate(duration, timestep="days", resolution=10000, solver="best", check_escape=True, check_collision=False, check_encounter=True)**

Predicts the motion of the satellite about the primary celestial body, and returns results of the simulation as an attribute of the simulated satellite.

Parameters

> **duration** : ***float or int***
> * Length of time to simulate a trajectory in `timestep`.
>
> **timestep** : ***str***
> * Conversion factor from duration in `timestep` to duration in seconds. Defined timesteps: `seconds`, `minutes`, `hours`, `days`, `years` (default: `days`).
>
> **resolution** : ***int***
> * Number of equally-spaced times between zero and `duration`.
>
> **solver** : ***str***
> * Method used to predict the motion of the satellite (default: 'best').
>
> **check_escape** : ***bool***
> * If `True`, all radial distances will be compared to the system's sphere of influence. If the radial distance exceeds the SOI, all data up to the time where the satellite leaves the system's SOI will be returned (default: `True`).
>
> **check_escape** : ***bool***
> * If `True`, all radial distances will be compared to the radius of the primary body. If the radial distance does not exceed the primary body's radius, all data up to the time where the satellite collides with the primary will be returned (default: `False`).
>
> **check_encounter** : ***bool***
> * If `False`, an encounter will not be checked for.

Raises

> ValueError
> * If the length of time to simulate a trajectory is non-finite or negative.
>
> KeyError
> * If the specified timestep is not defined.

#### **System.plot_simulation(self, graphic_type, scale="AU", markevery=5, timestep="days", x_window=None, y_window=None, z_window=None)**

Function to draw the motion of a simulated system. Should ***only*** be called after `simulate`.

Parameters

> **graphic_type** : ***str***
> * Type of graphic to produce, '3d' makes a 3-dimensional graphic, 'planar' plots the projection of a trajectory onto the XY, XZ, and YZ planes.
>
> **scale** : ***str***
> * Spatial scale to make results more readable (default: 'AU'). Must be the same string passed to `makefig`.
>
> **timestep** : ***str***
> * Timestep to re-scale the colorbar representing the simulation time to (default: 'days').
>
> **markevery** : ***int*** or ***None***
> * Number of points to skip when plotting, primarily used to speed up and simplify the plotting process by plotting fewer points (default: 5).
>
> **x_window** : ***list*** or ***None***
> * Window of values along the X axis to display (default: `None`) in units of `scale`.
>
> **y_window** : ***list*** or ***None***
> * Window of values along the Y axis to display (default: `None`) in units of `scale`.
>
> **z_window** : ***list*** or ***None***
> * Window of values along the Z axis to display (default: `None`) in units of `scale`.

Raises

> AttributeError
> * If a satellite has not been simulated.
>
> ValueError
> * If `graphic_type` is not '3d' or 'planar'.
>
> KeyError
> * If either `scale` or `timestep` conversions are undefined.

<a name="trajectory"/> 

## Trajectory

### Parameters




<a name="satellite"/> 

## Satellite


### Parameters












<a name="predict"/> 
## Predict

### Parameters