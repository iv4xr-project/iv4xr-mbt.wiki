## __EvoMBT__

Welcome to tge __EvoMBT__ wiki!

__EvoMBT__ implements the Model-Basef Testing generation cycle that comprises four steps

1. abstract the system under test (SUT)  in an appropriate model. __EvoMBT__ uses Extended Finite State Machines (EFSMs) [[1]](#1) as the modelling formalism to capture the behaviour fo SUT;
2. derive abstract test cases from the model;
3. concretise the abstract test cases generated on the EFMS in a format that the SUT can understand;
4. execute the concrete test case on the SUT.

The core of __EvoMBT__ is the generation of the abstract test cases from a given EFSM. This part is completely independent from the specific SUT considered. Given an EFSM, __EvoMBT__ applies different search heuristics to find test cases that satisfy the desired coverage criteria, e.g., state or transition coverage. __EvoMBT__ relies on the well known [EvoSuite](www.evosuite.org) tool as a library for the various search algorithms.
The other steps of the MBT cycle, i.e., abstraction of the model, concretisation, and execution on the SUT, are specific to the particular SUT. __EvoMBT__ has built-in support for the 3D game [Lab Recruits](https://github.com/iv4xr-project/labrecruits) [[2]](#2) and for the  [BeamNG.tech](www.beamng.tech) driving simulator [[3]](#3).

### Document structure

- [First run](https://github.com/iv4xr-project/iv4xr-mbt/wiki#first-run--)
- [Traffic light example](https://github.com/iv4xr-project/iv4xr-mbt/wiki#traffic-light-example-)
- [__EvoMBT__ parameters](https://github.com/iv4xr-project/iv4xr-mbt/wiki#evombt-parameters-)
- [__EvoMBT__ output](https://github.com/iv4xr-project/iv4xr-mbt/wiki#evombt-output-)
- [Lab Recruits support](./LabRecruits)
- [BeamNG.tech support](./BeamNG)
- Using __EvoMBT__ as a Java library
- [References](https://github.com/iv4xr-project/iv4xr-mbt/wiki#references-)

### First run  <a name="firstRun"></a>

To have a flavor of EvoMBT run the following command

> java -jar EvoMBT.jar -sbt

If all works correctly, the tool prints the message 

> Final coverage: 100.0%

and creates the folder *mbt-files*, with two subfolders: *tests* and *statistics*.

### Traffic light example <a name="trafficLightExample"></a>

Let us consider a more complex example, an EFSM describing a traffic light at a pedestrian
crosswalk (see pag. 60 of [[4]](#4)). Here, a graphical representation of the EFSM model 

![](https://github.com/iv4xr-project/iv4xr-mbt/wiki/fig310.png)

The model includes four states, red, green, yellow, and pending, and an internal variable count. 
The time explicit, i.e.,  each transition consumes a unit of time (seconds for instance). 
The system starts in red and waits 60s seconds checking the variable count and then moves to green. Then,
the system waits for pedestrians. When a pedestrian arrives, if the count is less than 60s, the system goes to pending, letting the pedestrian 
wait for the count to reach 60. Instead, if the traffic light was green for at least 60s, the light becomes yellow for 5 seconds before going to red. The EFSM has also outputs that correspond to light colours.

To run test generation for the traffic light EFSM above, run

> java -jar EvoMBT -sbt -Dsut_efsm=examples.traffic_light

This command performs test generation on transition coverage criteria for traffic light EFSM model using MOSA algorithm with 60s of time budget. Subfolder *mbt-files\tests\examples.traffic_light\MOSA* contains abstract tests generated. An example of a test case generated is reported [here](./example_traffic_light_test.txt). The test performs 60 times the self-loop in state red, making the variable count reach the value of 60. Then, the system goes from red to green and starts waiting for a pedestrian. After 24 cycles, the system receives the input from the pedestrian and goes to state pending. To have a value of count=60, which allows the system to move to the state yellow, the system stays in the state pending for 35 cycles. Finally, the system cycles 5 times in state yellow and then returns to state red. 

Likely, the test generation reaches 100% of coverage, i.e., all the transitions are covered. However, the search has a stochastic component and it could be that different values are obtained. To make the experiments almost[<sup>a</sup>](#1) repeatable, we could specify the seed of the random generator used by __EvoMBT__     

> java -jar EvoMBT -sbt -Dsut_efsm=examples.traffic_light -Drandom_seed=1234

With random seed 1234, __EvoMBT__ generates nine test cases that can be found in the folder mbt-files. 

By default, __EvoMBT__ uses MOSA test generation strategy, but it is possible to turn on the random search.

> java -jar EvoMBT -random -Dsut_efsm=examples.traffic_light -Drandom_seed=094309

With the default time budget (60s), random search reaches a coverage of 11%, i.e., 1/9 transitions are covered. In particular, only the self-loop transition in state red is covered, as, to go from red to green, the random search has to select the red state self-loop at least 60 times consecutively, quite an unlikely event. 

Using the traffic light example, we will explore the main __EvoMBT__ input parameters in the next section. 

### __EvoMBT__ parameters <a name="pars"></a>

### __EvoMBT__ output <a name="output"></a>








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

<a id="4">[4]</a> 
Lee, E. A., & Seshia, S. A. (2011). *Introduction to embedded systems*. A cyber-physical systems approach, 499. ISBN 978-0-557-70857-4.

### Notes

<a id="a">a.</a>  due to rounding, there could be exceptions.
