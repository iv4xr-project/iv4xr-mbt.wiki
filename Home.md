## __EvoMBT__

Welcome to tge __EvoMBT__ wiki!

__EvoMBT__ implements the Model-Basef Testing generation cycle that comprises four steps

1. abstract the system under test (SUT)  in an appropriate model. __EvoMBT__ uses Extended Finite State Machines (EFSMs) [[1]](#1) as the modelling formalism to capture the behaviour fo SUT;
2. derive abstract test cases from the model;
3. concretise the abstract test cases generated on the EFMS in a format that the SUT can understand;
4. execute the concrete test case on the SUT.

The core of __EvoMBT__ is the generation of the abstract test cases from a given EFSM. This part is completely independent from the specific SUT considered. Given an EFSM, __EvoMBT__ applies different search heuristics to find test cases that satisfy the desired coverage criteria, e.g., state or transition coverage. __EvoMBT__ relies on the well known [EvoSuite](www.evosuite.org) tool as a library for the various search algorithms.
The other steps of the MBT cycle, i.e., abstraction of the model, concretisation, and execution on the SUT, are specific to the particular SUT. __EvoMBT__ has built-in support for the 3D game [Lab Recruits](https://github.com/iv4xr-project/labrecruits) [[2]](#2) and for the  [BeamNG.tech](www.beamng.tech) driving simulator [[3]](#3).

- [First run](https://github.com/iv4xr-project/iv4xr-mbt/wiki#first-run--)
- [__EvoMBT__ output](https://github.com/iv4xr-project/iv4xr-mbt/wiki#evombt-output-)
- [Traffic light example](https://github.com/iv4xr-project/iv4xr-mbt/wiki#traffic-light-example-)
- [Lab Recruits support](./LabRecruits)
- [BeamNG.tech support](./BeamNG)
- Using __EvoMBT__ as a Java library
- [References](https://github.com/iv4xr-project/iv4xr-mbt/wiki#references-)

### First run  <a name="firstRun"></a>

To have a flavor of EvoMBT run the following command

> java -jar EvoMBT.jar -sbt

### __EvoMBT__ output <a name="output"></a>


### Traffic light example <a name="trafficLightExample"></a>





### References <a name="references"></a>
<a id="1">[1]</a> 
Cheng, K. T., & Krishnakumar, A. S. (1993, June). *Automatic functional test generation using the extended finite* state machine model. In 30th ACM/IEEE Design Automation Conference (pp. 86-91). IEEE.

<a id="2">[2]</a> 
R. Ferdous, F. M. Kifetew, D. Prandi, I. S. W. B. Prasetya, S. Shirzadehhajimahmood, A. Susi.
*Search-based automated play testing of computer games: A model-based approach.*
13th International Symposium, SSBSE 2021. 
[doi:10.1007/978-3-030-88106-1_5](https://link.springer.com/chapter/10.1007/978-3-030-88106-1_5). 

<a id="3">[3]</a> 
R. Ferdous, C. Hung, F. M. Kifetew, D. Prandi, A. Susi.
*EvoMBT*.
15th IEEE/ACM International Workshop on Search-Based Software Testing (tool competition), SBST@ICSE 2022.
[doi:10.1145/3526072.3527534](https://ieeexplore.ieee.org/document/9810734).
