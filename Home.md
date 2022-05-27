Welcome to the Recommender-Tool wiki!
There are two required JSON files: 
 * User setting file
 * Input JSON data file

**User setting JSON file**
* input_data_path (required, string): path to input data
* customized_metric_score(optional, list): list of user-defined metric calculations. For each metric:
  * name (required, string): name of the metric
  * path (required, string): relative path to the implementation of metric calculation
  * scoreCalculatorParam (optional, object): parameters passed to the metric calculation
* solver (required, object):
  * name (required, string): name of the constraint solver (e.g, PulP)
  * path (required, string): relative path to the implementation of constraint solver
  * constraints (required, list): constraints object list. For each constraint object, it requires:
  * constraint(required, string): name of the constraint (e.g, LpMaximize). Noticeably, the first constraint defines the optimization problem such as maximization or minimization. Later on, there shall be only one max or min constraint
  * constraint_value: in case of inequality constraint, provide the threshold value.
  * metric_name: metric that constraint will be applied to
* output (required, object):
  * output_file_path (required, string): indicate the relative path of where the output/recommendation would be saved. Default is the terminal or value "terminal"

**Input JSON data file**
The required input JSON data file has to follow the following format:

````
"data": {
 “<name_of_dataset>”: {
 “<name_of_classifier>” : {
   “baseline_performance”: {
	“natural_accuracy”: float,
	“natural_precision”: float,
	“natural_recall”: float,
	“natural_f1-score”: float,
	“Inference_elapsed_time_per_1000_in_s”: float
    }
   “<name_of_exp_settings_01>”: {
	“<name_of_attacker_01>”: {
	  “type_of_attack”: str (e.g, evasion)
	  “attacker_params”: {},
          “attacker_performance”:{
	    “robust_accuracy”: float,
		“robust_precision”: float,
		“robust_recall”: float,
		“robust_f1-score”: float
          }
					
	  “defenders”: [
            {
	     “<name_of_defender_01>”: string
	     “type”:”PREPROCESSOR”,
             “defense_params”: {},
             “defender_performance”:{
	       "natural_accuracy”: float,
	       “natural_precision”: float,
	       “natural_recall”: float,
	       “natural_f1-score”: float,
	       “robust_accuracy”: float,
	       “robust_precision”: float,
	       “robust_recall”: float,
	       “robust_f1-score”: float,
	       “inference_elapsed_time_per_1000_in_s”: float
             }
           },
           {
             “<name_of_defender_02>”: string
             “type”:”PREPROCESSOR”,
             “defense_params”: {},
             “defender_performance”:{
               “natural_accuracy”: float,
	       “natural_precision”: float,
	       “natural_recall”: float,
	       “natural_f1-score”: float,
               “robust_accuracy”: float,
	       “robust_precision”: float,
	       “robust_recall”: float,
	       “robust_f1-score”: float,
	       “inference_elapsed_time_per_1000_in_s”: float
             }
           }
         }
       }
     }
   }
 }
````
TBD
