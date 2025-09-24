# Minecraft support

Test generation is triggered with the following command:

> java -jar target/EvoMBT-x.x.x-jar-with-dependencies.jar -sbt -Dalgorithm=algorithm -Dsearch_budget=budget -Dsut_efsm=sut -Drandom_seed=seed -Dmodelcriterion=criterion -Dshow_progress=progress

Where:

- *algorithm* specifies the search algorithm. Valid values are mosa, monotonic_ga, steady_state_ga, spea2, and nsgaii, default=mosa;
- *budget* is the budget in seconds the algorithm has to generate a test suite, default=60;
- *sut* represents some predefined EFSM configuration. Valid values for minecraft are: minecraft.damage, minecraft.durability, minecraft.cart
- *seed* is the random seed used by the search algorithm, default=current_time_milliseconds;
- criterion is the coverage criterion. Valid values are state and transition, default=transition;
- *progress* switches on or off the progress bar during the search phase, default=true

Example command:

> java -jar target/EvoMBT-1.3.0-jar-with-dependencies.jar -sbt -Dsut_efsm=minecraft.durability

## Run on SUT

Running tests on Minecraft is supported through https://github.com/se-fbk/MineflayerTestbench which has to be downloaded separately, after downloading, please follow the instructions in the README file to install dependencies and compile (`npm i && npm run build`).

The Minecraft server needs to be set up and started manually prior to running this. Authentication has to be set to offline mode and a superflat void preset world is reccommended but not necessary.

> java -jar target/EvoMBT-x.x.x-jar-with-dependencies.jar -exec_on_sut -Dsut=MC -tests_dir=test -sut_exec_dir=path_to_mieneflayer_test -sut_executable=level_csv -server_address=address -agent_name=username -Dmc_x=x -Dmc_y=y -Dmc_z=z 


Where:

- *test* the folder that stores the tests given as output in the generation phase
- *path_to_mieneflayer_test* is the path to the root of the Mineflayer testbench repository
- *level_csv* is the path to the level file associated with the current test, example levels are provided under src/main/resources/minecraft_levels (unlike for [LabRecruits](path_to_mieneflayer_test) the .csv extension SHOULD be provided)
- *address* is the address of the Minecraft server, we expect the server to already running on. Keep in mind the server needs to be set to offline mode for the agent to be able to join. Defaults to `localhost:25565`.
- *username* is teh username that will be used as the agent, remember taht for every unique username, you will manually have to `/op` the bot in the server console the first time. Default to "Bot".
- *x, y* and *z* are the bottom most x,y,z corner of the level where it will be placed in the world. They default to 16, 64, 0 respectively.

Example command:
> java -jar target/EvoMBT-1.3.0-jar-with-dependencies.jar -exec_on_sut -tests_dir=mbt-files/tests/minecraft.durability/MOSA/1757943311841/ -Dsut=MC sut_exec_dir=~/Documents/thesis/mineflayer-test -sut_executable=mbt-files/tests/minecraft.durability/level.csv


## Details for creating new levels

InParameters from the EFSM model are converted into MineflaterTestbed actions in the following way:

The name and value of the Vars in the parameter, as well as the target state id of the current transition are all used in order to construct actions. For example if a Var is structured like this: `action_name::param` = `value` it will convert to 

```
{
    "name": "action_name",
    "target": transition_target_state_id,
    "param": value
}
```

More parameters can be added if needed by adding more Vars to the inParameter one after the other.

In order to allow for multiple actions of the same kind in one parameter, the `^` separator can be used, and anything after it will be discarded so a var with ID `action_name^2::param` will be treated the same as what we've seen previously but as a separate action instead of a new parameter of the previous action. Dynamic context variables can also be used to check against model parameters as used in some provided examples.

This is also valid for states, so `block` and `block^1end` will refer to the same target while being two different states. They can be used for comments as well if the state alone is not clear enough.

OutParams are converted to MineflaterTestbed check actions, the format is the same but the action name should omit "check_", so `inventory::expect` = `"stone_pickaxe"` will convert to 

```
{
    "name": "check_inventory",
    "expect": "stone_pickaxe",
    "expect_result": true        // expect_result is implicity assumed true unless specified so it won't show up in the concrete test json
}
```