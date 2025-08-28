## Week 7 - Report (14th July - 20th July)

## What did I get done this week?
* Cloned and Analysed 4 Service Template Repositories:
  * zoo-service-template [1]
  * eoepca-proc-service-template [2]
  * eoepca-proc-service-template-wes [3]
  * zoo-argo-wf-proc-service-template [4]
* Centralised ExecutionHandler Class:
  * Moved duplicated logic from handler.py in each runner to a single shared ExecutionHandler interface in zoo-runner-common.
  * Created an abstract version using ABC (Abstract Base Class) with required method signatures.
  * All service templates now subclass ExecutionHandler and override their specific logic as needed.
* Centralised ZooStub Class:
  * Removed redundant fallback ZooStub definitions in all service templates.
  * Now imported directly from zoo-runner-common.zoostub.

## What do I plan on doing next week?
* Identify additional common classes and reusable logic across all service templates.
* Begin refactoring to centralise this logic in zoo-runner-common.
* Set up a GitHub Actions CI pipeline to run unit tests for all CWL runners.
* Ensure basic test coverage and integration checks are in place for CI to validate future changes.

## Am I blocked on anything?

* No, I am not blocked on anything.

## Links: 

* [1][zoo-service-template](https://github.com/Aryankhare1225/zoo-service-template)
* [2][eoepca-proc-service-template](https://github.com/Aryankhare1225/eoepca-proc-service-template)
* [3][eoepca-proc-service-template-wes](https://github.com/Aryankhare1225/eoepca-proc-service-template-wes)
* [4][zoo-argo-wf-proc-service-template](https://github.com/Aryankhare1225/zoo-argo-wf-proc-service-template)