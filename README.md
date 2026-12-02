# Oceanic Theme for Visual Studio 2022 and 2026

[Download](https://marketplace.visualstudio.com/items?itemName=pritompurkayasta.oceanicplustheme)

The theme keeps its existing editor and legacy UI colors for Visual Studio 2022, and adds Visual Studio 2026 Fluent `Shell` and `ShellInternal` colors so modern tool windows and other shell surfaces use the Oceanic palette.

To build the VSIX, use Visual Studio with the Visual Studio SDK/Extensibility tools installed. The build compiles `Oceanic.VS2026.xml` with the VSIX Color Compiler and includes the resulting package definition in the extension.

![Screenshot 2022-06-09 233159](https://user-images.githubusercontent.com/12936435/172909172-eb7cb732-6daa-49d6-a3c8-ff1f426a8472.png)

## User Types and related code colors

Among the **User Types** elements, the theme file explicitly sets only the color for Classes. The other types are not overridden and use the Visual Studio default colors.

### Explicit User Types color

| | | |
| :--- | :--- | :--- |
| <img width="52" height="52" alt="#B5DF9F" src="https://placehold.co/52x52/B5DF9F/B5DF9F.png"> | **Classes / class name**<br>`#B5DF9F` · RGB 181, 223, 159 | Current color after the latest theme change. |

### Other explicitly set C# classification colors

| | | |
| :--- | :--- | :--- |
| <img width="52" height="52" alt="#A2C2FB" src="https://placehold.co/52x52/A2C2FB/A2C2FB.png"> | **Identifier · property name · enum member name**<br>`#A2C2FB` · RGB 162, 194, 251 | Neighboring classifications; these are not separate User Types overrides. |
| <img width="52" height="52" alt="#CC9966" src="https://placehold.co/52x52/CC9966/CC9966.png"> | **method name**<br>`#CC9966` · RGB 204, 153, 102 | Color of method names in the current palette. |

> **Interfaces, structs, enums, delegates and type parameters:** no separate colors are found in the theme; the Visual Studio default colors apply.

Source: the actual `Oceanic.pkgdef` from the `main` branch.
