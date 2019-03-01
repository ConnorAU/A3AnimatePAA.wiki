## [CAU_animate_fnc_removeGlobal](https://github.com/ConnorAU/A3AnimatePAA/blob/master/addon/functions/fn_removeGlobal.sqf)
![Server Execution Only](https://community.bistudio.com/wikidata/images/9/9f/Exec_Server.gif) ![Arguments: Global](https://community.bistudio.com/wikidata/images/2/25/arguments_global.gif) ![Effect: Global](https://community.bistudio.com/wikidata/images/f/f7/effects_global.gif)  

#### Definition: 
Removes an existing animation task on all connected clients and the JIP queue. This function must be executed on the server. Executing on the client will redirect the request to the server automatically.

#### Syntax:   
- 0: Target (Object or String)
- 1: remoteExec JIP ID (String) (Optional)

#### Example:
```sqf
[_vehicle,"uniqueJipID"] call CAU_animate_fnc_removeGlobal;
```
