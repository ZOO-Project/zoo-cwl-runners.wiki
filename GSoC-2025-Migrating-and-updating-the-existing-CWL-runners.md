Table of Contents
=================

   * [Proposal](#proposal)
      * [Brief Description](#brief-description)
      * [State of the Project Before GSoC](#state-of-the-project-before-gsoc)
      * [Deliverables](#deliverables)
      * [Detailed Proposal](#detailed-proposal)
   * [Participants](#participants)
   * [Timeline](#timeline)
      * [Community Bonding Period](#community-bonding-period)
         * [Week -1](#week--1)
         * [Week 0](#week-0)
      * [First Coding Period](#first-coding-period)
         * [Week 1](#week-1)
         * [Week 2](#week-2)
         * [Week 3](#week-3)
         * [Week 4](#week-4)
         * [Week 5](#week-5)
         * [Week 6](#week-6)
      * [Second Coding Period](#second-coding-period)
         * [Week 7](#week-7)
         * [Week 8](#week-8)
         * [Week 9](#week-9)
         * [Week 10](#week-10)
         * [Week 11](#week-11)
         * [Week 12](#week-12)
   * [Log of Pull Requests](#log-of-pull-requests)
   * [Final Report](#final-report)

# Proposal

## Brief Description

The ZOO Project is an open-source implementation of the Open Geospatial Consortium's (OGC) Web Processing Service (WPS) standard.
The WPS Interface standard sets standardised protocols for defining inputs and outputs (requests and responses, respectively) in geospatial processing services (for example, polygon overlay). It ensures uniformity in client requests for process execution and managing output.


## State of the Project Before GSoC

Before your project, the ZOO-Project CWL runners faced several challenges:
Scattered Repositories:  Each runner (WES, Argo, Calrissian) had its own separate GitHub repository. No single entry point to access all runners in one place.
Code Duplication:  Each runner had its way of handling input validation, execution, and logging. Common functionalities were repeated across different runners, making maintenance harder.
Difficult to Add New Runners:  No clear documentation or template for creating a new runner. New developers had to analyze existing code instead of following a structured guide.
No Centralized Testing:  Each runner had separate testing setups, leading to inconsistent quality. No automated way to test all runners in one place.

## Deliverables

Repository Organization & Single Entry Point: Propose and implement a centralized repository (zoo-cwl-runners), merging all runners into a structured format with shared common code.
Generic & Reusable Code Implementation: Develop an abstract base class (base_runner.py) to standardize execution, validation, and logging; refactor existing runners (WES, Argo, Calrissian) to use the base class and follow a uniform structure.
Documentation & Testing: Create detailed documentation on repository organization, runner integration, and the base class; implement a test suite with unit tests and automate testing using GitHub Actions (CI/CD).

## Detailed Proposal 

[Detailed Proposal Link (Google Drive)](https://drive.google.com/file/d/11Vlab5uULXc5wjvP1j2P_OJsp2sUdo51/view?usp=sharing)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@gfenoy](https://github.com/gfenoy) | Gérald Fenoy  |
| 2nd Mentor | [@cOsprey](https://github.com/cOsprey) | Chetan Mahajan |
| Student Developer | [@Aryankhare1225](https://github.com/Aryankhare1225) | Aryan Khare |

# Timeline

## Community Bonding Period

* Introduce myself to the ZOO-Project mentor(s) and other community members
* Request writing access to the OSGeo wiki for editing all my project-related information.
* Created OSGeo wiki user page and forked ZOO-project repository to GitHub.
* Set up the development environment for the ZOO-project locally.
* Setup wiki page for tracking weekly progress of the project
* Added the links to the wiki page and the public repository in the OSGeo Accepted Students' wiki page.
* Participate in community discussions, meetings, or forums to engage with the project
* Created ZOO-Project wiki page on GitHub and updated the proposal in the zoo repository, where all my weekly reports will be uploaded for feedback and suggestions
* Study GSoC students guide and the OSGeo recommendations for students.

### Community Bonding Report

* Created my OSGeo user profile and linked it on the Accepted Students wiki page.
* Joined relevant communication platforms (OSGeo Discourse, ZOO-Chat, mailing list, etc.).
* Engaged with my mentor and got clarity on deliverables and expectations.
* Set up the initial folder structure for organising all CWL runners under a unified **zoo-cwl-runners** repository.
* Explored the existing codebases of the ArgoWF, Calrissian, and WES runners along with the ZOO-Project's **ZooStub.py** to identify reusable components and common functionalities.
* Engaged in discussions with mentors to clarify the repository organisation strategy, review the use of abstract base classes, and finalise the approach for documenting new runner integration.

### Plans for the Coding Period
 
* Implement the restructuring of CWL runner repositories by introducing a centralized, modular design and a reusable **ZooStub**. The work will align with OGC API Process standards and promote extensibility for future runner additions.
* Focus Areas:
  * Set up a centralized structure under the ZOO-Project organization that references runner-specific codebases while providing a single entry point.
  * Analyze existing `ZooStub` implementations, consolidate common functionality, and create a shared, extensible version for use across all runners.
  * Design a generic `BaseRunner` class in Python to encapsulate shared behavior (execution, logging, validation), and refactor existing runners (WES, ArgoWF, Calrissian) to inherit from it.
  * Standardize the configuration and structure of service templates across runners to simplify deployment and onboarding of new runners.
  * Develop unit tests for each runner using the shared base and ZooStub, and set up GitHub Actions for continuous integration and validation of changes.
  * Create detailed developer documentation and a ready-to-use “New Runner Template” to ease future expansions.
*  Maintain weekly reports and continuously update the project wiki with technical details, design decisions, and implementation logs.

### Am I blocked on anything?
 
* No, I am not currently blocked on anything.


## First Coding Period

### Week 1

* Week 1 - Report (June 2nd - June 8th)

### What did I get done this week?

* Cloned the following repositories locally:
   * zoo-calrissian-runner
   * zoo-argowf-runner
   * eoepca-zoo-wes-runner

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


### Week 2

* Week 2 - Report (June 9th - June 15th)

### What did I get done this week?

* Before Mentor’s Feedback: 
  * All three CWL runners (zoo-wes-runner, zoo-calrissian-runner, zoo-argowf-runner) were directly copied into a monolithic integration repository (zoo-cwl-runners) for easier development and testing.
  * A mock ZooStub and a reusable abstract class BaseZooRunner were created to allow shared logic and local testing without needing the full ZOO back-end.
  * Initial functional integration for ZooWESRunner was completed and tested.

* After Mentor’s Feedback: 
  * Completely restructured the repository layout to align with the ZOO-Project architecture
  * Unified Python environment created (zoo-project-env) with compatible dependencies for all runners.
  * Updated all imports and paths so each runner can now be invoked externally through a single-entry-point design.




### Week 3

* Week 3 - Report (June 16th - June 22th)

### What did I get done this week?

* Updated Runners to develop the Branch:

  * Synchronised both zoo-calrissian-runner[1] and zoo-argowf-runner[2] repositories to their latest develop branches to align with ongoing development and ensure compatibility with upcoming features and test assets.

* Implemented main_runner.py Entrypoint:

  * Created a unified runner controller script main_runner.py which dynamically selects and executes one of the three runners (calrissian, argowf, wes) based on command-line arguments.

  * This script ensures standardization across runners by following a common interface pattern with unified configuration and JSON input handling.

* Python Dependency Resolution:

  * Encountered dependency incompatibilities when using Python 3.13 with packages required by the develop branch (notably with schema_salad, cwl-utils, and pycalrissian).

  * Solution: Downgraded the environment to Python 3.10, which resolved multiple transitive dependency conflicts without requiring package source modifications.

* Unit Test for ArgoWF Runner Execution:

  * Implemented a test: test_main_runner_argowf.py[4] to verify whether main_runner.py[3] correctly initializes and runs the ZooArgoWorkflowsRunner with dummy CWL and configuration inputs.

  * The test uses subprocess.run() to simulate real execution and captures stdout to assert correct runner initialization.

  * Successfully passed after proper mocking of the execution handler and a minimal valid CWL structure.

### Week 4


### What did I get done this week?

* Calrissian Unit Test Added:
  *  Created `test_main_runner_calrissian.py` to test Calrissian runner through `main_runner.py`.
  *  Used dummy CWL and config JSONs to simulate execution.
  * Encountered and logged `$graph` KeyError and missing `assets/rules.yaml`, which are known in the current version.
  * Despite exceptions, test passed and confirmed runner initialization.

* Argowf Runner Debugged and Validated:
  *  Updated `runner.py` to correctly import and instantiate `Execution` class.
  *  Executed end-to-end simulation with dummy inputs via `main_runner.py`.
  *  Faced missing environment variable error (`ARGO_WF_TOKEN`), which is expected in real deployments.
  *  Confirmed successful runner invocation and initial stages of execution lifecycle.

### Week 5 

### What did I get done this week?

* ⁠Implemented and validated the test for ZooWESRunner[1]:
    * Created a test script using pytest that calls main_runner.py with dummy CWL, input, output, and configuration JSONs.
    * Ensured the correct runner initialisation message (Initialised Wes runner) was printed.
* ⁠Resolved multiple runtime errors:
    * Added missing methods: assert_parameters, get_processing_parameters, get_workflow_inputs.
    * Ensured WES runner could inherit behaviour from BaseRunner.
    * Fixed issues due to NoneType in httpx.BasicAuth initialisation.
* ⁠Verified ZooWESRunner test output:
    * Despite a simulated 404, the test flow and runner integration were confirmed to work.
    * Avoided mocking or full network interaction to keep tests lightweight.
* ⁠Analysed and documented structural differences between runners:
    * Noted that ZooConf, ZooInputs, ZooOutputs, and CWLWorkflow were used in Calrissian and ArgoWF but are missing in WES.
    * Decided to address unification in Week 6 to maintain modular structure.

### Week 6 

TBD

## Second Coding Period

### Week 7

TBD

### Week 8

TBD

### Week 9

TBD

### Week 10

TBD

### Week 11

TBD

### Week 12

TBD

# Log of Pull Requests

Link to all the Pull Requests made in GSoC ZOO-Project repository

| Pull Request | Description | Date | Status |
| ------------ | ----------- | ---- | ------ |
|   -  |    -    | -   |  -   |
 


# Final Report

TBD

**Potential Future Work:**

TBD

**Links:**

- **Pull Requests:**
  - **Final Pull Request:** TBD

  - **Intermediate pull requests:** TBD