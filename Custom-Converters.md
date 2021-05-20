## What does a converter do?

A converter converts the users input to the type the command method needs.  

Example:  
```csharp
[CustomCommand("mycommand")]
public void MyCommandMethod(Player player, Vector3 position, Player target, int amount)
```
Here each of the types have their own converter.  
So if a user uses this command:
```
/mycommand 213.3 3.42 5.65 Bonus 5
```
The first 3 parameters will be used for Vector3, "Bonus" for Player and "5" for the amount.

## Default converters

This command system implements predefined converters for all basic C# types.  
  
Also there are converters for these RAGE:MP types:
* Vector3 (X, Y, Z)
* Color (R, G, B)
* ComponentVariation (Drawable, Texture, Palette)
* Decoration (Collection, Overlay)
* Headblend (9 Arguments for Shapes, Skins and Mix)
* HeadOverlay (Index, Opacity, Color, SecondaryColor)
* Quaternion (X, Y, Z, W)
* VehiclePaint (PaintType, PaintColor)

## Set Converter (sync)

To register a custom converter, use this command.
```csharp
using CustomCommandSystem.Integration;

NAPI.Command.SetConverter<Type>(int amountArgumentsNeeded, ConverterDelegate converter);
```
Example:
```csharp
NAPI.Command.SetConverter<int>(1, (player, args, cancel) => int.Parse(args[0]));
```
Use NAPI.Task.Run for NAPI code in convertes!  
It's not guaranteed that the converter code will be run in the main thread.


## Set Converter (async)

To register a custom async converter, use this command.
```csharp
using CustomCommandSystem.Integration;

NAPI.Command.SetAsyncConverter<Type>(int amountArgumentsNeeded, ConverterDelegate converter);
```
Example:
```csharp
NAPI.Command.SetConverter<Player>(1, PlayerConverter)

private async Task<Player> PlayerConverter(Player player, ArraySegment<string> args, CancelEventArgs cancelErrorMsgOnFail) 
{
    Player? target = null;
    NAPI.Task.Run(() => target = NAPI.Player.GetPlayerFromName(args[0]));
    await NAPI.Task.WaitForMainThread();
    if (target is null)
    {
        cancelErrorMsgOnFail.Cancel = true;
        NAPI.Task.Run(() => player.SendChatMessage("Player with that name could not be found!"));
    }
    return target;
}
```
Use NAPI.Task.Run for NAPI code in convertes!  
It's not guaranteed that the converter code will be run in the main thread.

