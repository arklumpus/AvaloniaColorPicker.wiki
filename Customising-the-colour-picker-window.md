In some cases, it might be useful to customise the colour picker window. For example, you may wish to change the layout of the window, or the text of the `OK` and `Cancel` buttons.

To do this, you can simply create a new window containing a `ColorPicker` control and any other control you may need; however, while you will be able to show this new window from your code, `ColorButton` controls will still use the default `ColorPickerWindow`.

The `IColorPickerWindow` interface and the `ColorButton<T>` control can be used to specify the window that will be open when the user clicks on a `ColorButton`. This means that you can reuse the `ColorButton` with your custom implementation of a colour picker dialog window.

## The `IColorPickerWindow` interface

The first step is creating a colour picker dialog window that implements the `IColorPickerWindow` interface. For example, you can create the interface of the window with XAML code:

```XAML
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:acp="clr-namespace:AvaloniaColorPicker;assembly=AvaloniaColorPicker"
        mc:Ignorable="d" d:DesignWidth="800" d:DesignHeight="450"
        x:Class="MyColourPicker.MyColourPickerWindow"
        SizeToContent="WidthAndHeight" Title="Colour picker">
  <Grid Margin="10">
    <Grid.RowDefinitions>
      <RowDefinition Height="1*" />
      <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <acp:ColorPicker Name="ColorPicker" />
    <Grid Grid.Row="1">
      <Grid.ColumnDefinitions>
        <ColumnDefinition Width="1*" />
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="1*" />
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="1*" />
      </Grid.ColumnDefinitions>
      <Button Grid.Column="1" Width="100" Name="OKButton" HorizontalContentAlignment="Center">OK</Button>
      <Button Grid.Column="3" Width="100" Name="CancelButton" HorizontalContentAlignment="Center">Cancel</Button>
    </Grid>
  </Grid>
</Window>
```

Then, in the associated C# code, you need to implement the `IColorPickerWindow` interface:

```CSharp
public partial class MyColorPickerWindow : Window, IColorPickerWindow
{
    // Currently selected colour.
    public Color Color
    {
        get => this.FindControl<ColorPicker>("ColorPicker").Color;
        set
        {
            this.FindControl<ColorPicker>("ColorPicker").Color = value;
        }
    }

    // Previously selected colour (or null if not applicable).
    public Color? PreviousColor
    {
        get => this.FindControl<ColorPicker>("ColorPicker").PreviousColor;
        set
        {
            this.FindControl<ColorPicker>("ColorPicker").PreviousColor = value;
        }
    }

    private bool Result = false;

    // Parameterless constructor - required by Avalonia
    public ColourPickerWindow()
    {
        this.InitializeComponent();

        this.FindControl<ColorPicker>("ColorPicker").FindControl<TextBox>("Hex_Box").Padding = new Thickness(5, 2, 5, 2);

        this.FindControl<Button>("OKButton").Click += (s, e) =>
        {
            this.Result = true;
            this.Close();
        };

        this.FindControl<Button>("CancelButton").Click += (s, e) =>
        {
            this.Result = false;
            this.Close();
        };
    }

    // Constructor required (but not enforced).
    public ColourPickerWindow(Color? previousColor) : this()
    {
        this.PreviousColor = previousColor;

        if (previousColor != null)
        {
            this.Color = previousColor.Value;
        }
    }

    // Show the window. This method should return null if the user clicked on the "Cancel" button, and the selected colour otherwise.
    public new async Task<Color?> ShowDialog(Window parent)
    {
        await base.ShowDialog(parent);

        if (this.Result)
        {
            return this.Color;
        }
        else
        {
            return null;
        }
    }

    private void InitializeComponent()
    {
        AvaloniaXamlLoader.Load(this);
    }
}
```

The `IColorPickerWindow` defines the `Color` and `PreviousColor` properties (in this example, they are just forwarded to the `ColorPicker` contained in the window), as well as the `ShowDialog` method, which should return `null` or a `Color` depending on whether the user clicked on `OK` or `Cancel`.

Furthermore, even though this cannot be enforced by the interface, a class implementing `IColorPickerWindow` should always have a public parameterless constructor, as well as a constructor accepting a single `Color?` parameter (this will be invoked by a `ColorButton<T>` to create and open the window).

## The `ColorButton<T>` control

Once you have a class implementing `IColorPickerWindow`, you can use a `ColorButton<T>` control to create a `ColorButton` that opens an instance of that class:

```CSharp
grid.Children.Add(new ColorButton<MyColorPickerWindow>())
```

When the user clicks on this button, your custom colour picker window will then be shown as needed.