#Alive 0.5 "Beta"
Released **2015 July 22**

Changelog:
* Allows passing any parameters to static methods
* Allows invocation of generic methods
* Fixes inconsistency in method tracking
* Fixes _BadImageFormatException_ when unit test project has compilation errors
* Fixes error running test case due to a casting exception
* Fixes _NullReferenceException_ when typing
* Fixes _Specified Visual is already a child of another Visual or the root of a CompositionTarget_ error
* Use VisualStudioWorkspace when it's available
 * Supports ASP.NET 5 (Full .Net Version)
 * Improved performance in Visual Studio 2015
 * Improved startup time in Visual Studio 2015
* New UI
 * New UI for the Alive icons
 * New UI for instrumentation of static methods
 * New UI for selection of test cases
 * New animations for the displayed results
 * New control for loops
* Keyboard navigation through the new UI
 * Alive accessible via key combo `Ctrl+[`, `Ctrl+[`
* Better exception handling of events
* Fixes _InvalidCastException_ when instrumenting a method with null conditional operator `?.`
* Updates used Roslyn libraries from version RC2 to version 1.0
 * Fixes PCL Bug: https://github.com/CodeConnect/AliveFeedback/issues/7

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)