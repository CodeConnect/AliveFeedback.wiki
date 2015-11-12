# Alive 1.0.3
Released **2015 November 11**

Changelog:

- Fixes [#56 - Alive button does not show when beginning of the function is not in a visible scope](https://github.com/CodeConnect/AliveFeedback/issues/56)
- Fixes [#57 - Match the tooltips on result view with the Dark theme](https://github.com/CodeConnect/AliveFeedback/issues/57)
 - Improves appearance of all other tooltips
- Improves performances of Alive.
 - Between ~0% and ~50% in the first run
 - Between ~25% and ~75% in subsequent runs
- Fixes [#52 - Improve the UX of the exception notification](https://github.com/CodeConnect/AliveFeedback/issues/52) Paints the error icon red to better indicate that something went wrong.
- Fixes regression: unable to run an XUnit\NUnit test case by providing custom parameters
- Correctly applies Filter in the test case selection
- Fixes: continuation is offered when a method didn't run successfully.