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

[Detailed Proposal Link (Google Drive)](https://drive.google.com/file/d/13aONxjQD2nFr0WQTzqXSk7RzvdJJmtUi/view?usp=sharing)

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

# Community Bonding Report

* Created my OSGeo user profile and linked it on the Accepted Students wiki page.
* Joined relevant communication platforms (OSGeo Discourse, ZOO-Chat, mailing list, etc.).
* Engaged with my mentor and got clarity on deliverables and expectations.

### Week -0

TBD

### Week 1

TBD


## First Coding Period

### Week 1

TBD

### Week 2

TBD

### Week 3

TBD

### Week 4

TBD

### Week 5 

TBD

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