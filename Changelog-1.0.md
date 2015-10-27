# Alive 1.0
Released **2015 October 27**

Changelog:

* Adds 30-day trial support
* Shows error message when hovering over the error icon
* Allows continuing of Alive execution in another method
* Supports `CollectionFixtures` (used by **Entity Framework**)
* UI: Improves Launch control
* Fixes results placed too far right on big screen (issue [#48](https://github.com/CodeConnect/AliveFeedback/issues/48))
* Stores and re-use recently used filter and test case
* Improves animation of `ResultAdornment`
* Filters out duplicate `MethodData` when building the lookup
* Fixes autofiltering on Entity Framework
* Creates test type with fully qualified name
* UI: enables test cases shows each method's parent type name in tooltip
* Ensures we're looking for `InlineData` when rewriting for `xUnit` test execution (used by **Entity Framework**)
* Fixes `XUnit.Abstractions` does not exist
* Fixes issue with incorrect current directory during Alive runtime


[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)