## Week 8 - Report (21th July - 27th July)

## What did I get done this week?

* Created zoo-template-common[1] repository to centralise shared classes like ExecutionHandler and CustomStacIO.
* Refactored all 4 service templates to import from zoo-template-common, removing duplicated logic.
* Allowed flexibility using kwargs to override common methods where needed.
* Cleaned up redundant handler.py files in runner repositories, completing their migration to zoo-runner-common.


## What do I plan on doing next week?

* Identify any remaining common patterns across service templates and move them into zoo-template-common.
* Finalise refactors and cleanup across all service template repos.
* Start writing clear documentation for contributing new runners and services using shared modules.
* Begin integrating README usage examples for better usability and onboarding.

## Am I blocked on anything?

* No, I am not blocked on anything.

## Links: 

* [1][zoo-template-common](https://github.com/Aryankhare1225/zoo-template-common)