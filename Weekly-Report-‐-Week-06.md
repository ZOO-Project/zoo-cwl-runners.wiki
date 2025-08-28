## Week 6 - Report (07th July - 13th July)

## What did I get done this week?

* Refactored common config logic (ZooConf, ZooInputs, ZooOutputs, CWLWorkflow, ResourceRequirement) into a single zoo_conf.py file in zoo_runner_common/:
  * Ensures no need for separate PYTHON PATH manipulation.
  * Enables code reuse across runners.
  * Prevents duplication in Calrissian, ArgoWF, and WES.
* Reorganised project structure:
  * Removed config/ subfolder inside zoo-runner-common.
  * Updated imports accordingly: from zoo_runner_common.zoo_conf import ZooConf, CWLWorkflow, ZooInputs, ZooOutputs
* Validated and successfully ran tests for the Calrissian runner[1] post-refactor.
* Cleaned up environment variable logic and made test files cleaner and more maintainable.
* Verified that main_runner.py correctly initialises and routes execution based on the runner name.
* Retained compatibility and correctness across all working tests.

## What do I plan on doing next week?
* Design foundation laid for future Week 7 work: refactor WES runner to adopt the shared config structure.
* This refactor significantly improves testability, modularity, and onboarding for new contributors.

## Am I blocked on anything?

* No, I am not currently blocked on anything.

##Links: 

* [1][Calrissian runner](https://github.com/Aryankhare1225/zoo-calrissian-runner)