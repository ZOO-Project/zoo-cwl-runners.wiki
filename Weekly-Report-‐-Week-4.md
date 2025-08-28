## Week 4 - Report (23th June - 29th June)

## What did I get done this week?
* Calrissian Unit Test Added:
  *  Created `test_main_runner_calrissian.py` to test Calrissian runner [1] through `main_runner.py`[3].
  *  Used dummy CWL and config JSONs to simulate execution.
  * Encountered and logged `$graph` KeyError and missing `assets/rules.yaml`, which are known in the current version.
  * Despite exceptions, test passed and confirmed runner initialization.

* Argowf[2] Runner Debugged and Validated:
  *  Updated `runner.py` to correctly import and instantiate `Execution` class.
  *  Executed end-to-end simulation with dummy inputs via `main_runner.py`.
  *  Faced missing environment variable error (`ARGO_WF_TOKEN`), which is expected in real deployments.
  *  Confirmed successful runner invocation and initial stages of execution lifecycle.


## What do I plan on doing next week?

* Implement full unit test support for wes_runner by invoking it via main_runner.py using dummy CWL and configuration files.
* Create reusable DummyHandler and mock configurations to simulate WES execution logic without external dependencies.
* Refactor common utilities (zoostub.py, ZooConf, ZooInputs, etc.) into a centralized zoo-runner-common module for cleaner imports and testability.
* Update all runner imports to use zoo-runner-common, reducing code duplication and improving CI compatibility for future tests.

## Am I blocked on anything?

* No, I am not currently blocked on anything.

## Links: 

* [1] [zoo-calrissian-runner](https://github.com/Aryankhare1225/zoo-calrissian-runner)
* [2] [zoo-argowf-runner](https://github.com/Aryankhare1225/zoo-argowf-runner)
* [3] [main_runner.py](https://github.com/Aryankhare1225/zoo-cwl-runners/blob/main/main_runner.py)
