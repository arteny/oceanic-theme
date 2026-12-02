# Oceanic Theme for Visual Studio 2022 and 2026

[Download](https://marketplace.visualstudio.com/items?itemName=pritompurkayasta.oceanicplustheme)

The theme keeps its existing editor and legacy UI colors for Visual Studio 2022, and adds Visual Studio 2026 Fluent `Shell` and `ShellInternal` colors so modern tool windows and other shell surfaces use the Oceanic palette.

To build the VSIX, use Visual Studio with the Visual Studio SDK/Extensibility tools installed. The build compiles `Oceanic.VS2026.xml` with the VSIX Color Compiler and includes the resulting package definition in the extension.

![Screenshot 2022-06-09 233159](https://user-images.githubusercontent.com/12936435/172909172-eb7cb732-6daa-49d6-a3c8-ff1f426a8472.png)

## User Types and related code colors

Among the **User Types** classification, only the color for **Classes** is explicitly defined in the theme (`Oceanic.pkgdef`). The other User Types are not overridden and use the Visual Studio default colors.

### Explicit User Types color

| Classification | Color | Hex | RGB |
| --- | --- | --- | --- |
| Classes (class name) | <img width="16" height="16" alt="#B5DF9F" src="https://placehold.co/16x16/B5DF9F/B5DF9F.png"> | `#B5DF9F` | 181, 223, 159 |

### Other explicitly set C# classification colors

These are neighboring classifications, not separate User Types overrides:

| Classification | Color | Hex | RGB |
| --- | --- | --- | --- |
| Identifier | <img width="16" height="16" alt="#A2C2FB" src="https://placehold.co/16x16/A2C2FB/A2C2FB.png"> | `#A2C2FB` | 162, 194, 251 |
| Property name | <img width="16" height="16" alt="#A2C2FB" src="https://placehold.co/16x16/A2C2FB/A2C2FB.png"> | `#A2C2FB` | 162, 194, 251 |
| Enum member name | <img width="16" height="16" alt="#A2C2FB" src="https://placehold.co/16x16/A2C2FB/A2C2FB.png"> | `#A2C2FB` | 162, 194, 251 |
| Method name | <img width="16" height="16" alt="#CC9966" src="https://placehold.co/16x16/CC9966/CC9966.png"> | `#CC9966` | 204, 153, 102 |

> **Interfaces, structs, enums, delegates and type parameters:** no separate colors are found in the theme; they use the Visual Studio default colors.

Source: the actual `Oceanic.pkgdef` from the `main` branch.
