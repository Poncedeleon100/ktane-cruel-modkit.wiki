## [ComponentInfo](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/ComponentInfo.cs)
* Generates component info to be used in the main script and puzzle script
* Contains static fields that refer to the colors and strings used in the module
* Contains methods that allow for easy logging and methods for generating specific components

### Component Info
Information about each part of the module can be accessed through these variables.
* `Wires`: Using a jagged array, stores integers referring to the color of each wire. Each wire has two colors, which may be the same. The colors are always sorted alphabetically (which is the same as least to greatest based on the integers). Lower numbers or the first color alphabetically will always be in the first sub-array rather than the second one.
   * The first wire's colors are represented by `Wires[0][0]` and `Wires[1][0]`.
   * The colors the integers refer to can be found in the `WireColors` enum.
* `WireLED`: These integers refer to the array of wire LED materials, which is ordered the same way as the normal LED materials but repeated three times to include the star combinations.
   * The first wire LED's color can be determined by finding `WireLED[0] % 11`. The star can be determined by finding `WireLED[0] / 11` and taking the floor of that value. 0 = no star, 1 = black star, 2 = white star.
   * The colors the integers refer to can be found in the `MainColors` enum.
* `ButtonText`: Returns the exact label shown on the button. Remember that it can be completely blank, which would just return `""`.
   * The text for the button will come from the `ButtonList` array.
* `Button`: Returns the integer of the color used on the button.
   * The color the integer refers to can be found in the `MainColors` enum.
* `LED`: Similarly to `WireLED`, contains the colors used for the LEDs.
   * The color the integers refer to can be found in the `MainColors` enum.
* `Symbols`: Contains integers that refer to which symbols are used.
   * The symbol the integers refer to can be found in the `SymbolCharacters` array. Keep in mind that some of these symbols will not appear in the Unity log.
* `Alphabet`: Contains the exact string used on the button labels.
* `Piano`: Refers to the octave the piano will use. This value is used in the Puzzle class when pressing a piano key to select the correct audio clip to play.
   * The index of each piano key (0-11) can be found in the `PianoKeys` enum.
* `Arrows`: Contains integers that refer to which colors are used and the order they appear in.
   * The number the integer refers to can be found in the `ArrowColors` enum.
   * The index of each color within the `Arrows` array refers to the `ArrowDirections` enum.
      * For example, the color of the Up-Right arrow can be found by using `Arrows[(int)ArrowDirections.UpRight]`
   * The color values used for the lights can be found in the `ArrowLightColors` array.
* `BulbOpaque`: Bools that determine whether the bulb is opaque or not.
* `BulbOn`: Bools that determine whether the bulb starts on or not.
* `BulbOLeft`: This bool
* `BulbColors`: Integers that determine the colors of the bulbs.
   * Names of the colors can be found in the `BulbColorNames` enum.
   * The values used for the colors (to tint the material and for the lights) can be found in the `BulbColorValues` array.
* `Identity`: Integers that determine what appears on the identity card.
   * Index 0 refers to the face, the array used is `IdentityNames`.
   * Index 1 refers to the item, the array used is `IdentityItems`.
   * Index 2 refers to the location, the array used is `IdentityLocations`.
   * Index 3 refers to the rarity, the array used is `IdentityRarity`.
* `ResistorReversed`: Bools used to determine if the resistors have reversed reading order or not. True means it is reversed (right->left), otherwise it's normal (left->right).
* `ResistorColors`: Integers used to determine the colors used on the resistors.
   * The colors the integers refer to can be found in the `ResistorColorNames` enum.
   * Regardless of the value of `ResistorReversed`, the indices refer to the order on the module (left->right, top->bottom).
* `ResistorText`: Strings that store the resistor port letters. Like with `ResistorColors`, the indices refer to the order on the module (left->right, top->bottom).
* `TimerDisplay`: The number value displayed on the timer. This value should not exceed 5 digits. It will automatically have 0s prepended if it's not 5 digits.
* `WordDisplay`: The exact string displayed on the word display. The list of words can be found in the `WordList` array.
* `NumberDisplay`: The number value displayed on the number display. This value must be between 0-9.
* `Morse`: The string being transmitted on the Morse LED. This must be A-Z and 0-9.
* `MeterColor`: An integer that represents the color of the meter. The colors referred to can be found in the `MeterColors` enum.
* `MeterValue`: A double that represents the exact value of the meter. This value should be rounded according to what's used in ComponentInfo to prevent ambiguity.


### Static Fields
* Strings: Some of these are used directly in the module as text objects, while others are there for logging purposes only.
* Dictionary: Each dictionary has a specific purpose, which is explained using the summary tag within the code.
* Enums: Primarily for colors, though there is an enum for the piano keys and the arrow directions. They can make programming a module easier and also make the code more readable.
* Colors: These serve two purposes: one for the button text color so it's always visible regardless of button color, and also to store the light colors used in Arrows and Bulbs.


### Info Generation
There is a separate method present that generates the info for each component. Feel free to use these if all you want to do is regenerate something using the default method. If you want to customize how the info is generated, create a new method in the puzzle class you're creating.


### Logging
There are a handful of methods at the end intended to work with the example logging messages ([Template Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/TemplatePuzzle.cs)). They simplify logging the component info.

***

## [CruelModkitScript](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/CruelModkitScript.cs)

Main script, handles selection of components.

### Public Variables
These variables are referred to within the Puzzle class and submodule classes.
* `IsModuleSolved`: Checks if the module is already solved or not. Used to make buttons on the module do nothing when interacted with.
* `CheckValidComponents`: Verifies that the currently enabled set of components are correct. Used to validate interactions on the module.
* `IsAnimating`: Checks if the module is animating. This ONLY refers to the component reveal/hide animations; everything on the module should do nothing while these animations are playing.
* `IsSolving`: Checks if the module is being solved. This is used to prevent the active components from being changed during solving. `StartSolve` is used to set this to true.

### Setting Components
Like with `ComponentInfo`, there are separate methods for each component to handle setting them properly. They can be found in the `SetUpComponents` method. Each method will refer to the main `ComponentInfo` class, so be sure that's updated accordingly before calling.

### Regen Animations
There are several methods present to allow for certain components to be regenerated without looking weird, if the module calls for it. Each method will hide the specified component, call the corresponding component set method, and then show the component again.
* `RegenWires`
   * `ResetWires` - Sets all wires to have the uncut wire model and allows them to be interactable again. This is automatically called within `RegenWires`.
* `RegenButton`
* `RegenSymbols`
* `RegenAlphabet`
* `RegenArrows`
* `RegenBulbs`

### Solve/Strike and Logging Methods
* `SolveModule(string format, params object[] args)` - Solves the module, allows you to log alongside the solve, and starts the solving animations (also stops the Morse code LED).
* `Strike(string format, params object[] args)` - Same as above but for strikes instead. This is a wawa method.
* `Log(string format, params object[] args)` - Another wawa method. You don't need to include the module name and ID here, it will automatically be inserted.

***

## [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs)

Base class for every puzzle. Also serves as the default behavior for every component. Actual puzzles with solvable mechanics override individual button methods, and the rest are inherited (they do nothing in theory but in practice will usually strike if interacted with).

### Puzzle Fields
There are two readonly fields that hold some information about the module state.
* `WiresCut`: Used to keep track of which wires were cut. Add the corresponding int value of the wire that was cut to this list whenever a wire gets cut. Remember to clear this list if you make use of the `RegenWires()` method.
* `BulbScrewedIn`: Keeps track of the bulb states. For simplicity, it's a bool array that starts off as true. Negate the value when the bulb is interacted with AFTER starting the animation to ensure that the screw/unscrew animation will properly play. There are no clipping issues on the bulbs, so they can remain in the unscrewed state and the module can go through its solve animation safely

### Arrow Flash IEnumerators
These are present to make the arrow flashing consistent across modules.
* `HandleArrowFlashAll`: Flashes every arrow light. Doesn't seem very useful initially, but The Modkit uses it as a way to demonstrate that something on the module changed. For example, resetting your position in a maze.
* `HandleArrowFlash`: Flashes a single specified arrow light.
* `CurrentFlashingArrow`: Used to store either of the coroutines above, so they can be easily stopped and started at any point.

***

## [Template Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/TemplatePuzzle.cs)

A template for making a submodule script. Contains basic logging for every component/widget and every interaction method.