## [CAU_animate_fnc_add](https://github.com/ConnorAU/A3AnimatePAA/blob/master/addon/functions/fn_add.sqf)
![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Local](https://community.bistudio.com/wikidata/images/5/52/effects_local.gif)  

#### Definition: 
Adds a new animation task on the client where the function was executed  

#### Syntax 1:   
- Target (Object, Control or String)
- Class (String) Name of an animation preset found in `CfgAnimatePAA` ([example](https://github.com/ConnorAU/A3AnimatePAA/blob/master/demo/config.cpp#L26-L44))  

#### Syntax 2:   
- Target (Object, Control or String)
- Parameters (Array)  
&nbsp;&nbsp;&nbsp;&nbsp;0: Path (String or Array of Strings) File path or marker class. Use an array of paths to support object texture layers.  
&nbsp;&nbsp;&nbsp;&nbsp;1: Frames (Array)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0: Minimum frame index (Number)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1: Maximum frame index (Number)  
&nbsp;&nbsp;&nbsp;&nbsp;2: Interval (Number) Seconds between frame iterations  
&nbsp;&nbsp;&nbsp;&nbsp;3: Mode (Number) Animation behaviour  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - start at min frame, reach max frame, return to min frame, repeat  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - start at min frame, reach max frame, reverse frame by frame back to min frame, repeat  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - start at min frame, reach max frame, end loop (texture stays on final frame)  

#### Example 1:
```sqf
[_vehicle,"SomeAnimationClass"] call CAU_animate_fnc_add;
```

#### Example 2:
```sqf
// View this example in the demo release
[ 
    uiNamespace getVariable ["CAU_animate_demo_ctrl",controlNull], 
    [ 
        "\a3\boat_f_destroyer\destroyer_01\data\destroyer_01_n_0%1_co.paa", // Image path. %1 specifies where the iteration value is in the file name. 
        [3,7], // Sub-set of frames selected for a shorter animation
        0.5, // 0.5 second interval between frame iterations
        1 // forward-backward animation mode
    ] 
] call CAU_animate_fnc_add;
```