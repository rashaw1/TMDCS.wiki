This controls the temperature of the system.

It stores the parameter zeta needed for the Nose-Hoover thermostat.

## rescale() ##

v_scale is the rescaling factor calculated as follows:

T = v^2/3N and so 
v_scale = sqrt(3NT/v^2_current)

## andersen(frequency) ##

The Andersen thermostat samples from a normal distribution to determine whether a particle has collided with the system bath. If it has, then the velocity is changed accordingly. 

frequency modulates the frequency of collisions, and thus the severeness of the temperature control.

## nose_hoover(Q) ##

This controls the temperature in an NVT ensemble, by constraining the system to be fixed to an imaginary mass. The size of this mass is determined by the parameter Q, which should be calculated as

Q = 3Nk*tau^2 

where tau is a frequency at which the imaginary mass dampens the motion of the system. 


