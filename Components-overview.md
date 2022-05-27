### Driver
This is the main method. It only requires the path to the user setting JSON file, which includes the path to the input data along with constraints and additional metrics.
Driver instance works in the following steps:
1. load the JSON file from the given JSON file path, which is given by the user.
2. load customized metric score if this is included in the user setting JSON file.
3. parse input data, which is then used for solving user-given constraints.
4. direct output data to user-designated location, which is given in the user setting JSON file.

### InputDataHandler
### DynamicClassLoader
### ConstraintSolverClassLoader
### CustomizedMetricScoreClassLoader
### OutputHandler
### CustomizedScoreDictionaryBuilder
### Utility_components