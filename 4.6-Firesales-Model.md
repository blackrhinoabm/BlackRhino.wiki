# Example 5: Firesales model

## Economics of the model 
<sub>This section references https:<span>//en.wikipedia.org/wiki/DeGroot_learning</span></sub>

Simple Degroot learning model with three individuals which are pooling their opinion to reach a consensus. The DeGroot model is a rule-of-thumb type of social learning process. It takes a society of _n_ agents where everyone has an opinion on a subject, represented by a vector of probabilities
![equation](https://latex.codecogs.com/gif.latex?p%280%29%3D%5Cleft%20%28p_%7B1%7D%280%29...p_%7Bn%7D%20%5Cright%20%280%29%29).

Agents obtain no new information based on which they can update their opinions but they communicate with other agents. Links between agents and the weights they put on each other’s opinions are represented by a matrix _T_ where _Tij_ is the weight that agent _i_ puts on agent _j's_ opinions. The matrix is a one-to-one relationship with a weighted, directed graph where the agents are the nodes and the edges represent the probabilities associated with their opinions. 

The agent’s opinions are updated each period as ![equation](https://latex.codecogs.com/gif.latex?p%28t%29%20%3D%20Tp%28t-1%29) so the _t_ th period opinions are related to the initial opinions by
![equation](https://latex.codecogs.com/gif.latex?p%28t%29%20%3D%20T%5E%7Bt%7Dp%280%29).

The idea is that at some point, the agents converge to one opinion. This is done with the usage of the Markov chain theory under which the limit ![equation](https://latex.codecogs.com/gif.latex?p%28%5Cinfty%29%20%3D%20%29%5Clim_%7Bx%20%5Cto%20%5Cinfty%20%7Dp%280%29%20%3D%20%5Clim_%7Bx%20%5Cto%20%5Cinfty%20%7DT%20%5E%7Bt%7Dp%280%29)  exists for any initial beliefs ![equation](https://latex.codecogs.com/gif.latex?p%280%29%20%5Cin%20%5B0%2C1%5D%5E%7Bn%7D).  If there is a group C of individuals, they reach a consensus if ![equation](https://latex.codecogs.com/gif.latex?p_i%7B%28%5Cinfty%29%7D%20%3D%20p_j%7B%28%5Cinfty%29%7D) for any ![equation](https://latex.codecogs.com/gif.latex?i%2Cj%20%5Cin%20C). When there is a strongly connected group, they reach a consensus for every initial vector of beliefs if and only if they reach a consensus inside the groups but there is not necessarily a consensus at the society level.


## Running: 
Type in `python abm_degroot.py` in the bash command line to execute the program. 

## Folders and Files 

**Abm_degroot.py**– The main file calling the example to be run. It has hardcoded arguments (line 37) `args = ["configs/environments/", "test_degroot", "log/"]` which point to the environment directory, the identifier of the simulation (i.e. the identifier of the environment config file), and the log directory. 
	This script 
-	initializes the environment via `environment.initialize(environment_directory, identifier)`, which is a function that reads the environment congif file and initializes the agents
-	initializes the runner via ` runner.initialize(environment)`,which is a function that calls the updater class and assigns the parameter num_sweeps to the num_sweeps variable
-	and does the update with `runner.do_run(environment)`
All of this is done _x_ number of times, where _x_ is set in the `num_simulations` parameter in the _environment config file_.  Note: In the beginning, we use if \__name__ == \__main__\: to only run the script if it’s the main script and not if it’s imported. We also import the Runner and Environment class from `src.environment `and `src.runner`

**abm_template/**– Folder containing the current (at the time of creating the example) abm_template package, i.e. the abstract classes upon which the source code is based, providing super-classes and super-methods which are inherited

**config/agents/** - Folder containing config files for all agents. The Config file for agent _i_ is an xml files with parameters describing the “starting opinion" of _i_ and the weights assigned to the other agents (i.e. how much the agent _i_ trusts the opinions of the other agents). It is essential that  `identifier` is in the config file and that identifiers are unique (not only among certain kinds of agents, but globally across agents, otherwise it will raise errors). The starting wrapper `<agent></agent>` can in principle be anything, but it’s good practice to keep them with the same names as the agent it belongs to. Parameters are within `<parameter></parameter>`, and require a type (static or transition), a name (string), and a value.

`<agent identifier='agent_one’>`
  `<parameter type='static' name='starting_opinion' value='1'></parameter>`  
  `<parameter type='transition' name='agent_one' value='0.5'></parameter>`  
  `<parameter type='transition' name='agent_two' value='0.25'></parameter>`  
  `<parameter type='transition' name='agent_three' value='0.25'></parameter>`  
`</agent>`

**config/environments/**– Folder containing the _environment config file_ for the simulation, an xml file, see the example below. In our environment config file `test_degroot.xml` parameters are wrapped inside `<parameter>`</parameter> and require type and value, i.e. the number of simulations and number of sweeps per simulation, as well as the number of agents and the directories which store the config files for the agent and measurement script.  
`<environment identifier='tests_for_degroot_learning'>`   
   `<!-- simulation parameters -->`  
 	`<parameter type='num_sweeps' value='5'></parameter>`  
  	`<parameter type='num_simulations' value='2'></parameter>`  
  	`<parameter type='num_agents' value='3'></parameter>`  
  	`<parameter type='agent_directory' value='configs/agents/'></parameter>`  
	`<parameter type='measurement_config' value='configs/output_opinion.xml'></parameter>`  
`</environment>`  

**networkx/** Folder containing the networkx package which enables python to create Directed Graphs. We create nodes for the individual agents and add edges which store the transition probabilities. 

**src/** –  Folder containing  source files for the simulator:
   - **init.py** – required so that python is able to look for \*.py scripts across the src folder directory
   - **agent.py** – a script containing the class for the agents, which are characterised by an `identifier` (should be a unique string), `parameters` (dictionary), `state_variables` (a dictionary, not used in this example), and `accounts` (for storing transactions; not used in our example, but we need to include it because we inherit from the BaseAgent class).
There are standard methods, inherited from BaseAgent, which can be used to change variables. The variables can be changed with `get/set` standard functions as described in the file. There are functions for printing the agent (\__str__\) and the parameters. Implemented \__getattr__ function means that parameters don’t need to be extracted from the dictionaries by hand (e.g. `agent.parameters[“name_of_parameter”]`), but can be called as an attribute directly (e.g. `agent.name_of_parameter`). This means that variable names need to be unique among parameters and state_variables.
We need to read the agent config file and assign probabilities as edges to our Directed graph which stores the trust matrix.   The method   `def create_temp_variable(self, environment)`is the method specific to our degroot learning model. It iterates over every agent in the agent list in environment, takes its opinion variable, multiplies it with the weight stored in the transition_probabilities network graph and assigns it to the temporary variable `tempv`.  The `return` is needed to pass the `tempv` variable back to the updater script.

- **environment.py** – a class for the environment (inherited from BaseConfig from abm_template) that contains the global parameters of the simulation. It’s characterised by an 'identifier' (should be a unique string), `static_parameters` (dictionary), `variable_parameters` (a dictionary, not used in this example), `assets` and `shocks`. In particular, we have parameters for the number of simulations to run (num_simulations), number of sweeps (steps) per simulation (num_sweeps), number of agents (num_agents), and the directories in which configs for specific agent types are stored (agent_directory). Environment also has a list containing the agents. There are standard functions for printing the environment, the parameters, and writing the config file (\__str__, `print_parameters`, `write_environment_file`). Function `read_xml_config_file` reads the xml file with parameters.   
When the environment is initialized, it zeroes out all the variables, reads the config file from the supplied directory, and creates all the agents from their respective directories (this utilizes `initialize_agents_from_files`). Implemented `get_agent_by_id` function returns an object with the agent with specified identifier. This function requires all agents to have unique identifiers (it is recommended their identifiers are prefixed with the type of the agent, e.g. agent_id) Implemented \__getattr__ function means that parameters don’t need to be extracted from the dictionaries by hand (e.g. `environment.static_parameters[“name_of_parameter”]`), but can be called as an attribute directly (e.g. `environment.name_of_parameter`). This means that variable names need to be unique among parameters and state_variables.
- **runner.py** – a class for handling the actual running of the model (inherited from BaseRunner from abm_template), initializes the updater and runs the updating loop in the updater with             `self.updater.do_update(environment)` _i_ number of times, where _i_ is `num_sweeps` parameter from the environment config file. It also writes the sweep number and the updated agent_opinion to a csv file specified within the Measurement class. Users can also use the runner script to modify parameters, e.g. changing the number of sweeps, or printing items of interest to the screen, e.g. the content of the agent config file. 
- **updater.py** – a class containing the model (inherited from BaseModel from abm_template), it controls the updating of the agents. The updating process consists of the function `do_update`, which has two `for loops`, iterating over every agent in the agent list stored in environment:
   - First we call `agent.create_temp_variable(environment)` passing in the environment class because that’s where our transition probability graph is stored. The temporary variable containing the new opinion (check agent script for details) is assigned to the dictionary new_opinion with the agent_inditifier being the key via  `self.new_opinion[agent.identifier]`
   - Second, we assign `self.new_opinion[agent.identifier]` to  `agent.opinion` which replaces the agent’s old opinion with its new opinion. 
- **measurement.py** – contains class used for writing results of the simulation into the csv file. Its parent class is basemeasurement from abm_template. The script contains functions which 
   -	open the file
   -	read a measurement config xml-file
   -	use a wrapper to return the agents’ opinion to after every step
   -	write the results (this one is usually run within the runner after every update step), 
   -	close the file.   
 The measurement config xml-file is stored under ‘configs/’ and contains the filename of the output csv and also its setup, i.e. number of columns, headers, (which are hard-coded) and ‘values’.
 The strings assigned to ‘values’ in the measurement config xml-file are turned into the actual values (i.e. opinion of the agent after step i) by the wrapper function in measurement.py. The measurement class is called in the runner script. The directory of the measurement config xml file is stored as `<parameter  `
 `type=’measurement_config’ value=’configs/xxxx.xml’>` in the _environment config file_. 

_Documentation created by Paweł Fiedor (Pawel.Fiedor@uct.ac.za), Tina Koziol and Jesslyn Jonathan on the 19th of June 2016 in Cape Town._
 