## Application
- Lategame Upgrades mod currently has two implementations of applications from this API:
   - Its [upgrade store](https://github.com/Malcolm-Q/LC-LateGameUpgrades/blob/main/MoreShipUpgrades/Misc/UI/Application/UpgradeStoreApplication.cs)
   - And its [Weather Probe feature](https://github.com/Malcolm-Q/LC-LateGameUpgrades/blob/main/MoreShipUpgrades/Misc/UI/Application/WeatherProbeApplication.cs)
- You can use these two as an example of creating your own application as it pretty much uses most of the API for the intended effect.

## Custom Text Elements
- Lategame Upgrades mod currently has one implementation of a custom text element:
   - Its [Upgrade Cursor element](https://github.com/Malcolm-Q/LC-LateGameUpgrades/blob/main/MoreShipUpgrades/Misc/UI/Cursor/UpgradeCursorElement.cs) used in its upgrade store application.

## Registration
```c#
  InteractiveTerminalManager.RegisterApplication<UpgradeStoreApplication>(["lgu", "lategame store"]);
  InteractiveTerminalManager.RegisterApplication<WeatherProbeApplication>("probe");
```