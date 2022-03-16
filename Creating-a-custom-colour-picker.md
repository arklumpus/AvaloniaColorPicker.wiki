While it is possible to [hide parts of the colour picker interface](https://github.com/arklumpus/AvaloniaColorPicker/wiki/Hiding-parts-of-the-interface), this may not be sufficient to create a custom colour picker interface. For example, after hiding some of the controls, the interface may look ugly and misaligned.

To address this, the library provides a number of controls that can be mix-and-matched to build a custom colour picker interface. They can be tied together by the `CustomColorPicker` control, which takes care of performing any colour space conversion and ensuring consistency between the various controls.

The following image shows these controls as they appear in the default `ColorPicker` control:

![CustomColorPickerControls](https://user-images.githubusercontent.com/32712606/158662311-1bda8d62-292b-4aa9-b797-aa280f3b4b26.svg)

In summary:

* The `AControl` control contains a number spin box used to select the alpha component of the colour.
  
  This is reflected in the `A` property of this control, and any changes trigger the `AChanged` event.

* The `CIELABControls` control contains three number spin boxes used to select the colour using CIELAB (L*, a* and b*) coordinates.

  The selected colour can be accessed through the `L`, `a` and `b` properties of this control, and the `ColorChanged` event is triggered when the colour changes.

* The `ColorBlindnessSelector` control contains a drop down box used to select the current colour blindness simulation mode.
  
  This can be accessed through the `ColorBlindnessMode` property; any changes trigger the `ColorBlindnessModeChanged` event.

* The `ColorCanvasControls` control contains three canvases: one is used to select the value of one component of the colour (the "selected component"), one is used to select the value of the other two components, and the final canvas is used to specify the alpha value of the colour.

  This control has a number of properties:
    * `R`, `G`, `B`, `H`, `S`, `V`, `L`, `a`, `b` and `A` determine the selected colour in the various coordinate systems, including the alpha value.
    * `ColorSpace` determines the current colour space.
    * `ColorComponent` determines the "selected component". This is relative to the current color space (e.g. `ColorComponents.Component2` can indicate the `G`, `S` or `a` components, depending on the colour space).
    * `IsAlphaVisible` determines whether the canvas to select the alpha value is visible or not (useful if you do not want the user to change the alpha value of the colour).

   It also has three events, `ColorUpdatedFromCanvas2D`, `ColorUpdatedFromCanvas1D` and `ColorUpdatedFromAlphaCanvas`, which are triggered when the user changes the colour, depending on which control was used to select the new colour.

* The `ColorComponentSelector` control contains three toggle buttons to select the current colour component.

  The selected component can be accessed through the `ColorComponent` property, and the `ColorSpace` property can be used to set the current color space (which will be reflected in the text of the colour buttons). The `ColorComponentChanged` event is fired when the selected colour component is changed.

* The `PreviousColorPreview` control contains a colour preview, including a contrasting colour, a darker shade of the selected colour, and a lighter shade of the same colour.

  The colour displayed by this control can be accessed through the `PreviousColor` property. The `ColorBlindnessMode` property determines the colour blindness simulation mode used to display the colour. The `ColorSelected` event is fired when the user clicks on one of the colours in the preview.

* The `CurrentColorPreview` is very similar to a `PreviousColorPreview`; the difference is that the colour is accessed through the `CurrentColor` property, and that the user cannot click on the central (main) colour.

* There is also a generic `ColorPreview` control, whose color can be accessed through the `Color` property. The constructor for this class can be used to determine whether the user can select the central (main) colour or not.

* The `ColorSpacePreview` control provides a preview of the current colour space and the position of the selected colour.

  The selected colour is determined by the `R`, `G`, `B`, `H`, `S`, `V`, `L`, `a`, and `b` properties, while the current colour space is determined by the `ColorSpace` property and the colour component by the `ColorComponent` property. Note that this is a "passive" control, i.e., the user cannot change the colour by using this control.

* The `ColorSpaceSelector` contains a drop down box that can be used to select the current colour space.

  The selected colour space can be accessed through the `ColorSpace` property, and the `ColorSpaceChanged` event is fired when this changes.

* The `HexControl` control contains a text box that can be used to select the colour using its hexadecimal representation.

  The text of the text box can be accessed through the `Text` property, and the `TextChanged` event is fired when this changes.

* The `HSBControls` control contains three number spin boxes used to select the colour using HSB/HSV (hue, saturation, and brightness/value) coordinates.

  The selected colour can be accessed through the `H`, `S` and `B` properties of this control, and the `ColorChanged` event is triggered when the colour changes.

* The `RGBControls` control contains three number spin boxes used to select the colour using RGB (red, green and blue) coordinates.

  The selected colour can be accessed through the `R`, `G` and `B` properties of this control, and the `ColorChanged` event is triggered when the colour changes.

* The `OutsideRGBWarning` control contains a warning that is displayed when the colour selected through CIELAB coordinates falls outside of the sRGB colour space.

* The `PaletteSelector` controls contains an interface to view and modify the default global colour palettes. These can be changed by the user, but cannot be accessed through code. If you wish to manually manage the palettes, you can [use the `PaletteControl` control instead](https://github.com/arklumpus/AvaloniaColorPicker/wiki/Showing-a-custom-palette).

## Combining controls to create a custom interface

You can combine these controls to create a custom colour picker interface. To do this, arrange the controls as you see fit (e.g., inside a `Grid` or a `StackPanel`), and include everything within a `CustomColorPicker` control:

```XAML
<colorpicker:CustomColorPicker Margin="10" ColorSpace="RGB">
  <Grid HorizontalAlignment="Center">
    <Grid.ColumnDefinitions>
      <ColumnDefinition Width="Auto" />
      <ColumnDefinition Width="180" />
    </Grid.ColumnDefinitions>
      
    <colorpicker:ColorCanvasControls IsAlphaVisible="False" Margin="0,15,0,15" />
      
    <StackPanel Grid.Column="1" VerticalAlignment="Center" Margin="5,0,0,0">
      <colorpicker:ColorComponentSelector />
      <colorpicker:CurrentColorPreview Margin="0,10,0,0" />
      <colorpicker:RGBControls Margin="0,10,0,0" />
      <colorpicker:HexControl Margin="0,10,0,0" />
    </StackPanel>
      
  </Grid>
</colorpicker:CustomColorPicker>
```

<p align="center">
    <img src="https://user-images.githubusercontent.com/32712606/158679976-bc2b508c-758c-4f69-8d72-04afe883ff66.png" />
</p>

You can include as many or as few controls as you wish (even duplicated ones, if you need them for some fancy logic). You can then use the `CustomColorPicker`'s `Color` property to get or set the currently selected colour. The control will take care of updating all of its child controls, ensuring that they are in a consistent state.

The `CustomColorPicker` control also has the following additional properties:

* `PreviousColor`: determines the colour displayed by `PreviousColorPreview` control(s) contained within the `CustomColorPicker`, if any. If this is set to `null`, these controls will have their `IsVisible` property set to `false`.
* `ColorSpace`: determines the currently selected colour space for all child controls where this is relevant.

As an alternative, you can also include only the control elements in the XAML code, and then manually create the `CustomColorPicker` control from code. In this case, you can provide the child controls as parameters to the `CustomColorPicker` constructor, so that they will be acquired by the `CustomColorPicker` and updated as necessary.

## Creating custom controls

If you want to obtain an even finer degree of customisation, you can create your own implementations of the controls to change the properties of the colour. This allows you e.g. to reuse some of the more complex elements of the interface (e.g., the `ColorCanvasControls` or the `ColorSpacePreview`), while reworking other controls to match the look-and-feel of your application.

To allow this, each control element of the colour picker has a corresponding interface (e.g., `AControl` implements `IAControl`, `ColorComponentSelector` implements `IColorComponentSelector`, etc.). You can create classes that implement these interfaces, and use them in place of the provided controls to build your colour picker interface.

If the classes you create are Avalonia `Control`s (which will be the more common case), you can simply include them in the XAML code for your interface, within a parent `CustomColorPicker` control. Note that this is not necessary, though - you can create implementations of these interfaces that are not controls at all, and provide them as parameters to the `CustomColorPicker` constructor to initialise them.
