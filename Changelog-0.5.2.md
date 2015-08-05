#Alive 0.5.2
Released **2015 August 5**

Changelog:
* Separates test *discovery* from test *tracking*
 * Alive *discovers* and presents all test cases to the user
 * It isn't required to "discover" test cases to invoke them
 * "Discovery" is now called "Autofilter". It highlights relevant test cases in the list.
* Support for void expression bodied methods
* Fixes *Type arguments cannot be inferred from the usage* error when instrumenting code that returns an anonymous type defined in a lambda
* Fixes exception when build errors don't have a location
* Fixes Visual Studio crashing when instrumented method is removed
* Alive icon no longer disappears when method it attached to is removed
* Removes execution results when Alive stops due to errors
* Lazy evaluation in Alive icon
 * Correct handling when method's signature changes
 * There is no work done until the icon is clicked (previously, creating an icon did work on the method)
* Correct handling when removing multiple lines of code
 * Fixes *Specified argument was out of the range of valid values: position* error
 * Clears instrumentation results from removed lines
* Correctly updates mapping between test cases and methods
* Fixes exception when closing a document
* Fixes issues with Alive icon disappearing when adding new line
* Correctly use compilation options of each project
* Outputs full exception information to the Output Window
 * Improves an error message
* Fixes *There was an error in ProjectAdded event handler* error
* Fixes *ArgumentOutOfRangeException: span* error affecting VS 2013

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)