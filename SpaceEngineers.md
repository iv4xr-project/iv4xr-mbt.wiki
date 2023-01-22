## Space Engineers support

**EvoMBT** supports the generation of abstract test cases for the game [Space Engineers](https://www.spaceengineersgame.com/). Space Engineers support is under continuous development. Currently, **EvoMBT** generates and executes test cases on a single Space Engineers level derived from the Lab Recruits level random_medium. 

### Requirement

The execution of test cases on Space Engineers requires a valid installation of Space Engineers with the DLC [Sparks of the Future](https://store.steampowered.com/app/1307680/Space_Engineers__Sparks_of_the_Future/). Moreover, the [iv4XR Space Engineers Plugin](https://github.com/iv4xr-project/iv4xr-se-plugin) has to be installed following [How to run the game with plugin](https://github.com/iv4xr-project/iv4xr-se-plugin#how-to-run-the-game-with-plugin) instructions.

### Test cases generation
Generation of abstract test cases for Space Engineers is performed with the following command
```
java -jar target/EvoMBT-x.x.x-jar-with-dependencies.jar -sbt -Dsut_efsm=labrectruits.random_medium
```
***EvoMBT*** output folder follows the same structure defined in the dedicated [wiki page](https://github.com/iv4xr-project/iv4xr-mbt/wiki#evombt-output-).

### Test cases execution on Space Engineers
[Start](https://github.com/iv4xr-project/iv4xr-se-plugin#how-to-run-the-game-with-plugin) Space Engineers before running test cases. Execution is performed running the following command
```
java -jar target/EvoMBT-x.x.x-jar-with-dependencies.jar -exec_on_sut -Dsut=SE -tests_dir=path/to/tests/folder/
```
where _path/to/tests/folder/_ is the folder that contains the abstract test cases generated in the previous step.


