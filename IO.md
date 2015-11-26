# Input files

All with $name as some varying filename.

## System geometries: $name.geom

This defines the input geometries at t=0. There are two possible formats defined by the first line of the file:

    XYZ
    <0 or more blank lines>
    Ar
    x y z vx vy vz
    x y z vx vy vz
    ...
    x y z vx vy vz
    <1 or more blank lines>
    Ne
    x y z vx vy vz
    x y z vx vy vz
    ...
or

    GRID
    <0 or more blank lines>
    Ar
    N_Ar
    <1 or more blank lines>
    Ne
    N_Ne
   ...

If a GRID format file is used, distribute the atoms randomly in a grid with randomised initial velocities, otherwise use the initial positions and velocities defined in the XYZ format file.

## Run file: $name.run

Each line of the file defines a variable determining the way the MD is run. Each line is a key word followed by its relevant parameters. All blank lines are ignored.

    force LJ
    integrator velocity_verlet
    thermostat
    output geom jmol
    T 298
    P 1e5
    step 1
    time 1e3
    box 100
    rcut 10

TODO: which keywords are required/optional? what values are allowed?

## Force parameters: force.dat (e.g. LJ.dat)

This defines the parameters of the force used. For LJ, this is:

    <0 or more blank lines>
    Ar
    mass of atom (in Ar masses)
    sigma (in nm)
    well depth (as e/k_B, in K)
    <0 or more blank lines>
    Ne
    mass
    sigma
    well depth
    ...

# Output files

$name.log: a human-readable file logging errors/warnings/final data

$name.out: an XYZ format geom file of final positions / velocities, present if 'geom' is after the 'output' keyword in the run file

$name.xyz: a JMOL file, present if 'jmol' is after the 'output' keyword in the run file