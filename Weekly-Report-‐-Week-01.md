## Week 1 - Report (2nd June - 8th June)

## What did I get done this week?


* Cloned the following repositories locally:
   * zoo-calrissian-runner [1]
   * zoo-argowf-runner [2]
   * eoepca-zoo-wes-runner [3]

* Created a dedicated workspace directory with structured subfolders for each runner and common components.

* Set up three separate virtual environments:
   * env_calrissian
   * env_argowf
   * env_wes

* Installed all required dependencies and libraries in each environment, including:
   * pycalrissian
   * hera-workflows
   * pyyaml, attrs, cwl-utils, loguru, etc.

* Verified each environment individually to ensure that all modules and internal dependencies were working.

   * The system is now fully configured and ready for development work to begin in Week 2.


## What do I plan on doing next week?
* Begin modularisation of the CWL runners by replacing redundant ZooStub implementations with a shared version.
* Ensure each runner correctly imports and utilises the central ZooStub by running some tests.

## Am I blocked on anything?

* No

## Links: 

* [1][zoo-calrissian-runner](https://github.com/Aryankhare1225/zoo-calrissian-runner)
* [2][zoo-argowf-runner](https://github.com/Aryankhare1225/zoo-argowf-runner)
* [3][zoo-wes-runner](https://github.com/Aryankhare1225/zoo-wes-runner)