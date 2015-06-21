#Alive 0.2.3
Released **2015 June 22**

Changelog:
* Alive respects file changes done outside of Visual Studio (e.g. through source control)
* Adding and removing lines no longer misplaces the results
* Allows editing outside of the instrumented method, without stopping Alive
* Supports shorthand array initializers
* UI: Long variable names no longer get ellipsis
* UI: Correctly shows names of tests methods with underscores
* UI: Adds more space to the editor to display the results
* Fixes issue with cleaning up the crash report directory
* UI: Fixes a case where launch button doesn't show up
* Allows invocation of methods in generic classes
* Allows invocation of methods in nested classes
* Supports switch..case statements
* Displays correct result for unary expressions
* Uses app.config or web.config associated with an assembly
** Uses correct binding redirects for each assembly, allowing more methods to be invoked
** Gets access to connection strings
* Reduces footprint of scratch space