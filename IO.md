# Input files

All with $name as some varying filename, specified by executing the program as 'tmdcs.x filename'. All blank lines in input files are ignored; some are included in the example layouts below but these are only present for clarity.

## System geometries: $name.geom

This defines the input geometries at t=0. There are two possible formats defined by the first line of the file.

### XYZ format

The first line of the file must be "XYZ". The remainder of the file is blocks describing the explicit initial positions and velocities of each type of particle in the system.

Each block is (N+1) lines, where N is the number of particles it describes. The first line of a block is the name of the particle type. This can be a maximum of 8 characters, and must begin with an alphabetical character (A-Z, a-z). The remaining lines give the initial conditions of particles of that type, one per line, given in the order x_pos, y_pos, z_pos, x_vel, y_vel, z_vel. Multiple separate blocks of the same atom type are acceptable.

    XYZ

    Ar
    x y z vx vy vz
    x y z vx vy vz
    ...
    x y z vx vy vz

    Ne
    x y z vx vy vz
    x y z vx vy vz
    ...

### GRID format

The first line of the file must be "GRID". The remainder of the file is blocks describing the number of each type of particle in the system.

Each block is two lines. The first line of each block is the name of the particle as with the XYZ format. The second is the number of particles of that type. The particles are distributed within a cubic lattice spanning the entire simulation box, with particles of each type assigned randomly to each lattice point. The initial velocity is chosen randomly, but normalised such that the temperature matches that given in the run file.

    GRID
    Ar
    N_Ar

    Ne
    N_Ne
    ...

## Run file: $name.run

Each line of the file defines a variable determining the way the MD is run. Each line is a key word followed by its relevant parameters. All blank lines are ignored.

    force LJ
    integrator velocity_verlet
    thermostat
    output geom jmol
    verbosity 4
    T 298
    P 1e5
    step 1
    time 1e3
    box 100
    rcut 10

TODO: which keywords are required/optional? what values are allowed?

## Force parameters: force.dat (e.g. LJ.dat)

This defines the parameters of the force used. For LJ, this is:

    Ar
    mass of atom (in Ar masses)
    sigma (in nm)
    well depth (as e/k_B, in K)

    Ne
    mass
    sigma
    well depth
    ...

# Output files

$name.log: a human-readable file logging errors/warnings/final data

$name.out: an XYZ format geom file of final positions / velocities, present if 'geom' is after the 'output' keyword in the run file

$name.xyz: a JMOL file, present if 'jmol' is after the 'output' keyword in the run file