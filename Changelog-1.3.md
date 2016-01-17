# Alive 1.3
Released **2015 January 16**

Changelog:

* Feature: **Invocation of instance methods**
 * Alive builds the parent type if it has parameterless constructor, or constructor that takes parameters of types that can be built this way
* Persists the Autofilter information across sessions. 
 * The information is stored in `\.vs\<solution name>\alive`, which is a known location in `.gitignore`
* Handles **Resource** files
* UX: Improves performance when processing large arrays
* UX: doesn't process changes if user only typed or removed whitespace
* UX: Property drilldown gets a border
* UX: Property drilldown correctly animates only properties that changed
* Performance: Skip processing of non `.cs` files
* Fix: Property drilldown closes when changing a property
* Fixes Visual Studio crash when method's code was moved
* Fixes a rare *Sequence contains no elements* error when discovering test cases
* UX Regression fix: Continuation icon was different in its two locations
* Regression fix: Alive would turn off when user code had syntax errors
* Regression fix: Alive didn't work in constructors, destructors and operators

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)