# General information:
Default values are given in parentheses, or listed first among choices. The first option in the list is always the default option. Units are given in square brackets. The difference between a dash and an underscore is ignored.

The structure of the simulation control file is in `ini` python format.
The comment can be `#` or `;`
The pragma `[DEFAULT]` at the beginning of the file is required.

`[DEFAULT]`

`md_steps = 1000_000 # (int) - number of steps`

`dt = 0.01 ; (float) - time step in ps`

`nstxout = 10000 ; (int) - number of steps to write checkpoint = nstxout`

`nstlog = 10000 ; (int) - number of steps to print log`

`; select HPS model, available options: hps_kr, hps_urry`

`model = hps_kr`

`; control temperature coupling`

`ref_t = 310 ; (float, [Kelvin]) - reference temperature`

`tau_t = 0.01 ; (float  [ps^-1])`

`; Periodic boundary condition`

`pbc = no`

`; if pbc=yes, then use box_dimension option to specify box_dimension = x or [x, y, z], unit of nanometer`

`box_dimension = 30 ; (float or list of floats, [nm], e.g: 30 or [30, 30, 30])`

`; input`

`protein_code = asyn ;name for all output files`

`pdb_file = asyn.pdb ; input structure`

`; output`

`checkpoint = asyn.chk ; checkpoint file name`

`; Platform to run the simulation: Use GPU or CPU`

`device = GPU ; (GPU/CPU)`

`; If CPU is specified, then use ppn variable`

`ppn = 4; (int) number of threads used to run the simulation in case of CPU only`

`; Restart simulation`

`restart = no ; (yes/no/True/False)`

`minimize = yes ; (yes/no/True/False) if not restart, then minimize option will be loaded, otherwise, minimize=False`
