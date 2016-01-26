# Alive 1.3.2
Released **2015 January 26**

Changelog:

* Change: Include Alive version number in output window messages
* Fix: Alive uses random directory when starting up. This avoids bug when `explorer.exe` has locked the directory.
* Fix: Prevent `ArgumentException` when deleting all code within a file.
* Fix: Properly clear cache when running new project with Alive. Fixes [#79](https://github.com/CodeConnect/AliveFeedback/issues/79).
* Fix: Include all `.config` files in Alive's output directory.

[Download from Visual Studio gallery](https://visualstudiogallery.msdn.microsoft.com/4af8eb1a-c64f-4da8-9bf0-6835cf3e95c8)