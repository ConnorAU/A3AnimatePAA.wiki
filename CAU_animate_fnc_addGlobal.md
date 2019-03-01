## [CAU_animate_fnc_addGlobal](https://github.com/ConnorAU/A3AnimatePAA/blob/master/addon/functions/fn_addGlobal.sqf)
![Server Execution Only](https://community.bistudio.com/wikidata/images/9/9f/Exec_Server.gif) ![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Global](https://community.bistudio.com/wikidata/images/f/f7/effects_global.gif)  

#### Definition: 
Adds a new animation task on all connected and JIP clients. This function must be executed on the server. Executing on a client will redirect the request to the server automatically.

#### Syntax:   
- 0: Target (Object or String)
- 1: Class (String) must match a class found in `CfgAnimatePAA`

#### Example:
```sqf
[_vehicle,"SomeAnimationClass"] call CAU_animate_fnc_addGlobal;
```