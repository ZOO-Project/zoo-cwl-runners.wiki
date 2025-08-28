## Community Bonding Period (8th May – 1st June)

* Created my OSGeo user profile and linked it on the Accepted Students wiki page.
* Joined relevant communication platforms (OSGeo Discourse, ZOO-Chat, mailing list, etc.).
* Engaged with my mentor and got clarity on deliverables and expectations.
* Set up the initial folder structure for organising all CWL runners under a unified **zoo-cwl-runners** repository.
* Explored the existing codebases of the ArgoWF, Calrissian, and WES runners along with the ZOO-Project's **ZooStub.py** to identify reusable components and common functionalities.
* Engaged in discussions with mentors to clarify the repository organisation strategy, review the use of abstract base classes, and finalise the approach for documenting new runner integration.

## Plans for the Coding Period
* Implement the restructuring of CWL runner repositories by introducing a centralized, modular design and a reusable **ZooStub**. The work will align with OGC API Process standards and promote extensibility for future runner additions.
* Focus Areas:
  * Set up a centralized structure under the ZOO-Project organization that references runner-specific codebases while providing a single entry point.
  * Analyze existing `ZooStub` implementations, consolidate common functionality, and create a shared, extensible version for use across all runners.
  * Design a generic `BaseRunner` class in Python to encapsulate shared behavior (execution, logging, validation), and refactor existing runners (WES, ArgoWF, Calrissian) to inherit from it.
  * Standardize the configuration and structure of service templates across runners to simplify deployment and onboarding of new runners.
  * Develop unit tests for each runner using the shared base and ZooStub, and set up GitHub Actions for continuous integration and validation of changes.
  * Create detailed developer documentation and a ready-to-use “New Runner Template” to ease future expansions.
*  Maintain weekly reports and continuously update the project wiki with technical details, design decisions, and implementation logs.

## Am I blocked on anything?
  * No, I am not currently blocked on anything.