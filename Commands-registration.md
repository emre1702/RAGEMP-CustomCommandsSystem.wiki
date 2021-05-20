## Which methods will be registered?

If you register the commands, the system will search in that specific assembly for all methods with a "CustomCommand" attribute.  
The command can be private, public, static, non-static etc., it doesn't matter.


## Anything to be worried about?

Yes! If you have non-static command methods, the system will need exactly one instance of that class.  
So that will automatically create an instance (max 1) of that class on commands register.  
If you have any code in a parameterless constructor, the code will be executed. 
If you don't have any parameterless constructor, the code will fail.  
For more info read the comment on RegisterCustom method (see below) in C#.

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
