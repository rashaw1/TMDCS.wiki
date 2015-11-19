All units are given in the 'Basics of Molecular Dynamics' pdf linked to on the main page.

**Variables**

N = the number of particles

T = the temperature

dt = the time step

r_cut = the cutoff distance after which interactions are ignored

box = the length of one side of the cubic box

iter = the current iteration number

iter_tot = the total number of iterations

Ek_tot = the total kinetic energy at the current step

Ek_tot_prev = " " at the previous step

v_tot = the sum total of the velocities at the current step

v_tot_prev = " " at the previous step


**Data Arrays**

state = an N x 7 array of atom type, xyz positions, xyz velocities
e.g. state[4][i] would be the z-component of the position of particle i

params = an N x m array of parameters, where m is the number of parameters for the model being used. 
The first of these is always the particle mass. e.g. params[1][i] would be the mass of particle i.

For L-J potential, m = 3, and the order is mass, sigma, epsilon (where sigma is the particle size, epsilon is the well-depth).

forces = an N x 3 array of xyz forces. 


**Subroutines**

initialise(N, iter_tot, T, dt, box, r_cut) : 
Initialises the variables from a given input, allocates the arrays.

finalise()
Cleans up memory, etc (deallocates all allocated arrays)

set_positions_grid() - sets the particles randomly onto a cubic grid.


**TO BE IMPLEMENTED LATER:**

set_positions(from IO) etc.