######For STMD: 
The fix requires specification of an initial f-value. 
Once initially used in the simulation, if using the external restart files, it no longer needs to be changed in the LAMMPS input file. 
It can be changed by modifing the 2nd line of the oREST.*.d file. 
STMD handles the reduction of the f-value to unity in two ways as specified by RE_flag. 
When RE_flag=0, flatness of the sampled histogram is checked every TSC2 steps as per Wang-Landau sampling.
When RE_flag=1, the f-value is reduced constantly, every TSC2. This is used with multiple replicas to ensure that each walker has the same f-value. 

T1 and T2 specify the lower and upper cutoffs for the sampled temperature region.
Similarly, U1 and U2 specify the lower and uper energy cutoffs.
U1 must be lower than the minimum energy sampled by T1 and visa versa.
It is generally good practice to setup a STMD run using two canonical simulations at T1 and T2.
To get U1 and U2, simply guess by lowering the energy sampled at T1 by ~10% and visa versa.

TSC1 controls the dig proceedure. Starting an STMD simulation, a guess for T(E) is needed. 
Dig finds a starting guess starting at with T(U) = T2, and then simulating with a high f-value. 
Whenever a T < T2 is sampled, T(U) at energy less than the sampled bin is changed to the sampled T.
TSC1 is the time constant controlling how frequently dig is initiated.

In multicanonical simluations, the kinetic temperature, derived from the motion of particles and controlled by the thermostat, is independent of which states are sampled.
Here, T0 is controlled by the any thermostat, but must be set to a constant value. 
Typically, a higher value T0 is better as that leads towards faster motion and hence more efficient sampling.

OREST controls if a restart file should be created, or read.
A value of 0 means a new file will be created, this is usefull for starting new STMD simulations. 
A value of 1 means an existing file will be read, it must have the proper format:

* > stage
* > f-value
* > Hcount
* > Swf
* > SWfold
* > SWchk
* > Count
* > totCi
* > CountPH
* > T1
* > T2
* > CTmin
> CTmax
> T(U) array
> H(U) array
> Production H(U) array

As many of these values are technical and detailed, it is usualy easiest to have LAMMPS create the restart file for you. 
Usually only modification of the first three parameters, stage, f-value, and Hcount is needed.