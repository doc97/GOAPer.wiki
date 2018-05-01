# Algorithms: explained
 
## Overview

**The general problem**  
A `PlanningAlgorithm` should find the best sequence of actions to get from the start state to the wanted goal state. What is "best" is up to each algorithm to decide.

**What is the input?**  
The inputs are:

- A start state
    - A list of keys, eg. [money = 10, supply = 5]
- The desired goal state
    - A list of preconditions, eg. [money > 0, supply == 20]
- A set of actions
    - Eg. ["buy 5 supply", "buy 10 supply"]

**What is the output?**  
The output is a sequence of actions.

## Naive algorithm

**What are the steps?**  
The algorithm works its way from the goal to the start. So for each action:

**Step 1**: Find good actions  
Determine if the action is a "Good Action". This is used filter out actions that do not contribute towards reaching the goal. How this is achieved is explained [later](#finding-good-actions).

**Step 2**: Create a new edge  
If the Action is good, create a new edge representing the Action and a node it connects to. Save the requirements and consumption of resources of the Action. The new node is located at the end of the action chain.

**Step 3**: Check for completeness  
Check if we have found a valid plan. This is done by starting at the start state (node) and then in the reverse order of addition, connect the actions one by one so that it becomes a long chain. For every action that is added the algorithm checks whether all requirements for that action have been met. If not, then we know that the sequence of actions is incomplete and the check can return false. If all actions are valid, check that the goal's requirement have also been met.

**Step 4**: Repeat until the plan is complete  
If the check fails then more actions are needed so go back to steps 1, unless, no good actions can be found, in which case terminate and return an empty sequence.

**Step 5**: Reverse actions sequence  
We now have a sequence of actions (edges) that lead from the start state (node) to the goal state (node). The last thing to do is to reverse the order of the actions to get a natural ordering of the first action being at index 0.

(**Step 6**): Since the `PlanningAlgorithm` interface requires the method `formulatePlans` to return a list of plans, the algorithm is going to return the recently found plan as well as all the other plans that are currently being probed.

## Heap algorithm

**What are the steps?**  
The algorithm works its way from the goal to the start. The algorithm is heap-based, meaning that it will sort the probed plans according to some heuristic. The heuristic could be anything but for this algorithm I've chosen to use

    plan.goal.deficitCost(plan.state) + plan.cost

What the `deficitCost` here means, will be explained in greater detail [later](#deficit-how-do-you-define-it), but the short version is "_a value representing how far from the goal we are_".

**Step 1**: Check for completeness  
Take the most promising plan (the first element in the minimum heap) and check if the plan is a valid plan. If that is the case, reverse the sequence of actions and don't forget to return the rest of the plans in the heap as well.

If the most promising plan is not complete, then for each action:

**Step 2**: Find good actions  
Determine if the action is a "Good Action". This is used filter out actions that do not contribute towards reaching the goal. How this is achieved is explained [later](#finding-good-actions).

**Step 3**: Create a new edge  
If the Action is good, create a new edge representing the Action and a node it connects to. Save the requirements and consumption of resources of the Action. The new node is located at the end of the action chain.

**Step 4**: Go to step 1

## Finding good actions

The act of filtering out actions can be difficult, but I am using the following code.
```Java
public boolean isGoodAction(SubPlan current, Action action) {
    State oldState = new State(current.getState());
    State newState = new State(current.getState());
    action.getPostcondition().activate(newState);

    float oldRequirements = current.getGoal().getDeficitCost(oldState);
    float newRequirements = current.getGoal().getDeficitCost(newState);
    return newRequirements < oldRequirements;
}
```
I first create two copies of the current state. This is to avoid making changes to the original state. Then I take the action and activating the postcondition, essentially altering `newState`.

I then compare the deficit cost of the two states in regards to the goal of the current goal. The action is deemed "good" if the new deficit cost is lower than the previous deficit cost. So if the action has had a positive effect, then it is accepted as a good action.

## Deficit, how do you define it?

Next we will look at how I have defined the deficit cost. A word deficit means a lack of something and I have simply assigned an integer value to the magnitude of that deficit.

The first requirement of the goal is the **primary** requirement. All other requirements originate from an action. All requirements should be completed in order, meaning that the plan should first satisfy the primary requirement and then later satisfy the additional requirements one-by-one posed by the actions.

Thus, the deficit is **only** calculated for the current requirement that is being worked on. The deficit of a requirement is calculated as the integer distance (positive) from the desired value.  
To break it down, here are a few examples:

**Example \#1: Equal to 4**
	
    deficit = |4 - current value|
    
    # General formula
    deficit = |target - current|

**Example \#2: Less than 7**

    deficit = 0 if current value < 7 else current value - 7 + 1
    
    # General formula
    deficit = 0 if current < target else current - target + 1

The reason for the `+ 1` is that `deficit` should be `1` if `current` is equal to `target`.

**Example \#3: Greater than or equal to 3**

    deficit = 0 if current value >= 3 else 3 - current value
    
    # General formula
    deficit = 0 if current < target else target - current