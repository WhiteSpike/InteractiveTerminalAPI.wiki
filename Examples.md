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

## Simple example with code snippets
Let's make a simple application where it will display "Hello world!" on top of the screen with "Hope you're having such a lovely day!" text displayed inside with a prompt for the user saying "I absolutely am!" which will trigger exit of the application. The way for the user to access this application will be through "hello".

Let's start by making our screen. From what we described, we will need to have one text element to display the "lovely day" message and one cursor element for the user to select. Since we don't have much complexity in the screen itself, we will just use the good old default "BoxedScreen"
```c#
IScreen screen = new BoxedScreen()
{

   Title = "Hello World!", // Title is the text that is displayed in the box on top of the screen
   elements =
   [
      new TextElement()
      {
         Text = "Hope you're having such a lovely day!"
      }
   ]
}
```

Lovely! We now have a screen to display. But it currently doesn't have the prompt for our user to interact with. We will need to create a cursor menu!
```c#
CursorElement[] elements = new CursorElement[1]; // Since we will only have one user prompt to interact
elements[0] = new CursorElement()
             {
                Name = "I absolutely am!", // Text that will be highlighted when selected
                Action = () => UnityEngine.Object.Destroy(InteractiveTerminalManager.Instance) // The action that happens when the user confirms the prompt
             };
CursorMenu cursorMenu = new CursorMenu()
             {
                cursorIndex = 0, // Whatever prompt we want the cursor to be selecting when the screen appears, since we only have one, it will use that one
                elements = elements // The collection of cursor elements we wish to have in this menu
             };
```

After building the cursor menu, we shall now build our screen properly.
```c#
IScreen screen = new BoxedScreen()
{

   Title = "Hello World!", // Title is the text that is displayed in the box on top of the screen
   elements =
   [
      new TextElement()
      {
         Text = "Hope you're having such a lovely day!"
      },
      new TextElement() // This text element is here to give space between the text and the user prompt
      {
         Text = " "
      },
      cursorMenu
   ]
};
```

There, now our screen is properly built! Now we need to use it in an application! 
For the simplicity of this example, we shall use ``InteractiveTerminalApplication`` as the base class for our application

```c#
internal class ExampleApplication : InteractiveTerminalApplication
{
  // ...
}
```

Once derived, it will ask us to implement the ``Initialization`` method which is where we prepare our application to display the correct screens. This is where we shall insert the screen and cursor menu logic.
```c#
public override void Initialization()
{
    CursorElement[] elements = new CursorElement[1]; // Since we will only have one user prompt to interact
    elements[0] = new CursorElement()
    {
        Name = "I absolutely am!", // Text that will be highlighted when selected
        Action = () => UnityEngine.Object.Destroy(InteractiveTerminalManager.Instance) // The action that happens when the user confirms the prompt
    };
    CursorMenu cursorMenu = new CursorMenu()
    {
        cursorIndex = 0, // Whatever prompt we want the cursor to be selecting when the screen appears, since we only have one, it will use that one
        elements = elements // The collection of cursor elements we wish to have in this menu
    };
    IScreen screen = new BoxedScreen()
    {

        Title = "Hello World!", // Title is the text that is displayed in the box on top of the screen
       elements =
       [
          new TextElement()
          {
             Text = "Hope you're having such a lovely day!"
          },
          new TextElement() // This text element is here to give space between the text and the user prompt
          {
             Text = " "
          },
          cursorMenu
       ]
    };
    currentCursorMenu = cursorMenu; // To tell the application which cursor menu it should start using
    currentScreen = screen; // To tell the application which screen to display
}
```
After creating our application, we will just need to register it to the API with the specified keyword for the application to appear.
```c#
InteractiveTerminalManager.RegisterApplication<ExampleApplication>("hello", caseSensitive: true); // If we wanted to accept cases like "HELLO" as input for the application prompt, caseSensitive would have to be false.
```
And after booting up the plugin with this application class and registration of said class, we will be able to access the application by typing "hello" in the terminal which will show the following result:
![image](https://github.com/user-attachments/assets/5ebc297a-28d4-4e86-a3cf-ea20bfd310e7)

Hope this example helped understand better the basics of the applications provided to you to create your own. :)