## The Submodule Script

### The [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) Class
The first step when creating a submodule script is to inherit the [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) class. If you're not sure how to do this, make a copy of the [Template Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/TemplatePuzzle.cs) script and rename the script to be the name of your submodule. The name should be the full name of the submodule (including articles) written in pascal case. If there are any special symbols in the name, just ignore them.

### The Constructor
This part of the code will be ran immediately when the bomb is loaded.

At minimum, it should include a log that says "Solving [submodule name]." and logging for each component used in the submodule. For consistency (and LFA compatibility), use the logging from in the [Template Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/TemplatePuzzle.cs) script, making changes only when absolutely necessary.

For more complicated submodules, this part will also include anything necessary for initializing the puzzle. Be sure to include logging for those steps as well.

### The Actual Submodule ([Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) Class Interact Methods)
The actual solving process of the submodule is handled using a set of interaction methods within the [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) class. Since we're using inheritance, you only have to include the methods you'll actually use.

An example of one of the methods is shown below. It's copied exactly from the [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) class, except that it's an override method instead of a virtual method. Each of these methods work in very similar ways, so use the comments below to get a better understanding of what each part does. When implementing these methods into your submodule script, copy them exactly as they are from the [Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/Puzzle.cs) class and do NOT remove any part of the copied script unless absolutely necessary for consistency.

These are all included inside the [Template Puzzle](../../ktane-cruel-modkit/blob/master/Assets/ModScripts/TemplatePuzzle.cs) script.
```cs
public override void OnButtonPress()
{
    // Prevents the interaction from going through if the module is animating (component reveal/hide animations)
    // Note that when this method is called, the button animation is already being played in `CruelModkitScript`
    if (Module.IsAnimating())
        return;
    
    // Plays any associated audio and interaction punches
    Module.Shake(Module.Button.GetComponentInChildren<KMSelectable>(), 0.25f, Sound.BigButtonPress);

    // Prevents the interaction from going through if the module has been solved
    if (Module.IsModuleSolved())
        return;

    // Issues a strike if the active components are incorrect, otherwise `IsSolving` is set to true
    // Basically, once the defuser interacts with the module with correct components, the module is 
    // set to solving and the active components will not change, so we never need to check for valid components again.
    if (!Module.IsSolving())
    {
        if (!Module.CheckValidComponents())
        {
            Module.Strike("Strike! The button was pressed when the component selection was [{0}] instead of [{1}].", Module.GetEnabledComponents(), Module.GetTargetComponents());
            return;
        }

        Module.StartSolve();
    }

    // This is where the actual code for the submodule will go; aka validating that the input was correct in the context of the submodule
}
```
To test your submodule, you can use modsettings to force the specific components for your submodule every time. For Windows, you can find the modsettings in `/AppData/LocalLow/DefaultCompany/AssetBundle/Modsettings/cruelModkit-settings.txt`. You need to play the module in Unity at least once for this to appear.

### Implementing the Submodule
To make the submodule playable in-game, add it to the switch statement in the `AssignHandlers` method in [CruelModkitScript](../../blob/master/Assets/ModScripts/CruelModkitScript.cs). This is listed in ascending numerical order according to the binary to decimal conversion of the active components. The order can be found on the spreadsheet; simply find your submodule and then go up or down until you find another implemented module.


## The Submodule Manual
The manual for the submodule is created the same way as any other module's manual. Implementing it to go along with the rest of the submodule manuals is the important part here.

You can use the TEMPLATE.html file to create the manual. Feel free to create your own style classes for your submodule and add them to The Cruel Modkit.css, but make sure to name them using the following standard: `.submodule-name-class-name`.

Once the manual is complete, you need to add a reference to it in the main HTML manual (The Cruel Modkit.html). Add another two cells for your manual: one for the binary version of the active components, and another that links to your manual. Once again, this should be in the same order as the settings dictionary and switch statement from the previous section.

The manual also needs to be added to the main PDF manual (The Cruel Modkit PDF.html). Find the spot in the manual where your submodule's manual goes (the same order everywhere else—binary order) and paste all the content in that spot. Change the "flavour-text" part to "comment" so that the file has only one flavor text. Update the page numbers for your manual, the manuals that come after it, and the footer.

Now your submodule should be fully implemented for people to play!