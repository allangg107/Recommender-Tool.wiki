### Driver
This is the main method. It only requires the path to the user setting JSON file, which includes the path to the input data along with constraints and additional metrics.
Driver instance works in the following steps:
1. Load the JSON file from the given JSON file path, which is given by the user.
2. Load customized metric score if this is included in the user setting JSON file.
3. Parse input data, which is then used for solving user-given constraints.
4. Direct output data to user-designated location, which is given in the user setting JSON file.

### InputDataHandler
This component is to parse the input data and calculate the values of each user-defined metric score if applicable. The outcome of this component is to construct the defenderDict for the constraint solver to recommend based on user-given constraints. The only public method `handle` is to parse the input data and return a recommendation list for all available testing parameters. Testing parameters include a set of a specific dataset, model, and adversarial attack. 
The function assumes the input data follow a certain order. The order is in the JSON input file structure which can be found in this [[link|Required files]].

Component variables:
`scoreCalculatorFuncDict` (required, dictionary): key is name of calculator and value is the associated callable function which takes in kwargs as argument containing all defender performance.
`verbose` (optional, bool): printing progress
`settingKwargs`(required, dictionary): stores the user setting JSON file.

Public method `handle`:
Arguments:
	jsonFilePath(string): path to the input data JSON file
Returns: a recommendation dictionary
### DynamicClassLoader
This component loads other components given a path to the file and a name of the component. This DynamicClassLoader only has one public method `load` to load an instance of a given class along with its path.

### ConstraintSolverClassLoader
As users may want to use different constraint solvers other than PulP, users can provide the implementation. The component name and the path leading to the implementation shall be present in the user setting JSON file. The ConstraintSolverClassLoader utilizes an instance of DynamicClassLoader to load a user-defined constraint solver given a path and a component name. Program will execute the only public method `loadSolver` to load the desirable constraint solver instance. Noticeably, the variable kwargs must contain all three required key-value pairs.

_Component variables:_
* `path` (required, string): path to the implementation (e.g, Solvers.ConstraintSolver)
* `name` (required, string): name of the constraint solver (e.g, PulP)
* `kwargs` (required, dictionary): parameters for the constraint solver
Public method `loadSolver`:
Arguments:
* `constraintObjectList`: a list of constraint objects to be present to the constraint solver
* `defenderDict`: a dictionary containing defender name as key and its performance as value
* `defenderNames`: a list of defender names, used a key list for defenderDict
Return loaded constraint solver instance


### CustomizedMetricScoreClassLoader
Similar to ConstraintSolverClassLoader, customizedMetricScoreClassLoader handles the loading customized metric calculator process. It requires the path to the implementation and the name of the metric component. As a result, it has only 1 public method `loadScore` which is used to load the customized metric calculator when it is applicable. User provides the path and the name of the user-defined metric calculator in the user setting JSON file.

_Component variables:_
* `path` (required, string): path to the implementation (e.g, customizeed_metrics.Metrics)
* `name` (required, string): name of the constraint solver (e.g, CS01)
* `kwargs` (required, dictionary): parameters for the user-defined metric calculator

Public method `loadScore`:
Arguments: None
Return loaded user-defined metric score calculator instance

### OutputHandler
This component saves a given output to a user-defined location. The default output path is to the terminal in case the variable `output_file_path` is given in the `output` section of the user setting JSON file. If a JSON file name is provided, the instance of OutputHandler will match the dictionary output to the designated JSON output file. The only public method `saveOutput` will be executed to save the values held by the component variable output.

_Component variables:_
* `outputFp` (required, FILE): output file pointer
* `setting` (required, dictionary): output setting from user setting JSON file

Public method `saveOutput`:
Arguments:
* `output` (required, dictionary): dictionary output to be saved later
Returns None

### CustomizedScoreDictionaryBuilder
This component is to build a dictionary where the key is the name of a user-defined metric calculator and the value of the function `getScore`, which is to calculate the score. This dictionary would be used in the InputDataHandler component to calculate all the user-defined metric scores. The only public method buildCustomizedDict is to construct the mentioned dictionary from the value of the `customized_metric_score` section in the user setting JSON file.

_Component variables:_
* `settings`: user setting JSON file

Public method `customized_metric_score`:
Arguments: None
Return a dictionary where key is the name of a user-defined metric calculator and the value of the function `getScore`

### Utility_components
Component `CreateTemp` is to create a temporary file and write a given input to that temporary file. The public method `createTempFile` takes in an argument `contentToWrite` and returns None. Specifically, the method `createTempFile` first creates a temporary file then writes the value stored in variable `contentToWrite` to the newly temporary file. The public method closeTempFile is to remove all the temporary files after use to prevent memory leak. This component is mainly used for unit and integration testing.

_Component variables:_
* `tempPath`(required, string): the directory where the temporary file resides (e.g, “.” for the current directory.
* `suffix`(optional, string): suffix for the temporary file (e.g, .py or .json)

Public method `createTempFile`:
* Arguments:
  * `contentToWrite`(required, dictionary): dictionary or string to be saved to the temporary file
* Return None

Public method `closeTempFile`:
* Arguments: None
* Return None