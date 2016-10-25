#Replica Exchange Statistical-Temperature Molecular Dynamics

####via modification of temper module in LAMMPS.

##Documentation

###Syntax (STMD)
>fix        ID all stmd RSTFRQ f T1 T2 U1 U2 bin TSC1 TSC2 T0 PRTFRQ RE_flag OREST

- ID, User-assigned name for the fix
- all, STMD must be applied to 'all' atoms
- stmd, Style name of this fix command
- RSTFRQ, How often external STMD restart file is written
- f, Initial modification value used by the system
- T1, Low temperature cutoff
- T2, High temperature cutoff
- U1, Low energy cutoff
- U2, High energy cutoff
- bin, Size of energy bins
- TSC1, How often to dig during Stage 1
- TSC2, Controls f-reduction schemes
- T0, Kinetic temperature as specified by thermostat
- PRTFRQ, How often to print Ts(U) and H(U) to external files
- RE_flag, Controls reduction scheme of f, must be 0 or 1
- OREST, Write new restart or read existing restart, must be 0 or 1


###Syntax (RESTMD)
>restmd     N M T0 fix-ID seed1 seed2 EX_flag walkers

- N, total # of timesteps to run
- M, attempt exchange this many steps
- T0, kinetic temperature as specified by thermostat
- fix-ID, ID of STMD fix as chosen by user, must be used with STMD
- seed1, random # seed to decide on adjacent replica to swap with
- seed2, random # seed for Boltzmann factor in Metropolis swap
- EX_flag, Controls if exchanges occur, must be 0 or 1
- walkers, list of walkers, specified with a 'world' variable

###Examples
>fix        fixstmd all stmd 10000 2.0 200 400 -300000 -100000 1024 10000 2500000 323 10000 1 0
>
>
>fix        fixstmd all stmd 10000 2.0 ${T1} ${T2} -300000 -100000 1024 10000 2500000 323 10000 1 1
>restmd     200000 10000 323 fxstmd 0 28412 1 ${w}

###Description
RESTMD requires both the STMD fix and the restmd command to function. 
A single replica of STMD can be run using just the fix, and the normal 'run' command in LAMMPS. 
To use the restmd command, two or more replicas must be used in 'partition-mode'. 

####[STMD](https://github.com/dstelter92/RESTMD/wiki/STMD) 


####[RESTMD](https://github.com/dstelter92/RESTMD/wiki/RESTMD)

