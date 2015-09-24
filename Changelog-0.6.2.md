# Alive 0.6.2
Released **2015 September 23**

Changelog:
* Moves **Autofilter** out of process
 * Garbage collection no longer slows down Visual Studio
* Updates the GUI
 * Indicates whether test passed or failed (closes [#32](https://github.com/CodeConnect/AliveFeedback/issues/32))
 * When an exception is unhandled or a test case fails, displays the message in the UI
 * Allows switching test cases without need to stop Alive
 * Shows the test case name over the launch icon (closes [#39](https://github.com/CodeConnect/AliveFeedback/issues/39))
 * Fixes: Alive icon doesn't update correctly when new document window is opened
 * Removes extra mouse click when launching Alive (closes [#33](https://github.com/CodeConnect/AliveFeedback/issues/33))
* Prevents an exception in Alive when `ToString()` in user's code throws an exception
* Fixes "Unable to clear scratch space" exception (closes [#40](https://github.com/CodeConnect/AliveFeedback/issues/40))
* Correctly disposes of resources when closing document windows

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)