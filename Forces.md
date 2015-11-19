*** IMPORTANT NOTE ***

This module has currently been renamed as theforce on branch Robert, due to a conflict with the name of the forces array in system. Whilst the new choice of name is amusing, we should probably resolve this?


Subroutines and their variables described individually

## distance_calculator(i,j,rij) ##
Input: Integer i,j
Output: Real Dimension (3) rij

Takes a pair of atoms from THE SYSTEM, and calculates the distance between them (in whatever units). 

### Variables

real, dimension(3) :: posi posj

Variables used for the x,y,z positions of the ith and jth atom. Will eventually be read from state(m,n) in THE SYSTEM


integer :: k

Integer counter



Variables state(i,j) etc. are currently only in for testing and will be removed when the system can be accessed directly. - UPDATE: Done on branch Robert.

## lennard_jones(i,j,energy)
Input: Integer i j
Output: Real energy
(will be extended to output a real 3d vector for force)

### Variables
Real :: sigmai, sigmaj, sigma

sigmai and sigmaj [will eventually be read in from the system] are defined, and are used to calculate sigma via an arithmetic mean


Real :: epsili, epsilj, epsil

Same as for sigmai etc., except geometric mean us used

Real dimension(3) :: rij

Output from distance calculator program


Real :: dist

Modulus squared of rij vector


Real :: ratio

(sigma/rij)^6, useful to calculate the Lennard-Jones interaction energy


real :: forcecoeff

The Lennard-Jones FORCE between two particles can be expressed as a multiple of their displacement vector. This is that multiple.

UPDATE: lennard_jones now updates the forces in the system, and uses the arrays from the system, on branch Robert.

## force(energies)
energies is an N(N-1)/2 vector of pairwise energies to be outputted to from this function. 

This loops over all unique pairs, calling lennard_jones, which will then update the forces, and give back the energy.
***