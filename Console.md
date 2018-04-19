The console is a part of the UI package and is used for demo purposes only. If you want you can create your own representation of the algorithms and their results. `Simulation` will work as your primary interface for accessing the data within the program. During development the `Simulation` class will expand to support retrieval of all sorts of information about the state of the simulation. Currently there exists a handful of console commands:

### Load a scenario from a file
 Loads a scenario from a JSON file.

`load <file>`  
_\<file\>_: A file path to the JSON scenario. The path is relative to the project root.
 
**Example**:
```
load res/scenario1.json
```
  
### Formulate a plan:
Creates a plan from the currently loaded scenario.  
`plan`  
  
### Step through the simulation
The command will step once and activate and consume the next event.   
`step`  

### Show information
Shows information about the simulation.

`show [plan|plans|cost|start|goal|actions|event|status|algorithm|algorithms]`  
_plan_: Shows the best plan  
_plans_: Shows all valid plans  
_cost_: Shows the cost of the current plan  
_start_: Shows the start state of the scenario  
_goal_: Shows the end state of the scenario  
_actions_: Shows all the actions the scenario contains  
_event_: Shows the keys and values that the next event change  
_status_: Shows whether the simulation has finished  
_algorithm_: Shows the currently selected algorithm  
_algorithms_: Shows all algorithms that you use  
  
**Example**:
```
show plan
```

### Select an algorithm
Selects an algorithm to use for future plan commands.

`use <algorithm>`  
_\<algorithm\>_: The name of the algorithm to use, see `show algorithms`.

**Example**:
```
use heap
```

### Set event key
Sets a `integer` value with a key for the next event.  

`set <key> <value>`  
_\<key\>_: The name of the key
_\<value\>: The value bound to the key

**Example**:
```
set testkey 1
```

### Unset an event key
Unsets a value change from the next event.

`unset <key>`  
_\<key\>_: The name of the key
  
**Example**:
```
unset testkey
```

### Show help
Shows help text.  
`help`  

### Exit
Exits the console (and program).  
`exit`  