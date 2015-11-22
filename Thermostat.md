This will contain the temperature control part of the program. Currently it simply rescales all the velocities to the desired temperature.

## rescale() ##

v_scale is the rescaling factor calculated as follows:

T = <v^2>/3N and so 
v_scale = sqrt(<3NT/<v^2>_current)

