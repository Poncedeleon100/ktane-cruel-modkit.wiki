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


### Static Fields
* Strings: Some of these are used directly in the module as text objects, while others are there for logging purposes only.
* Dictionary: Each dictionary has a specific purpose, which is explained using the summary tag within the code.
* Enums: Primarily for colors, though there is an enum for the piano keys and the arrow directions. They can make programming a module easier and also make the code more readable.
* Colors: These serve two purposes: one for the button text color so it can always be read regardless of the color, and also to store the light colors used in Arrows and Bulbs

***

## `CruelModkitScript`

Main script, handles selection of components.

## `CruelModkitSettings`

Settings for the module (currently only contains the submodule to test).

## `ModConfig`

Handles reading and writing settings.

## `Puzzle`

Base class for every puzzle. Provides checks to determine if a given component is supposed to be included.