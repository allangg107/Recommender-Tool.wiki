Welcome to the Recommender-Tool wiki!
There are two required JSON files: 
 * Input JSON data file
 * User setting file
**Input JSON data file**
The required input JSON data file has to follow the following format:
```
“data”: {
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
					
		“defenders”: {
	“<name_of_defender_01>”: {
		“type”:”PREPROCESSOR”,
“defense_params”: {},
“defender_performance”:{
	natural_accuracy”: float,
					“natural_precision”: float,
					“natural_recall”: float,
					“natural_f1-score”: float,
					“robust_accuracy”: float,
					“robust_precision”: float,
					“robust_recall”: float,
					“robust_f1-score”: float,
					“RT1000_in_s”: float
}
“
},
“<name_of_defender_02>”: {
“type”:”PREPROCESSOR”,
“defense_params”: {},
“natural_accuracy”: float,
				“natural_precision”: float,
				“natural_recall”: float,
				“natural_f1-score”: float,
				“robust_accuracy”: float,
				“robust_precision”: float,
				“robust_recall”: float,
				“robust_f1-score”: float,
				“RT1000_in_s”: float
}
}
}
}
}
}
}	
```

**User setting JSON file**

