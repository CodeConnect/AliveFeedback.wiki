# Alive 1.0.1
Released **2015 October 28**

Changelog:

* Test Discovery: Finds all tests decorated with attributes that inherit from NUnit's `Test` or XUnit's `Fact`
* Adds support for test types that implement `Collection` but don't have constructors that take a `IClassFixture` parameter
* Handles InvalidOperationException when adding projects to the solution
* Fixes regression in running Universal Windows Apps
* Fixes an edge case when Alive stops when user is typing


[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)