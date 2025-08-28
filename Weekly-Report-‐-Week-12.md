## Week 12 - Report (18th Aug - 24th Aug)

## What did I get done this week?
* Packaged Common Repositories
  * Added pyproject.toml and __init__.py to both zoo-runner-common and zoo-template-common.
  * Confirmed both install successfully in CI using pip install -e.
* Refactored main_runner.py
  * Changed to lazy imports so that unit tests can import the module without requiring all runners to be installed.
  * Added environment variable hooks for CI (ZOO_CWL_RUNNERS_DEPS) to simplify path handling.
* Unit Tests Green
  * Fixed test_repo_sanity.py to properly import main_runner and check for expected symbols.
  * Ensured unit job succeeds independently of runner installations.
* Integration Tests Green
  * CI job now checks out deps/ (Argo, WES, commons) and installs them.
  * Added smoke-level integration tests for Argo and WES.
  * Calrissian runner excluded in CI due to external pycalrissian packaging issues (documented as limitation).
* CI/CD Stabilized
  * Two-job GitHub Actions workflow finalized: unit and integration.
  * Both pass under Python 3.10.
  * Ready for adding status badge to README.


## What do I plan on doing next week?
* Working on final report submission for GSoC'25

## Am I blocked on anything?

* No, I am not blocked on naything.

## Links: 

* [1][zoo-cwl-runners](https://github.com/Aryankhare1225/zoo-cwl-runners)