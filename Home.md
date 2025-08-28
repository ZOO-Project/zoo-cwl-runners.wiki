# Migrating and updating the existing CWL runners

![ZOO-Project](https://github.com/dhruvmehtaaa/ZOO-Project/assets/64071840/e4fd1760-18b6-4524-8442-f9101f5d747d)

![GSoC](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ8F73S1GJBOzavG9zSAr4sHhK1yFsf2TZHmQ&s)
![OSGeo](https://www.osgeo.org/wp-content/themes/roots/assets/img/logo-osgeo.svg)

## Brief Description

The ZOO Project is an open-source implementation of the Open Geospatial Consortium's (OGC) Web Processing Service (WPS) standard. The WPS Interface standard sets standardised protocols for defining inputs and outputs (requests and responses, respectively) in geospatial processing services (for example, polygon overlay). It ensures uniformity in client requests for process execution and managing output.


## State of the Project Before GSoC

Before your project, the ZOO-Project CWL runners faced several challenges: Scattered Repositories:  Each runner (WES, Argo, Calrissian) had its own separate GitHub repository. No single entry point to access all runners in one place. Code Duplication:  Each runner had its way of handling input validation, execution, and logging. Common functionalities were repeated across different runners, making maintenance harder. Difficult to Add New Runners:  No clear documentation or template for creating a new runner. New developers had to analyze existing code instead of following a structured guide. No Centralized Testing:  Each runner had separate testing setups, leading to inconsistent quality. No automated way to test all runners in one place.

## Deliverables

Repository Organization & Single Entry Point: Propose and implement a centralized repository (zoo-cwl-runners), merging all runners into a structured format with shared common code. Generic & Reusable Code Implementation: Develop an abstract base class (base_runner.py) to standardize execution, validation, and logging; refactor existing runners (WES, Argo, Calrissian) to use the base class and follow a uniform structure. Documentation & Testing: Create detailed documentation on repository organization, runner integration, and the base class; implement a test suite with unit tests and automate testing using GitHub Actions (CI/CD).

## Detailed Proposal 

[Detailed Proposal Link (Google Drive)](https://drive.google.com/file/d/11Vlab5uULXc5wjvP1j2P_OJsp2sUdo51/view?usp=sharing)

## Participants

| Title | GitHub Handle | Name |
| ----- | ------------- | ---- |
| 1st Mentor | [@gfenoy](https://github.com/gfenoy) | Gérald Fenoy  |
| 2nd Mentor | [@cOsprey](https://github.com/cOsprey) | Chetan Mahajan |
| Student Developer | [@Aryankhare1225](https://github.com/Aryankhare1225) | Aryan Khare |