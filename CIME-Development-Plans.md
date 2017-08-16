# Near term

**Fix bugs and harden for release and improve CIME performance  in ACME and CESM.**
## Coupler and driver
* Support for configuring system with different couplers (CSEG and ACME) 
* An alternate coupling layer and driver using NUOPC/EMSF (CSEG) (this includes run-time maps and 2nd order conservative maps)
* An alternative coupling layer and driver supporting exascale (ACME) (MOAB)
* Support for pause/resume/rewind capability and the addition of a new component that will perform ensemble kalman filter file-based data assimilation. Rewind capability will also be leveraged to incorporate new fault tolerant capabilities (CSEG)
* Removal of hard-coding of fields exchanged by components and incorporation of new xml-based namelist generation mechanism to generate the required fields exchanged from the compset specification (CSEG and ACME)

## Main scripts and testing
* Improve performance of CIME
* Faster configure, test and build systems in a more modern language (ACME and CSEG) (in progress?)
* Separation of configure and build systems (ACME and CSEG)
* New post-processing diagnostic capability that will accompany an experimental case (CSEG)

# Longer term
(who is planning to work on it)

## Data and stub components
* Faster and more scalable data models ( ACME and CSEG) (some done for DATM via reading in multiple time samples at once)
* _More extensive share namelist generation across data models (CSEG) (done)_
* Addition of 3d spatial and time-interpolation capabilities (CSEG) (partly done by tcraig)
* Addition of a data land-ice component (CSEG) (not high priority)

## Main scripts and testing
* _Extension of code and machine coverage in tests (ACME and CSEG)_
* Defining and adding more test types in CIME (ACME and CSEG)
* Fewer invocations of build when testing (ACME)
* Better support for C++ compilation (ACME and CSEG) 

## Additional CIME utils
* PIO2: Support only PIO2 across the system based on improving performance of PIO2 (currently both PIO1 and PIO2 are supported) (ACME and CSEG),  (in progress)
* Update and test load balancing tool (ACME) (in progress - Jason)
* ACME is also doing work in standalone remapping and statistical testing tools but they are not part of or based on CIME’s tools.