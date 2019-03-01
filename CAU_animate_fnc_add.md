## [CAU_animate_fnc_add](https://github.com/ConnorAU/A3AnimatePAA/blob/master/addon/functions/fn_add.sqf)
![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Local](https://community.bistudio.com/wikidata/images/5/52/effects_local.gif)  

#### Definition: 
Adds a new animation task on the client where the function was executed  

#### Syntax:   
- 0: Target (Object or String)
- 1: Class (String) must match a class found in `CfgAnimatePAA`

#### Example:
```sqf
[_vehicle,"SomeAnimationClass"] call CAU_animate_fnc_add;
```