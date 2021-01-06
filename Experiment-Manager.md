# Experiment Manager

The Experiment Manager is a tool that can be used with any script and will change independent variables and record dependent variables. 

![](https://github.com/CUEDOS/Unity/blob/master/bin/ExpManager%20Images/Interface.jpg)

## Quickstart
1. Add the experiment manager script to _any_ gameObject
2. Select the _target script_ with independent and dependent variables (For example: Independent - Spawn Rate, Dependent - Density)
3. Select variables from drop-down menus and method of data collection
4. Set the final variables

You MUST have a `ResetExperiment` which takes `Dict<string, float>` as the sole argument in your target script. An example is below:

` public void ResetExperiment(Dictionary<string, float> dict)
        {
            // Set new variables
            foreach (var kvp in dict)
            {
                GetType().GetField(kvp.Key).SetValue(this, kvp.Value);
            }
            
            // Clear environment
            var agents = GameObject.FindGameObjectsWithTag("UAV");
            foreach (var agent in agents)
            {
                DestroyImmediate(agent);
            }
            
            //Reset variables
            Density = 0f;
            Number = 0f;
        }`

## Experiment variables
**Experiment Time** - Takes time in seconds
**Directory** - Takes path to save directory (Tip: Go to the directory you want the file in, right-click and select _copy path_)
**File Name** - Takes file name with **no** extension (All files are `.csv`)