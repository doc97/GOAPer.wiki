# Sample problem: Modified scenarioResource.json

There are 3 steps to modeling a problem and a fourth step to verify the solution. I recommend executing the steps in the order given below. The steps are:
1. What is the goal?
2. What actions are there?
3. What do you have at the start?
4. How would YOU do it?

But before you start, let's take a look at a short description of the problem.

**Short description**  
The world is Minecraft and I want to find a sequence of actions that leads to me having a furnace. I'd like it to be the most efficient way to get a furnace so that I can start cooking a meal.

Relevant crafting recipes are:

    Workbench: 4 wood (consumed)
    Wooden pickaxe: 5 wood (consumed) and requires a workbench
    Furnace: 8 stones (consumed)

Relevant resources are:

    Wood: Can be acquired without any prerequisites
    Stone: A pickaxe is required to mine stone (for the sake of the example)
    
Now let's start with the first step.

---

**What is the goal?**  
To have a furnace.

**What actions are there?**  
- Chop wood: +1 wood
- Mine stone: +1 stone, requires a pickaxe
- Craft workbench: -4 wood, +1 workbench
- Craft wooden pickaxe: -5 wood, +1 pickaxe
- Craft furnace: -8 stones, +1 furnace

**What do you have at the start?**  
One wood.

**How would YOU do it?**  
1. Chop wood x3
2. Craft workbench
3. Chop wood x5
4. Craft wooden pickaxe
5. Mine stone x8
6. Craft furnace

You can use your **own solution** to verify the results.

---

Now we have all the information we need to create a JSON representation of the scenario. First a quick refresher on what JSON notation looks like. Each object in JSON is wrapped inside `{ }` and a variable or field has the form:  
	
    "variableName": variableValue

The variable name is a "string" and the value can be an integer, a floating point or a string in which case it is wrapped in `""`. Arrays are marked with `[ ]`. That is all you need to know to understand the following explanations. 

We start off with what we have in the beginning, in this case it's one (1) wood. So the JSON for that looks like this:
```JSON
"start": [
    {
        "key": "wood",
        "value": 1
    }
]
```
The start state is defined by a set of keys or variables. The `key` field denotes the name of the key, or variable, while the `value` field denotes the integer value. It is important to remember to **not** write it as:
```JSON
"wood": 1	# NOT like this!
```

Next up we define the goal. It is a bit trickier so hang with me.
```JSON
"goal": [
    {
    	"key": "furnace",
        "value": 1,
        "reqCode": "=="
    }
]
```
It looks like `start`, except for the `reqCode`. The requirement code `reqCode` determines the requirement type. In code we could write it as:  
	
    furnace == 1		# variable furnace has to be equal to one
    
Supported requirement types are `"<"`, `">"`, `"<="`, `">="` and `"=="`. The equality requirement `"=="` is the default type, so it can be omitted, but I added it here for clarity.

Next up we have to convert all of the actions into JSON format. All of the actions have the same format and are basically an array of actions. The JSON has the following format:
```JSON
"actions": [
    {
    	"name": ...,
        "cost": ...,
        "precondition": [...],
        "postcondition": [...],
        "consumption": [...]
    },
    ...
]
```
The `name` (String) is the name of the action.  
The `cost` (Integer) is the _heuristic cost_ of the action.  
The `precondition` is an array of preconditions (explained below).  
The `postcondition` is an array of postconditions (explained below).  
The `consumption` is an array of postconditions (explained below).

The precondition JSON looks exactly like the one we wrote for the goal. Technically the goal is a specialized form of a precondition. The postcondition again, looks much like the precondition, but it has an operator code `opCode` instead of a `reqCode`. Here is an example.
```JSON
{
    "key": "wood",
    "value": 1,
    "opCode": "+"
}
```
`opCode` determines which operation the value is used with. The `"+"` is addition, meaning that the `value` (1) is **added** to the key `wood`. So basically this postcondition increments the key / variable `wood` by one.

Other supported operators are subtraction `"-"` and assignment `"="`. The assignment operator is the default so it can be omitted.

The `consumption` array is used for keys that are "consumed" when the action is used. So any keys that the action both requires and "uses" go in this array, and **not** in the `postcondition`. An example would be materials that are used when crafting an item. The crafted item would go into the `postcondition` array, while the materials would go in the `consumption` array.

Lastly I'll explain what I mean by _heuristic cost_. The meaning of the cost is decided by the person who creates the problem scenario. Usually it is used as a way to rank plans, a plan with a lower total cost is better. But the cost can also be ignored and not used, depending on how the used algorithm is written.
 
---

And that is all there is! Congratulations for making it this far. Now let's take a look at the final JSON with all of the pieces put together.
```JSON
{
    "start": [
    	{
            "key": "wood",
            "value": 1
        }
    ],
    "goal": [
    	{
            "key": "furnace",
            "value": 1
        }
    ],
    "actions": [
    	{
            "name": "Chop wood",
            "cost": 1,
            "precondition": [],
            "postcondition": [
            	{
                    "key": "wood",
                    "value": 1,
                    "opCode": "+"
                }
            ]
        },
        {
            "name": "Mine stone",
            "cost": 1,
            "precondition": [
            	{
                    "key": "pickaxe",
                    "value": 1
                }
            ],
            "postcondition": [
            	{
                    "key": "stone",
                    "value": 1,
                    "opCode": "+"
                }
            ]
        },
        {
            "name": "Craft workbench",
            "cost": 4,
            "precondition": [
            	{
                    "key": "wood",
                    "value": 4,
                    "reqCode": ">="
                }
            ],
            "postcondition": [
            	
                {
                    "key": "workbench",
                    "value": 1,
                    "opCode": "+"
                }
            ],
            "consumption": [
                {
                    "key": "wood",
                    "value": 4,
                    "opCode": "-"
                }
            ]
        },
        {
            "name": "Craft pickaxe",
            "cost": 1,
            "precondition": [
            	{
                    "key": "wood",
                    "value": 5,
                    "reqCode": ">="
                }
            ],
            "postcondition": [
                {
                    "key": "pickaxe",
                    "value": 1,
                    "opCode": "+"
                }
            ],
            "consumption": [
                {
                    "key": "wood",
                    "value": 5,
                    "opCode": "-"
                }
            ]
        },
        {
            "name": "Craft furnace",
            "cost": 8,
            "precondition": [
            	{
                    "key": "stone",
                    "value": 8,
                    "reqCode": ">="
                }
            ],
            "postcondition": [
                {
                    "key": "furnace",
                    "value": 1,
                    "opCode": "+"
                }
            ],
            "consumption": [
                {
                    "key": "stone",
                    "value": 8,
                    "opCode": "-"
                }
            ]
        },
    ]
}
```