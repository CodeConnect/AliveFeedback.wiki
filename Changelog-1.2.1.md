# Alive 1.2.1
Released **2015 January 10**

Changelog:
* Performance: doesn't re-create the launch adornment when caret is placed in another method (it's costly and on UI thread)
* Partial test discovery
 * No longer discovers tests on solution load
 * Discovers all tests when user opens the launch control
 * Discovers tests in the document's project when launch adornment is placed
 * Highlights the launch adornment when a method is a test case
* Adds support for 2D arrays [(#62)](https://github.com/CodeConnect/AliveFeedback/issues/62)
* UX: Offers continuation as default action of the Alive button if Alive is active in another method
 * To stop, return to original method, or triple click (continue, update button, stop)
* Correctly works with `static async` methods
* Shows base class properties in drilldown
* Fix: Alive has syntax errors on a code with boolean negation and a string [(#64)](https://github.com/CodeConnect/AliveFeedback/issues/64)
* Fix: No longer stops Alive when user code throws an exception
* Fix: when Alive is running and user changes project's framework, Alive's UI behaves as if Alive was running, and launching Alive anyways results in exceptions
* Fixes "result adorner hasn't been registered" exception after closing a document with alive Active and stopping Alive elsewhere
* Recent feature fix: don't show value tooltip over the copy button
* Recent feature fix: shows static properties in drilldown

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)