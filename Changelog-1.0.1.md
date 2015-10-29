# Alive 1.0.1
Released **2015 October 28**

Changelog:

* Test Discovery: Finds all tests decorated with attributes that inherit from NUnit's `Test` or XUnit's `Fact`
* Adds support for `[CollectionDefinition]` classes with `IClassFixture`s.
* Adds support for `[Collection]` on the base class of the current test class.
* Handles InvalidOperationException when adding projects to the solution
* Fixes regression in running Universal Windows Apps
* Fixes an edge case when Alive stops when user is typing


[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)