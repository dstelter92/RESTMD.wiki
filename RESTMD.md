######For RESTMD:

The syntax and strategy for determining T1, T2, U1, and U2 is the same for RESTMD as in STMD. 
Multiple replicas is easily accomplished using 'world' type variables in the LAMMPS input file.
It is important to note that all replicas need to have the full energy range, making U1 and U2 constants.

RE_flag must be set to 1 for all RESTMD runs to ensure a constant reduction of the f-value.
 
Initially, the T(U) is not known in any replicas. 
Similar to STMD, the dig procedure is used and controlled by TSC1. 
Dig requires determination of T(U) for a single replica, thus EX_flag must be set to 0 during stage 1.
Further complications arise because dig finishes at different times for each LAMMPS partition. 
It is necessary to 'reset' the CountH.
This is done by modifying the 3rd value in oREST.*.d files for each replica, it is typically easiest to just change the value to 0.0.

Once stage 2 has begun, and CountH has been 'reset', the EX_flag can be set to 1, which enables exchanges, and the simulation can progress without any modification.

To summarize, starting a RESTMD run requires RE_flag = 1, OREST = 0, and EX_flag = 0. 
To continue a RESTMD run still in Stage 1 requires RE_flag = 1, OREST = 1, and EX_flag = 0.
Once Stage 1 is complete, the CountH value needs to be reset.
To continue once past Stage 1, RE_flag = 1, OREST = 1, and EX_flag = 1.

Using a walker list stored as a 'world' variable and a replica index is helpful for file management.
For example, 4 replicas could be specified as:

> variable rep world 0 1 2 3

> variable w world 2 1 3 0 

Here, ${rep} is the replica index, does not change, and can be used to label dump files, restarts, etc...
Meanwhile, ${w} is the walker list, this is changed every accepted exchange. 
It should be noted that labelling files by ${rep} will create continuous trajectories, and have discontinuous parameters.

${w} must be updated after every restart, the last line of the 'log.lammps' file provides the walker list that should be used for ${w}. 
It is a bad idea to use ${w} as file labels as it is not updated during the simulation. 

Homogeneous temperature control must be used. All replicas must have the same kinetic temperature.