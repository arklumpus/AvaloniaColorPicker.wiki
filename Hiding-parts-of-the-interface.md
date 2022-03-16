In some cases, you may want to hide some controls from the colour picker interface. The `ColorPicker` and `ColorPickerWindow` provide a number of properties to do this.

The image below gives an overview of the controls that can be hidden and of the properties that determine their visibility.

<img src="https://raw.githubusercontent.com/arklumpus/AvaloniaColorPicker/main/parts.svg">

In summary:

* `IsPaletteVisible` determines the visibility of the palette selector.
* `IsColourBlindnessSelectorVisible` determines the visibility of the colour blindness mode selector.
* `IsHexVisible` determines the visibility of the hex value selector.
* `IsAlphaVisible` determines the visibility of the alpha selector and of the alpha slider.
* `IsCIELABVisible` determines the visibility of the `L*`, `a*` and `b*` text boxes.
* `IsHSBVisible` determines the visibility of the `H`, `S` and `B` text boxes.
* `IsRGBVisible` determines the visibility of the `R`, `G` and `B` text boxes.
* `IsColourSpacePreviewVisible` determines the visibility of the 3D colour space.
* `IsColourSpaceSelectorVisible` determines the visibility of the colour space selection drop down.

Furthermore, the following properties can be used to determine which colour spaces can be selected by the user (if the colour space selector is visible):

* `IsCIELABSelectable` determines whether the CIELAB colour space can be selected.
* `IsHSBSelectable` determines whether the HSB colour space can be selected.
* `IsRGBSelectable` determines whether the RGB colour space can be selected.

If you disable the HSB colour space, you may also want to change the colour space that is selected initially, by using the `ColorSpace` property.

If you are using the `ColorPicker` or `ColorPickerWindow` controls directly, you can simply set these properties on the control. If you are instead using the `ColourButton` control, you will have to create a class that inherits from `ColorPickerWindow` to set the value of these properties, and then use the generic version of the `ColorButton` control. For example:

``` CSharp
using Avalonia;
using Avalonia.Controls;
using Avalonia.Markup.Xaml;

namespace ColorButtonDemo
{
    public class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void InitializeComponent()
        {
            AvaloniaXamlLoader.Load(this);

            // Create the ColourButton that shows a MyColorPickerWindow.
            AvaloniaColorPicker.ColorButton<MyColorPickerWindow> button = new AvaloniaColorPicker.ColorButton<MyColorPickerWindow>();

            // Add the ColorButton to the interface.
            Grid.SetRow(button, 1);
            Grid.SetColumn(button, 1);
            this.FindControl<Grid>("MainGrid").Children.Add(button);
        }

        // Class that inherits from ColorPickerWindow and sets the value of some properties.
        private class MyColorPickerWindow : AvaloniaColorPicker.ColorPickerWindow
        {
            // Set the value of the properties.
            private void SetProperties()
            {
                // Hide the alpha selector.
                this.IsAlphaVisible = false;

                // Hide the CIELAB component elements.
                this.IsCIELABVisible = false;
            }

            // Make sure that both constructors call the SetProperties method.
            public MyColorPickerWindow() : base() => SetProperties();
            public MyColorPickerWindow(Avalonia.Media.Color? previousColour) : base(previousColour) => SetProperties();
        }
    }
}
```