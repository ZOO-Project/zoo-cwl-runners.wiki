## Week 10 - Report (04th Aug - 10th Aug)

## What did I get done this week?
###
1. **GitHub Actions CI for `zoo-cwl-runners`**


   * Added `.github/workflows/test.yml` workflow to run automated tests.
   * Configured workflow to execute `pytest` with a focus on unit-level validation.
   * Restricted test scope to exclude integration tests temporarily (`-m "not integration"` ) for faster feedback.

2. **Minimal Unit Tests**


   * Created basic smoke tests to validate the importability of `main_runner.py` and the repository structure.
   * Confirmed CI pipeline detects missing dependencies and incorrect Python paths for runner imports.
   * Identified `ModuleNotFoundError` for `zoo_calrissian_runner` and similar modules due to `sys.path` / packaging issues.

3. ### **Validation on Service Templates**

   * Verified that service template imports for `ExecutionHandler` and `ZooStub` work from `zoo-template-common` .
   * Checked that structural changes in templates are compatible with the CI environment.


## What do I plan on doing next week?
1. **Integration and Usability Enhancements**
    * Resolve Python path/import issues so all runners are discoverable without manual `sys.path` edits.
   * Dry-run at least one service template with ZOO-Project-DRU or a mocked execution pipeline.
2. **Package `zoo-template-common`**
   * Add `setup.py` / `pyproject.toml` for pip installation.
   * Include README and semantic versioning.
3. **Internal Validation**

   * Test logging consistency, inputs parsing, and STAC generation across runners and templates.
   * Conduct cross-runner and cross-template dry-run tests to confirm compatibility.


## Am I blocked on anything?

* No, I am not currently blocked on anything.

## Links: 

* [1][zoo-template-common](https://github.com/Aryankhare1225/zoo-template-common)
* [2][zoo-runner-common](https://github.com/Aryankhare1225/zoo-runner-common)