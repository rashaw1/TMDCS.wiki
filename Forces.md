**Important Note**

This module has currently been renamed as theforce, due to a conflict with the name of the forces array in system. Whilst the new choice of name is amusing, we should probably resolve this?


Subroutines and their variables described individually

## distance_calculator(i,j,rij) ##
Input: Integer i,j
Output: Real Dimension (3) rij

Takes a pair of atoms from THE SYSTEM, and calculates the distance between them (in whatever units). 

### Variables

real, dimension(3) :: posi posj

Variables used for the x,y,z positions of the ith and jth atom. Now reads from state(m,n) in THE SYSTEM


integer :: k

Integer counter

## lennard_jones(i,j,energy)
Input: Integer i j
Output: Real energy
(updates the forces in state in the SYSTEM directly)

### Variables
Real :: sigmai, sigmaj, sigma

sigmai and sigmaj, read in from params in the SYSTEM, are defined, and are used to calculate sigma via an arithmetic mean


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

## force(energies)
energies is an N(N-1)/2 vector of pairwise energies to be outputted to from this function. 

This loops over all unique pairs, calling lennard_jones, which will then update the forces, and give back the energy.

It does not update the forces when the particles are beyond r_cut (as defined in system)
***