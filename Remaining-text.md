## How can I achieve remaining texts in commands?

You can use "CustomCommandRemainingText" on the last parameter of a command method for that.  
This will allow as many arguments as you want to be saved in one variable.

Example:
```csharp
[CustomCommand("ban")]
public void Ban(Player admin, Player target, [CustomCommandRemainingText] string reason) 
{

}
```
```
/ban PlayerXY You have used cheats.
```
The reason will be "You have used cheats.".