## Register

To register custom commands, use on of these codes.
```csharp
using CustomCommandSystem.Integration;

NAPI.Command.RegisterCustom();
NAPI.Command.RegisterCustom(Assembly assembly);
```
The first one will register all the commands in the current assembly (project).  
With the second one you can also register commands from any other assembly.


## Unregister

To unregister custom commands, use on of these codes.  
```csharp
using CustomCommandSystem.Integration;

NAPI.Command.UnregisterCustom();
NAPI.Command.UnregisterCustom(Assembly assembly);
```
The first one will unregister all the commands in the current assembly (project).  
With the second one you can also unregister commands from any other assembly.  
