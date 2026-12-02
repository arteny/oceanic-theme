# Oceanic Theme for Visual Studio 2022 and 2026

[Download](https://marketplace.visualstudio.com/items?itemName=pritompurkayasta.oceanicplustheme)

The theme keeps its existing editor and legacy UI colors for Visual Studio 2022, and adds Visual Studio 2026 Fluent `Shell` and `ShellInternal` colors so modern tool windows and other shell surfaces use the Oceanic palette.

To build the VSIX, use Visual Studio with the Visual Studio SDK/Extensibility tools installed. The build compiles `Oceanic.VS2026.xml` with the VSIX Color Compiler and includes the resulting package definition in the extension.

![Screenshot 2022-06-09 233159](https://user-images.githubusercontent.com/12936435/172909172-eb7cb732-6daa-49d6-a3c8-ff1f426a8472.png)

## User Types and related code colors

Among the **User Types** classification, only the color for **Classes** (`#B5DF9F`) is explicitly set in the theme; the other User Types (interfaces, structs, enums, delegates, type parameters) use the Visual Studio default colors. Neighboring C# classification colors: Identifier / property name / enum member name — `#A2C2FB`, method name — `#CC9966`.

See the full color reference with swatches: [user-types-colors.html](user-types-colors.html) ([open rendered](https://htmlpreview.github.io/?https://github.com/arteny/oceanic-theme/blob/main/user-types-colors.html)).

Source: the actual `Oceanic.pkgdef` from the `main` branch.
