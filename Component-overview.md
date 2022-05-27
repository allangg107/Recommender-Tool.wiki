### Driver
This is the main method. It only requires the path to the user setting JSON file, which includes the path to the input data along with constraints and additional metrics.
Driver instance works in the following steps:
1. Load the JSON file from the given JSON file path, which is given by the user.
2. Load customized metric score if this is included in the user setting JSON file.
3. Parse input data, which is then used for solving user-given constraints.
4. Direct output data to user-designated location, which is given in the user setting JSON file.

### InputDataHandler
This component is to parse the input data and calculate the values of each user-defined metric score if applicable. The outcome of this component is to construct the defenderDict for the constraint solver to recommend based on user-given constraints. The only public method `handle` is to parse the input data and return a recommendation list for all available testing parameters. Testing parameters include a set of a specific dataset, model, and adversarial attack. 
The function assumes the input data follow a certain order. The order is in the JSON input file structure which can be found in this [link](https://docs.google.com/document/u/2/d/1Bf5eucq4eGRU6hOztrn5nLcJARepQBbse7rYBQnRbJQ/edit).

Component variables:
scoreCalculatorFuncDict (required, dictionary): key is name of calculator and value is the associated callable function which takes in kwargs as argument containing all defender performance.
verbose (optional, bool): printing progress
settingKwargs(required, dictionary): stores the user setting JSON file.

Public method handle:
Arguments:
	jsonFilePath(string): path to the input data JSON file
Returns: a recommendation dictionary
### DynamicClassLoader
### ConstraintSolverClassLoader
### CustomizedMetricScoreClassLoader
### OutputHandler
### CustomizedScoreDictionaryBuilder
### Utility_components