The access point displays a control in a corner of your game that opens a Game Center dashboard when the player taps or clicks it.

## How to use.
Set [Active](https://api.stansassets.com/ios-native/SA.iOS.GameKit.GKAccessPoint.html#SA_iOS_GameKit_GKAccessPoint_Active) to `true` to display the access point control.

```csharp
using SA.iOS.GameKit;
...

GKAccessPoint.Active = true;
```

You can change the default location of the control, use the [Location](https://api.stansassets.com/ios-native/SA.iOS.GameKit.GKAccessPoint.html#SA_iOS_GameKit_GKAccessPoint_Location) property.

```csharp
using SA.iOS.GameKit;
...

GKAccessPoint.Location = GKAccessPointLocation.TopTrailing;
```

### Highlights
The [ShowHighlights](https://api.stansassets.com/ios-native/SA.iOS.GameKit.GKAccessPoint.html#SA_iOS_GameKit_GKAccessPoint_ShowHighlights) property indicates whether to display highlights for achievements and current ranks for leaderboards.

```csharp
using SA.iOS.GameKit;
...

GKAccessPoint.ShowHighlights = true;
```


### Observe
In addition, you can check if the game is presenting the Game Center dashboard using `GKAccessPoint.IsPresentingGameCenter` or if the access point is visible with `GKAccessPoint.Visible`