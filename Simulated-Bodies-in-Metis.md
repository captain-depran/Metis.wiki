## What are 'bodies'?
Simply put, in Metis, a 'body' is any large object with significant enough mass to influence the trajectory of the other objects in the simulation. In the majority of my packaged demo examples, this will usually be planets, dwarf planets and moons. This is because on the scale of the _majority_ of use cases in the sim, these are the only ones that have any significant impact on the paths of our satellites _and_ each other, and by ignoring the mass of lighter objects such as that 300kg space craft you want to crash into Mars, you start to save a significant fraction of computational resources _especially_ when you have a very large number of objects.

In some cases, such as asteroid intercept and rendezvous, the mass of both the asteroid and the spacecraft can become significant to the final trajectory of both objects, and as such this approach begins to fall apart. As of right now, a spacecraft can only be defined as a non-attractive object (same), but you are free to define your target asteroid's, or other small body's, mass inside the file containing all your simulated bodies. I will likely revise this approach later on, however I have bigger fish to fry unless otherwise requested.

## Defining a Body
In the `SIM_CONFIG.cfg` file, one of the entries is `BODY_FILE` and this refers to a file in which all of the massive bodies are contained. The code will read the entire file, reading the contents between the `BODY ID NAME` header and the `END` footer for each body. An example can be seen below:

<img width="417" height="729" alt="image" src="https://github.com/user-attachments/assets/61ce0a23-8828-497f-bc65-f49734affdc6" />

The first 3 variable tags are fairly self explanitory:

`PARENT` - The _name_ of the body that this body orbits. Theoretically, it can be a body defined before or after the present body but common sense convention suggests defining the bodies in the hierachical order in which they exist.

`MASS` - Mass of the defined body (in Kg)

`RADIUS` - Radius of the object, assuming a sphere. Used purely for collision detection (not currently implemented) (In Meters)

The rest are explaining below.

## Orbital Elements
Keplerian elements are used to define the intial positions and velocities of each body in the system, to allow the simple input of data from a source such as [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/app.html#/). Moreover, the system is also extremely flexible with the reference body you use to define each other body due to prescence of the per-body `Parent` tag in the config file, allowing you to define a indefinite tree of orbiting bodies which I can't currently see a limit too. If you find a limit, I'd love to hear about it.
The elements used in Metis are as follows:

`SEMI_MAJ` - Semi-Major Axis (In Meters)

`ECC` - Eccentricity

`INC` - Inclination (in Degrees)

`LONG_ASC_NODE` - Longitude of the Ascending node (in Degrees)

`ARG_PERI` - Argument of Periapsis (in Degrees)

`TRUE_ANOM` - True Anomaly (in Degrees)

Currently all angles are in the fixed ecliptic frame of reference (ICRF, J2000) [1]. 

[1] - Petit, Gérard & Luzum, Brian. (2010). IERS conventions (2010). Tech. Rep. DTIC Document. 36. 180. 


