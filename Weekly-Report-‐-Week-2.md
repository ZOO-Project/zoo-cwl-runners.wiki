## Week 2 - Report (9th June - 15th June)

## What did I get done this week?
* Before Mentor’s Feedback:

  * All three CWL runners (zoo-wes-runner, zoo-calrissian-runner, zoo-argowf-runner) were directly copied into a monolithic integration repository (zoo-cwl-runners) for easier development and testing.
  * A mock ZooStub and a reusable abstract class BaseZooRunner were created to allow shared logic and local testing without needing the full ZOO back-end.
  * Initial functional integration for ZooWESRunner was completed and tested.
* After Mentor’s Feedback:

  * Completely restructured the repository layout to align with the ZOO-Project architecture [1][2][3]
  * Unified Python environment created (zoo-project-env) with compatible dependencies for all runners.
  * Updated all imports and paths so each runner can now be invoked externally through a single-entry-point design.

## What do I plan on doing next week?
* Integrate and test runners via main_runner.py entry point.
* Build and run mock/test workflows for each runner in the unified setup.
* Begin writing proper test suites for zoo-wes-runner (currently missing) and validate through pytest.

## Am I blocked on anything?

* No

## Links: 

* [1] - [zoo-clarissian-runner](https://github.com/Aryankhare1225/zoo-calrissian-runner)
* [2] - [zoo-argowf-runner](https://github.com/Aryankhare1225/zoo-argowf-runner)
* [3] - [zoo-wes-runner](https://github.com/Aryankhare1225/zoo-wes-runner)
