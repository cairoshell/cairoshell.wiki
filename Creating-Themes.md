Cairo uses XAML resource dictionaries to provide flexible theming abilities. Any valid `.xaml` file located in Cairo's `Themes` directory can be used to override the default Cairo theme.

To fully take advantage of the flexibility of Cairo's theming system, you should become familiar with XAML, and the ability to define shared styles stored in a resource dictionary. [Get started by checking out Microsoft's documentation](https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/styling-and-templating). However, you can still create great themes with the basic instructions below.

## Getting started
First, create a new `.xaml` file in your Cairo themes directory (`%localappdata%\Cairo_Development_Team\Themes`). Paste the following template into the new XAML file:
```
<?xml version="1.0" encoding="utf-8"?>
<ResourceDictionary xmlns="http://schemas.microsoft.com/netfx/2009/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:system="clr-namespace:System;assembly=mscorlib">
    
    <!-- Set theme resources here -->

</ResourceDictionary>
```
In the above template, start defining resources for your theme immediately after `<!-- Set theme resources here -->`. Resources are objects such as colors, images, gradients, fonts, and shadows. Cairo will use the resources from your theme based on each resource's `Key`. The key is a unique identifier for each resource, and is how each interface property in Cairo knows which resource it should use. For example, the menu bar loads its background from the resource with the key `MenuBarBackground`.

In the below code example, the `MenuBarBackground` resource has been defined as a solid color red. Applying this theme to Cairo will result in a red menu bar.
```
<?xml version="1.0" encoding="utf-8"?>
<ResourceDictionary xmlns="http://schemas.microsoft.com/netfx/2009/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:system="clr-namespace:System;assembly=mscorlib">
    
    <!-- Set theme elements here -->
    <SolidColorBrush Color="Red" x:Key="MenuBarBackground" />

</ResourceDictionary>
```

More resources can be added in the same manner. As long as the resource has a valid `Key`, Cairo will attempt to use it instead of the default.

For example, this theme will also make the bottom taskbar green, change the font, and make certain text larger.
```
<?xml version="1.0" encoding="utf-8"?>
<ResourceDictionary xmlns="http://schemas.microsoft.com/netfx/2009/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:system="clr-namespace:System;assembly=mscorlib">
    
    <!-- Set theme elements here -->
    <SolidColorBrush Color="Red" x:Key="MenuBarBackground" />

    <SolidColorBrush Color="Green" x:Key="TaskbarBottomBackground" />

    <FontFamily x:Key="GlobalFontFamily">Calibri</FontFamily>
    <system:Double x:Key="LargeFontSize">16</system:Double>
    <system:Double x:Key="MediumFontSize">14</system:Double>

</ResourceDictionary>
```

## Example themes
The [included flat theme](https://github.com/cairoshell/cairoshell/blob/master/Cairo%20Desktop/Cairo%20Desktop/Themes/Flat.xaml) is a great example of a theme that includes many resources. Alternatively, the [included white theme](https://github.com/cairoshell/cairoshell/blob/master/Cairo%20Desktop/Cairo%20Desktop/Themes/White.xaml) is an example of a lighter theme, which inverts the colors of certain icons. If you'd like to see how the defaults of certain resources are defined, view [the default Cairo theme](https://github.com/cairoshell/cairoshell/blob/master/Cairo%20Desktop/Cairo%20Desktop/Themes/Cairo.xaml).

## List of resource keys
- DialogFontFamily
- GlobalFontFamily
- LargeTitleFontSize
- MediumTitleFontSize
- LargeFontSize
- MediumFontSize
- SmallFontSize
- EnableDarkMode
- MenuBarBackground
- MenuBackgroundGradient
- MenuItemHoverGradient
- MenuHeaderPressedGradient
- ProgramsMenuCategoryHoverBackground
- MenuHeaderForeground
- MenuItemForeground
- MenuTopBorderBrush
- MenuBorderBrush
- ProgramsMenuCategoryForeground
- MenuSeparator
- SysTrayExpanderColor
- MenuBarBorder
- MenuHeaderHoverBackground
- MenuShadow
- MenuHeaderShadow
- MenuBarBorderThickness
- NoItemsForeground
- SearchTitleText
- SearchResultText
- SearchResultSubtext
- SearchResultBackground0
- SearchResultBackground1
- SearchResultHover
- SearchTitleBackground
- SearchViewAllResultsBackground
- SearchViewAllResultsHoverBackground
- SearchViewAllResultsPressedBackground
- DesktopIconText
- StacksIconText
- DesktopHoverBackground
- DesktopHoverTopBorder
- DesktopHoverBottomBorder
- DesktopPressedBackground
- DesktopPressedTopBorder
- DesktopPressedBottomBorder
- DesktopNavToolbarBorder
- DesktopNavToolbarBackground
- DesktopNavToolbarShadow
- DesktopNavToolbarItemHoverEffect
- DesktopNavToolbarItemPressedEffect
- TaskbarBottomBackground
- TaskbarBottomBorder
- TaskbarTopBackground
- TaskbarTopBorder
- TaskGroupBorder
- TaskbarItemInactiveBackground
- TaskbarItemInactiveBorder
- TaskbarItemInactiveHoverBackground
- TaskbarItemInactiveHoverBorder
- TaskbarItemInactivePressedBackground
- TaskbarItemActiveBackground
- TaskbarItemActiveBorder
- TaskbarItemActiveHoverBackground
- TaskbarItemActivePressedBackground
- TaskbarItemFlashingBackground
- TaskbarItemFlashingBorder
- TaskbarItemFlashingDisabledBackground
- TaskbarItemFlashingHoverBackground
- TaskbarItemFlashingPressedBackground
- TaskbarFlashPulseCycle
- TaskbarProgressBarFill
- TaskThumbInactiveBackground
- TaskThumbHoverBackground
- TaskThumbCloseButtonForeground
- TaskThumbCloseButtonHoverBackground
- TaskThumbCloseButtonPressedBackground
- DialogWindowBackground
- DialogButtonNormalBackground
- DialogButtonNormalBorder
- DialogButtonNormalForeground
- DialogButtonHoverBackground
- DialogButtonHoverBorder
- DialogButtonHoverForeground
- DialogButtonPressedBackground
- DialogButtonPressedBorder
- DialogButtonPressedForeground
- DialogButtonDisabledBackground
- DialogButtonDisabledForeground
- DialogButtonDefaultBorder
- DialogWindowForeground
- DialogMessageForeground
- MenuIcon
- SearchIcon
- ActionCenterIcon
- VolumeIcon
- VolumeLowIcon
- VolumeOffIcon
- VolumeMuteIcon
- MenubarShadow
- NullIcon
- DateTimeIcon
- MenuBarWindowStyleBackground
- MenuBarWindowAllowsTransparency
- TaskBarWindowBackground
- TaskBarWindowAllowsTransparency

## What next?
If you have created a great theme you'd like to share, please open a pull request for the world to enjoy!