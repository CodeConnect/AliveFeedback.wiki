# Alive 0.6.4
Released **2015 October 7**

Changelog:
* Alive icon intelligently selects the best action to to run Alive instantly
 * If a method can be launched without setting any parameters, it is launched without showing the UI with the Launch button.
* Fixes compilation errors due to partial classes (found in `dotnet/roslyn-analyzers`).
* Fixes compilation errors due to test classes that are abstract and generic (found in `EntityFramework`).
* Adds support for MSTest for Windows 10 Universal Apps
* Adds support for methods with event handlers assigned with `+=` and `-=` operators
* Properly runs WPF projects in the AutoFilter
* Limits the number of characters in tooltips


[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)