The module for integrating the equations of motion and propagating the motion, using a velocity Verlet scheme.

## calc_positions(zeta) ##
Calculates the new positions at timestep t + dt, and half-updates the velocities (i.e. to t + dt/2). 

rt, vt, ft, m are the current position, velocity, force, and mass, which are unpacked from the state array in system for clarity. 

dt2 is half the timestep
dtsq2 is half the square of the tilmestep 
these two are used repeatedly in the algorithm, so calculating them once at the beginning makes the most sense.

zeta is the parameter for the Nose-Hoover thermostat. If zeta = 0, the algorithm proceeds as if no such thermostat were applied.

The algorithm is

 - loop over particles
 - loop over cartesian coordinates
 - unpack variables
 - update position as r(t+dt) = rt + vt * dt + dtsq2 * (ft / m - zeta*vt)
 - update velocities as v(t+dt2) = vt + dt2 * (ft / m - zeta*vt)


## calc_velocities(zeta) ##

The same as above, but for the second half-update of the velocities. The variables are unpacked in the same way, and the loop is as above, except the update position/velocities steps are replaced by a single update:

v(t+dt) = (v(t+dt2) + dt2 * ft / m)/(1+dt*zeta/2)
