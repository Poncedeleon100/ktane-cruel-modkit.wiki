## `ComponentInfo`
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
* `Alphabet`: Contains the exact string used on the button labels. If the label has four characters then it automatically places a newline in the middle, so keep that in mind when accessing it.
* `Piano`: Refers to the octave the piano will use. This value is used in the Puzzle class when pressing a piano key to select the correct audio clip to play.
   * The index of each piano key (0-11) can be found in the `PianoKeys` enum.
* `Arrows`: Contains integers that refer to which colors are used and the order they appear in.
   * The number the integer refers to can be found in the `ArrowColors` enum.
   * The index of each color within the `Arrows` array refers to the `ArrowDirections` enum.
      * For example, the color of the Up-Right arrow can be found by using `Arrows[(int)ArrowDirections.UpRight]`
   * The color values used for the lights can be found in the `ArrowLightColors` array.
* `BulbInfo`: Bools that determine information about both bulbs. These are the exact same as the info from The Bulb module, just with another bulb added. This information is always accessible in the code itself if you're using Visual Studio.
   * Each index refers to the following info (It's weird so that this information can be iterated through if needed):
      * 0 = Is Bulb 1 opaque?
      * 1 = Is Bulb 2 opaque?
      * 2 = Does Bulb 1 start on?
      * 3 = Does Bulb 2 start on?
      * 4 = Is the O button on the left?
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
   * Regardless of the value of `ResistorReversed`, the indexes refer to the order on the module (left->right). The colors alternate in order between each resistor.
      * A formula can be used to determine the exact index of the resistor color you want:
      * `ResistorColors[ (zero-based index of the resistor) + (zero-based index of the strip * 2) ]`
         * The resistors are numbered 0-1 (top->down) and the strips are numbered 0-3 (left->right).
         * For example, the second color of the second resistor can be found by using `ResistorColors[2 + 2]`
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

***

## `CruelModkitScript`

Main script, handles selection of components.

## `CruelModkitSettings`

Settings for the module (currently only contains the submodule to test).

## `ModConfig`

Handles reading and writing settings.

## `Puzzle`

Base class for every puzzle. Provides checks to determine if a given component is supposed to be included.