All units are given in the 'Basics of Molecular Dynamics' pdf linked to on the main page.

**Variables**

integer N = the number of particles

double T = the temperature

double dt = the time step

double r_cut = the cutoff distance after which interactions are ignored

double box = the length of one side of the cubic box

integer iter = the current iteration number

integer iter_tot = the total number of iterations

double Ek_tot = the total kinetic energy at the current step

double Ek_tot_prev = " " at the previous step

double v_tot = the sum total of the velocities at the current step

double v_tot_prev = " " at the previous step


**Data Arrays**

state = an N x 7 array atom type, xyz positions, xyz velocities
e.g. state[4][i] would be the z-component of the position of particle i

params = an N x m array of parameters, where m is the number of parameters for the model being used. 
The first of these is always the particle mass. e.g. params[1][i] would be the mass of particle i.

For L-J potential, m = 3, and the order is mass, sigma, epsilon (where sigma is the particle size, epsilon is the well-depth).

forces = an N x 3 array of xyz forces. 

All the above are arrays of doubles.

**Subroutines**

initialise(N, iter_tot, T, dt, box, r_cut) : 
Initialises the variables from a given input, allocates the arrays.

finalise()
Cleans up memory, etc (deallocates all allocated arrays)

set_positions_grid() - sets the particles onto a cubic grid.
TODO: initialise velocities from T (currently initialised to 0)

(TEMPORARY) print_system() - prints out the xyz coordinates to screen

**Functions**

calc_avg_vel()
Returns an array of 3 doubles, with the x, y and z components of the average velocity. This should be (0,0,0).

calc_avg_vel_squared()
Returns a double of the average square velocity. This should be 3 * temperature in MD units.


**TO BE IMPLEMENTED LATER:**

set_positions(from IO) etc.