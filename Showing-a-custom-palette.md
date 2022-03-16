The `ColourPicker` control contains a palette colour selector. The palettes included in this control can be edited by the user, but they cannot be modified through code; they are shared between all programs that use this library. The idea is to have some "global" palettes selected by the user, that are can be used in all programs.

If you do not want your program to use these global palettes, you can disable the palette selector (e.g. by setting the `IsPaletteVisible` property of the `ColorPicker` to `false`) and use the `PaletteControl` control instead. This control lets you specify a list of colours for the palette from code.

<p align="center">
    <img src="https://user-images.githubusercontent.com/32712606/158659490-61aa3877-d806-4650-9c08-50839c79f3a9.png" />
</p>

The `PaletteControl` has the following public properties:

* `ImmutableList<Color> Colors`: this property determines the colours displayed by the palette. Note that this is an _immutable_ list; therefore, you cannot directly add or remove elements to this list and you must instead assign a new list to the property. For example, the following will have no effect:

    ```diff
    -- paletteControl.Colors.Add(Colors.Black);
    ```
    
    You should instead use something like:

    ```diff
    ++ paletteControl.Colors = paletteControl.Colors.Add(Colors.Black);
    ```

* `ColorBlindnessModes ColorBlindnessMode`: this property sets the colour blindness simulation mode. The colours in the palette will be displayed to the user using the selected colour blindness simulation mode (but the actual `Colors` of the palette will not change).

* `bool CanAddRemove`: this property determines whether users can add or remove colours from the palette from the interface. Setting this to `false` is useful if you do not wish the users to change the palette, or if you want to provide your own controls to add and remove colours.

* `IColorPicker Owner`: this property should be assigned to a `ColorPicker` or `IColorPicker`, which will be used to determine the selected colour when the user clicks on the button to add a colour to the palette. You should either assign a value to this property, or set the `CanAddRemove` property to `false`; otherwise, when the user clicks on the button to add a colour, an exception will be thrown.

The control also defines three events:

* `ColorSelected` is invoked when the user clicks on a colour. The `ColorSelectedEventArgs` for this event can be used to obtain the colour that was selected.

* `ColorAdded` is invoked when the user adds a colour to the palette. The `ColorAddedRemovedEventArgs` for this event can be used to obtain the index of the new colour in the `Colors` of the `PaletteControl`, as well as the colour itself.

* `ColorRemoved` is invoked when the user removes a colour from the palette. The `ColorRemovedEventArgs` for this event can be used to obtain the index of the colour that was removed and the colour itself.

Note that, instead of the `ColorAdded` and `ColorRemoved` events, you can also subscribe to the `PropertyChanged` event, and watch for changes to the `ColorsProperty` (since this is an immutable list, any change in the list will trigger this event).

