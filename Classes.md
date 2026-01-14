# Application
## ``TerminalApplication``
- Most basic application to insert on the terminal
- Basically a fancy window to appear in the terminal
- Doesn't allow player interaction, they can only exit out of it

## ``InteractiveTerminalApplication<T>``
- Basic application where the player can go through its listed options through their keybind configurations
- Selected option will appear with a different font and background compared to non-selected options
- The player can execute a prompt when pressing the respective keybind (enter by default) which executes the respective ``Action`` associated to that option
- T is the highest type of cursor element you wish to use for your application purposes (e.g ``CursorElement`` or ``CursorCounterElement``)

## ``PageApplication<T>``
- Application that allows moving through different screens (labelled pages) with same list of options.
- A page counter will appear at the bottom of the screen saying which screen they are currently located at.
- The player can change between screens through the respective keybinds ('a' and 'd' keys respectively)
  - Alternatively, if reached any boundary of the respective cursor menu, it will change to another screen whenever possible.
- T is the highest type of cursor element you wish to use for your application purposes (e.g ``CursorElement`` or ``CursorCounterElement``)

## ``InteractiveCounterApplication<T>``
- Application where each entry has a counter which you can increment or decrement through respective keybinds ('a' and 'd' keys respectively)
- Same functionalities as ``InteractiveTerminalApplication``
- T is the highest type of cursor counter element you wish to use for your application purposes (e.g ``CursorCounterElement`` or ``CursorOutputElement``)

## ``CounterPageApplication<T>``
- Application where each entry has a counter that you can increment or decrement and scroll through pages.
  - The control bindings on both pagination and manipulating counters are on separate key bindings.
- T is the highest type of cursor counter element you wish to use for your application purposes (e.g ``CursorCounterElement`` or ``CursorOutputElement``)

# Hierarchy
## ``TextHierarchyElement``
- Element where it shows a tree-like structure to show some relationship with its leafs to the root on the top.
### Attributes
  - ``Title``: Top text element shown at the root of the tree-like structure.
  - ``textElements`` : Elements shown below the root of the tree-like structure branching off.
  - ``IntersectionCharacter``: Character shown splitting of to a branch in the middle of the tree-like structure.
  - ``LastIntersectionCharacter``: Character shown splitting of to a branch at the end of the tree-like structure.
  - ``SpacingCharacter``: Character shown to increase the branch's length horizontally.
  - ``Spacing``: Amount of space (in characters) to be filled with ``SpacingCharacter`` before showing the text element of the branch.
  - ``VerticalSpacingCharacter``: Character shown to increase the tree-like structure vertically between branches.
  - ``VerticalSpacing``: Amount of space (in lines) to be filled with ``VerticalSpacingCharacter`` before splitting the tree to a branch.
## ``BaseCursorHierarchyElement``
- Element where it functions similarly to ``TextHierarchyElement`` but allows you select the root and its inner elements.
### Attributes
  - Same as ``TextHierarchyElement`` but ``textElements`` is replaced with a ``innerCursorMenu`` which is the cursorMenu you want to associate to the inner elements of the tree-like structure.
  - ``Selected``: Boolean used to hide or show the inner elements to the screen. It gets toggled when the root element is executed and moves the cursor to the inner elements.

# Cursor
## ``CursorElement``
- An entry in the screen in which the player can select to execute.
- #### Attributes
  - ``Name``: Name of the option displayed in the screen
  - ``Description``: Text to appear below the option displayed in the screen
  - ``Action``: Code to be executed when the player decides to submit this option
  - ``Active``: Boolean function which tells the element wether it's active or not
  - ``SelectInactive``: Boolean value which allows the element being selected even while inactive

## ``CursorCounterElement``
- Same functionalities as ``CursorElement`` but stores a counter.

## ``CursorMenu<T>``
- Manager of ``CursorElement`` to know which one is selected or not.
- #### Attributes
  - ``cursorCharacter``: What character to appear before the selected text
  - ``cursorIndex``: Current picked option displayed in the screen
  - ``elements``: List of options displayed in the screen
- T is the highest type of cursor counter element you wish to use for your application purposes (e.g ``CursorCounterElement`` or ``CursorOutputElement``)

# Page
## ``PageElement``
- An entry where the player can switch between its screens
- #### Attributes
  - ``pageIndex``: Current selected screen to display to the player
  - ``elements``: List of screens the player can switch between

## ``PageCursorElement<T>``
- An entry where the player can switch between its screens and they are interactable
- ### Attributes
  - ``cursorMenus``: List of managers of ``CursorElement<T>`` of the each screen
- T is the highest type of cursor counter element you wish to use for your application purposes (e.g ``CursorCounterElement`` or ``CursorOutputElement``)
 
# Screen
## ``BoxedScreen``
- Typical screen that shows:
  - A title on top left of the terminal
  - Surrounds the relevant text in a box-like manner to make it seem it's an application being open

## ``BoxedOutputScreen<K,V>``
- Same functionalities as ``BoxedScreen``
- Shows on the bottom right an output configured by the developer when creating the screen
- Stores ``Input`` which you select what will be the input that affects the output in the screen (whose type is specified in ``K``) and
then the ``Output`` which handles the logic of what to print based on the input you provided (whose type is specified in ``V``).
 
## ``IScreen``
- An interface to represent a screen

# Text
## ``ITextElement``
- An interface for all components displayed in the terminal (screen, options, etc.)
- ### Methods
  - ``GetText(int availableLength)``: method which returns a string to be displayed in the terminal
    - ``availableLength`` is how many character space you have left to fill a line

# ``InteractiveTerminalManager``
- Responsible to make applications to appear in the terminal when prompted to.
- Relevant methods:
  - ``RegisterApplication<T>(string command) where T : TerminalApplication, new()``: method where you register your own custom application (where you specify through T) to appear on provided text prompt when typed in the terminal
  - ``RegisterApplication<T>(string[] commands) where T : TerminalApplication, new()``: method where you register your own custom application (where you specify through T) to appear on provided text prompts when typed in the terminal
