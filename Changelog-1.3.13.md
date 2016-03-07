# Alive 1.3.13
Released **2016 March 7**

Changelog:

* UX: Shows tooltip for the main Alive icon. Decreases tooltip delay.
* UX: Double-clicking on any of Alive launch buttons acts as if user pressed "Launch" button in the launch window.
* UX: Continuing to a new method sets recent test case for this method.
* Fix: Alive now correctly finds all test cases from projects that use multiple test frameworks. Previously, Alive would use only one of XUnit, NUnit or MSTest.
* Fix: Handles additions of non-.csproj projects to solution in VS2013.
* Fix: NullReferenceException when initializing resource listener for projects.
* Fix: ArgumentException when dragging files between solution folders.
* Fix: Alive's compilation fails when code has COM objects with properties that take parameters.
* Fix: InvalidOperationException when cleaning up after solution has closed.

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)