# Test Plan

## Table of contents

- [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Intended Audience](#13-intended-audience)
  * [1.4 Document Terminology and Acronyms](#14-document-terminology-and-acronyms)
  * [1.5  References](#15--references)
  * [1.6 Document Structure](#16-document-structure)
- [2. Evaluation Mission and Test Motivation](#2-evaluation-mission-and-test-motivation)
  * [2.1 Background](#21-background)
  * [2.2 Evaluation Mission](#22-evaluation-mission)
  * [2.3 Test Motivators](#23-test-motivators)
- [3. Target Test Items](#3-target-test-items)
- [4. Outline of Planned Tests](#4-outline-of-planned-tests)
  * [4.1 Outline of Test Inclusions](#41-outline-of-test-inclusions)
  * [4.2 Outline of Other Candidates for Potential Inclusion](#42-outline-of-other-candidates-for-potential-inclusion)
  * [4.3 Outline of Test Exclusions](#43-outline-of-test-exclusions)
- [5. Test Approach](#5-test-approach)
  * [5.1 Initial Test-Idea Catalogs and Other Reference Sources](#51-initial-test-idea-catalogs-and-other-reference-sources)
  * [5.2 Testing Techniques and Types](#52-testing-techniques-and-types)
    + [5.2.1 Data and Database Integrity Testing](#521-data-and-database-integrity-testing)
    + [5.2.2 Functional Testing](#522-functional-testing)
    + [5.2.3 Business Cycle Testing](#523-business-cycle-testing)
    + [5.2.4 User Interface Testing](#524-user-interface-testing)
    + [5.2.5 Performance Profiling](#525-performance-profiling)
    + [5.2.6 Load Testing](#526-load-testing)
    + [5.2.7 Stress Testing](#527-stress-testing)
    + [5.2.8 Volume Testing](#528-volume-testing)
    + [5.2.9 Security and Access Control Testing](#529-security-and-access-control-testing)
    + [5.2.10 Failover and Recovery Testing](#5210-failover-and-recovery-testing)
    + [5.2.11 Configuration Testing](#5211-configuration-testing)
    + [5.2.12 Installation Testing](#5212-installation-testing)
- [6. Entry and Exit Criteria](#6-entry-and-exit-criteria)
  * [6.1 Test Plan](#61-test-plan)
    + [6.1.1 Test Plan Entry Criteria](#611-test-plan-entry-criteria)
    + [6.1.2 Test Plan Exit Criteria](#612-test-plan-exit-criteria)
    + [6.1.3 Suspension and Resumption Criteria](#613-suspension-and-resumption-criteria)
  * [6.2 Test Cycles](#62-test-cycles)
      - [6.2.1 Test Cycle Entry Criteria](#621-test-cycle-entry-criteria)
      - [6.2.2 Test Cycle Exit Criteria](#622-test-cycle-exit-criteria)
      - [6.2.3 Test Cycle Abnormal Termination](#623-test-cycle-abnormal-termination)
- [7. Deliverables](#7-deliverables)
- [7.1 Test Evaluation Summaries](#71-test-evaluation-summaries)
- [7.2 Reporting on Test Coverage](#72-reporting-on-test-coverage)
- [7.3 Perceived Quality Reports](#73-perceived-quality-reports)
- [7.4 Incident Logs and Change Requests](#74-incident-logs-and-change-requests)
- [7.5 Smoke Test Suite and Supporting Test Scripts](#75-smoke-test-suite-and-supporting-test-scripts)
- [7.6      Additional Work Products](#76------additional-work-products)
  * [7.6.1     Detailed Test Results](#761-----detailed-test-results)
  * [7.6.2     Additional Automated Functional Test Scripts](#762-----additional-automated-functional-test-scripts)
  * [7.6.3     Test Guidelines](#763-----test-guidelines)
  * [7.6.4     Traceability Matrices](#764-----traceability-matrices)
- [8. Testing Workflow](#8-testing-workflow)
- [9. Environmental Needs](#9-environmental-needs)
  * [9.1 Base System Hardware](#91-base-system-hardware)
  * [9.2 Base Software Elements in the Test Environment](#92-base-software-elements-in-the-test-environment)
  * [9.3 Productivity and Support Tools](#93-productivity-and-support-tools)
  * [9.4 Test Environment Configurations](#94-test-environment-configurations)
- [10. Responsibilities, Staffing, and Training Needs](#10-responsibilities--staffing--and-training-needs)
  * [10.1 People and Roles](#101-people-and-roles)
  * [10.2 Staffing and Training Needs](#102-staffing-and-training-needs)
- [11. Iteration Milestones](#11-iteration-milestones)
- [12. Risks, Dependencies, Assumptions, and Constraints](#12-risks--dependencies--assumptions--and-constraints)
- [13. Management Process and Procedures](#13-management-process-and-procedures)
- [14. Metrics](#13-metrics)

## 1. Introduction

### 1.1 Purpose

The purpose of the Iteration Test Plan is to gather all of the information necessary to plan and control the test effort for a given iteration. It describes the approach to testing the software.
This Test Plan for Vaultionizer supports the following objectives:

- Identifies the items that should be targeted by the tests.
- Identifies the motivation for and ideas behind the test areas to be covered.
- Outlines the testing approach that will be used.
- Identifies the required resources and provides an estimate of the test efforts.

### 1.2 Scope

The scope of this test plan comprises the unit testing of simple functionalities of our project as well as the stability of the system. This means mainly functional parts of the application are tested rather than performance oder usability driven ones. Moreover, mostly frontend related issues are addressed by this. 

### 1.3 Intended Audience

This document is intended for developers and product engineers. As unit tests mainly ensure the stability of a system's functionalities, developers and other specified people need to be informed about them.

### 1.4 Document Terminology and Acronyms

[This subsection provides the definitions of any terms, acronyms, and abbreviations required to properly interpret the Test Plan. Avoid listing items that are generally applicable to the project as a whole and that are already defined in the project's Glossary. Include a reference to the project's Glossary in the References section.]

| Abbr | Abbreviation                        |
|------|-------------------------------------|
| API  | Application Programmable Interface  |
| CI   | Continuous Integration              |
| CD   | Continuous Delivery/Deployment      |
| JSON | JavaScript Object Notation          |
| n/a  | not applicable                      |
| SRS  | Software Requirements Specification |
| tbd  | to be determined                    |
| UI   | User Interface                      |
| VC   | Version Control                     |
| TDD  | Test Driven Development             |

### 1.5  References

| Title                                                                   | Date       | Publishing organization   |
| ------------------------------------------------------------------------|:----------:| ------------------------- |
| [Blog](https://seproject9463912.wordpress.com)                          | Oct. 2021  | PiXS                 |
| [GitHub Organisation](https://github.com/se-pixs)                       | Oct. 2021  | PiXS                 |
| [UC1 Upload image](https://github.com/se-pixs/docs/wiki/Use-Case:-Upload-image) | Oct. 2021  | PiXS                 |
| [UC2 Download image](https://github.com/se-pixs/docs/wiki/Use-Case:-Download-image) | Oct. 2021  | PiXS                 |
| [UC3 IG split](https://github.com/se-pixs/docs/wiki/Use-Case:-Split-panorama-image-for-Instagram) | Oct. 2021  | PiXS                 |
| [UC4 Covert to format](https://github.com/se-pixs/docs/wiki/Use-Case:-Convert-to-from-jpeg) | Oct. 2021  | PiXS                 |
| [UC5 Low poly](https://github.com/se-pixs/docs/wiki/Use-Case:-Convert-to-low-polygon-art) | Oct. 2021  | PiXS                 |
| [UC6 Scale Image](https://github.com/se-pixs/docs/wiki/Use-Case:--Scale-Image)   | May 2022  | PiXS                 |
| [UC7 Compress Image](https://github.com/se-pixs/docs/wiki/Use-Case:-Compress-Image)        | May 2022  | PiXS                 |
| [UC8 Pixel art](https://github.com/se-pixs/docs/wiki/Use-Case:-Convert-to-pixel-art) | May 2022  | PiXS                 |
| [UC9 Resize image](https://github.com/se-pixs/docs/wiki/Use-Case:-Resize-Image) | May 2022  | PiXS                 |
| [UC10 Reverse](https://github.com/se-pixs/docs/wiki/Use-Case:-Reverse) | May 2022  | PiXS                 |
| [Test Plan](https://github.com/se-pixs/docs/wiki/Test-Plan)             | Apr. 2021  | PiXS                 |
| [SRS](https://github.com/se-pixs/docs/wiki/Software-Requirements-Specification)| Oct. 2021  | PiXS                 |
| [SAD](https://github.com/se-pixs/docs/wiki/Software-Architecture-Document)| Oct. 2021  | PiXS                 |


## 2. Evaluation Mission and Test Motivation

### 2.1 Background

Testing as a process is especially important for larger projects. With time, the codebase becomes more and more complex and the probability of bugs and issues increases. At this point, unit testing takes in a special role as it tests the minimal objects/units of a project. This is of importance for a system to ensure the stability of single components. This projects works with a rather dynamic architecture - therefore, testing the system holistically would not bring many benefits. For this it is more logical to use unit tests.

### 2.2 Evaluation Mission

The main mission of these tests in to check the stability of the system in general. This also includes finding minor and major bugs in certain components. Furthermore, by testing the software further requirements respectively specifications are met. 

### 2.3 Test Motivators

The motivation for testing this software comprises the idea of ensuring stability as well as diminishing bugs in the future. As testing enables developer to automatically check if the software still runs correctly, this process can be automated for improved efficiency.

## 3. Target Test Items

The listing below identifies those test items software, hardware, and supporting product elements that have been identified as targets for testing. This list represents what items will be tested.

- Frontend: User interface built with ReactJS
- Backend with Django

## 4. Outline of Planned Tests

### 4.1 Outline of Test Inclusions

[This section provides a high-level outline of the testing that will be performed. The outline in this section represents a high level overview of both the tests that will be performed and those that will not.]

[Example below:]

*Frontend: ReactJS*:

- UI testing of views/fragments
- Unit testing

*Backend: Django*:

- Unit testing
- Api testing

The tests themselves will not be tested and will not account into code coverage.

### 4.2 Outline of Other Candidates for Potential Inclusion

There is nothing to add.

### 4.3 Outline of Test Exclusions

Tests which are not taken into account:

- Performance tests
- Security tests
- Stress tests
- End-To-End tests

## 5. Test Approach

### 5.1 Initial Test-Idea Catalogs and Other Reference Sources

Optimally, Test-Driven Development (TDD) might be a clever approach for newly created test targets. Since most of our code is already written, we need to implement those tests afterwards. As test-driven development needs a precise way of planning for a certain project, we won't use this a an approach. In fact, we'll focus on writing tests after a specified component is implemented.

### 5.2 Testing Techniques and Types

#### 5.2.1 Unit testing

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    | Ensure that the implemented functions are working correctly.                  |
|Technique              | Unit tests   |
|Oracles                | Test coverage, console logs, test logs |
|Required Tools         | Jest, React Testing library, Github Actions                    |
|Success Criteria       | All tests passed. Further the specified code coverage is given    |
|Special Considerations | -                                                                 |

#### 5.2.2 Functional Testing

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    | Ensure that the implemented functions are working correctly.                  |
|Technique              | Unit tests   |
|Oracles                | Test coverage, console logs, test logs |
|Required Tools         | Jest, React Testing library, Github Actions                    |
|Success Criteria       | All tests passed. Further the specified code coverage is given    |
|Special Considerations | -                                                                 |

#### 5.2.3 API Testing

|                       | Description                                                         |
|-----------------------|---------------------------------------------------------------------|
|Technique Objective    | Ensure that the implemented backend actions are working correctly. |
|Technique              | API test   |
|Oracles                | console logs, test logs |
|Required Tools         | Postman                    |
|Success Criteria       | All tests passed.     |
|Special Considerations | needs to be done manually      |


## 6. Entry and Exit Criteria

### 6.1 Test Plan

#### 6.1.1 Test Plan Entry Criteria

The test suite will start running during deployment. To be more precise: if new changes are committed to a certain branch, the tests will start. 

#### 6.1.2 Test Plan Exit Criteria

The tests finish when every test within the test suite has passed.

#### 6.1.3 Suspension and Resumption Criteria

Tests are only allowed to be suspended if a feature (or the test) are currently under development. However, if the development of a feature is finished, then tests should be able to run. 

### 6.2 Test Cycles

##### 6.2.1 Test Cycle Entry Criteria

n/a

##### 6.2.2 Test Cycle Exit Criteria

n/a

##### 6.2.3 Test Cycle Abnormal Termination

After too many attempts of re-running a test, the test suite as such is terminated.

## 7. Deliverables

## 7.1 Test Evaluation Summaries

Summaries are created after each run of the test suite. As this is done during deployment, the summaries can be inspected afterwards. 

## 7.2 Reporting on Test Coverage

The test coverage can be inspected in the corresponding test summary. As such a test summary is generated each time the project is deployed, the test coverage can be inspected as well. The deployment and testing pipeline is expected to run at least once per week. It is very probable that this will happen even more often. 

## 7.3 Perceived Quality Reports

n/a

## 7.4 Incident Logs and Change Requests

Incidents and changes requests are logged and planned during the iterative process using SCRUM and a Kanban board. This ensures the ability of aligning fixes for these issues more efficiently. 

## 7.5 Smoke Test Suite and Supporting Test Scripts

n/a

## 7.6      Additional Work Products
n/a

### 7.6.1     Detailed Test Results
n/a

### 7.6.2     Additional Automated Functional Test Scripts
n/a

### 7.6.3     Test Guidelines
n/a

### 7.6.4     Traceability Matrices
n/a



## 8. Testing Workflow

This project's testing workflow comprises three steps:
1. manual unit testing
2. manual integration testing
3. automated unit testing

Step 1 and 2 are performed by the developer. The developer ensures the stability of the system by manually testing certain points and components of new features. However, as this is not as reliable as one might expect, further automated tests are provided and executed. This is done by step 3. Automated unit tests ensure our ability of checking the code coverage and further metrics. 

## 9. Environmental Needs

### 9.1 Base System Hardware
tbd 
[The specific elements of the test system may not be fully understood in early iterations, so expect this section to be completed over time. We recommend that the system simulates the production environment, scaling down the concurrent access and database size, if and where appropriate.]

The following table sets forth the system resources for the test effort presented in this Test Plan.

| Resource                                                                | Quantity | Name and Type |
|-------------------------------------------------------------------------|----------|---------------|
| Database Server                                                         |          |               |
| - Network or Subnet                                                     |          | TBD           |
| - Server Name                                                           |          | TBD           |
| - Database Name                                                         |          | TBD           |
| Client Test PCs                                                         |          |               |
| - Include special configuration requirements                            |          | TBD           |
| Test Repository                                                         |          |               |
| - Network or Subnet                                                     |          | TBD           |
| - Server Name                                                           |          | TBD           |
| Test Development PCs                                                    |          | TBD           |

### 9.2 Base Software Elements in the Test Environment

The following base software elements are required in the test environment for this Test Plan.
tbd
[These are examples!]

| Software Element Name |  Type and Other Notes                        |
|-----------------------|----------------------------------------------|
| Android Studio        | Test Runner / IDE                            |
| IntelliJ              | Test Runner / IDE                            |
| JUnit 4               | Unit testing library                         |
| Espresso              | UI testing library                           |
| Cucumber              | human readable test definitions              |

[These are examples!]

### 9.3 Productivity and Support Tools

The following tools will be employed to support the test process for this Test Plan.
tbd
| Tool Category or Type             | Tool Brand Name | Vendor or In-house | Version |
|-----------------------------------|-----------------|--------------------|---------|
| Test Management                   |                 |                    |         |
| Defect Tracking                   |                 |                    |         |
| ASQ Tool for functional testing   |                 |                    |         |
| ASQ Tool for performance testing  |                 |                    |         |
| Test Coverate Monitor or Profiler |                 |                    |         |
| Project Management                |                 |                    |         |
| DBMS tools                        |                 |                    |         |

### 9.4 Test Environment Configurations

The following Test Environment Configurations need to be provided and supported for this project.
tbd
| Configuration Name                | Description | Implemented in Physical Configuration |
|-----------------------------------|-------------|---------------------------------------|
| Average user configuration        |             |                                       |
| Minimal configuration supported   |             |                                       |
| Visually and mobility challenged  |             |                                       |
| International Double Byte OS      |             |                                       |
| Network installation (not client) |             |                                       |

## 10. Responsibilities, Staffing, and Training Needs

### 10.1 People and Roles

This table shows the staffing assumptions for the test effort.

| Human Resources                          |                                                                         |                                                                                                                                                                                                                                                                                   |
|------------------------------------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Role                                     | Minimum Resources Recommended (number of full-time roles allocated)     | Specific Responsbilities or Comments                                                                                                                                                                                                                                              |
| Test Manager                             |                                                                         | Provides management oversight. Responsibilities include: planning and logistics agree mission identify motivators acquire appropriate resources present management reporting advocate the interests of test evaluate effectiveness of test effort                                 |
| Test Analyst                             |                                                                         | Identifies and defines the specific tests to be conducted. Responsibilities include: identify test ideas define test details determine test results document change requests evaluate product quality                                                                             |
| Test Designer                            |                                                                         | Defines the technical approach to the implementation of the test effort. Responsibilities include: define test approace define test automation architecture verify test techniques define testability elements structure test implementation                                      |
| Tester                                   |                                                                         | Implements and executes the tests. Responsibilities include: implement tests and test suites execute test suites log results analyze and recover from test failures document incidents                                                                                            |
| Test System Administrator                |                                                                         | Ensurs test environment and assets are managed and maintained. Responsibilities include: administer test management system install and support access to, and recovery of, test environment configurations and test labs                                                          |
| Database Administrator, Database Manager |                                                                         | Ensures test data (database) environment and assets are managed andmaintained. Responsibilities include: support the administration of test data and test beds (database)                                                                                                         |
| Designer                                 |                                                                         | Identifies and defines the operations, attributes, and associations of the test classes. Responsibilities include: defines the test classes required to support testability requirements as defined by the test team                                                              |
| Implementer                              |                                                                         | Implements and unit tests the test classes and test packages. Responsibilities include: creates the test components required to support testability requirements as defined by the designer                                                                                       |

### 10.2 Staffing and Training Needs

This section outlines how to approach staffing and training the test roles for the project.

[The way to approach staffing and training will vary from project to project. If this section is part of a Master Test Plan, you should indicate at what points in the project lifecycle different skills and numbers of staff are needed. If this is an Iteration Test Plan, you should focus mainly on where and what training might occur during the Iteration. Give thought to your training needs, and plan to schedule this based on a Just-In-Time (JIT) approach—there is often a temptation to attend training too far in advance of its usage when the test team has apparent slack. Doing this introduces the risk of the training being forgotten by the time it's needed. Look for opportunities to combine the purchase of productivity tools with training on those tools, and arrange with the vendor to delay delivery of the training until just before you need it. If you have enough headcount, consider having training delivered in a customized manner for you, possibly at your own site. The test team often requires the support and skills of other team members not directly part of the test team. Make sure you arrange in your plan for appropriate availability of System Administrators, Database Administrators, and Developers who are required to enable the test effort.]

## 11. Iteration Milestones

We want to keep over 15% code coverage.

## 12. Risks, Dependencies, Assumptions, and Constraints

| Risk                                    | Mitigation Strategy                                           | Contingency (Risk is realized)                                                                              |
|-----------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Prerequisite Entry Criteria is not met. |  Tester  will define the prerequisites that must be met before Load Testing can start.  Customer  will endeavor to meet prerequisites indicated by  Tester .          | meet outstanding prerequisites consider Load Test Failure                                                   |
| Test data proves to be inadequate.      |  Customer  will ensure a full set of suitable and protected test data is available. br/  Tester  will indicate what is required and will verify suitability of test data. | redefine test data review Test Plan and modify Components (that is, scripts) consider Load Test Failure |
| Database requires a refresh.            |  System Administrator  will endeavor to ensure that the Database is regularly refreshed as required by the  Tester .                                                      | restore data and restart clear Database                                                                     |

## 13. Management Process and Procedures

n/a

## 14. Metrics

We’ve been working on refactoring our code with special focus on improving certains metrics. This involves two metrics:

- **Security**: 
Issues in this domain mark potential weaknesses for third parties. In this, we’ll make use of Security Hotspots and try to minimize them.
- **Complexity** (with focus on Cognitive Complexity): 
Describes how simple or complicated the control flow of the application is. Cognitive Complexity as such is a measure of how difficult the application is to understand.

The development of both metrics can be seen using the following links:
- [Security Hotspots](https://sonarcloud.io/project/activity?id=se-pixs_frontend&graph=custom&custom_metrics=security_hotspots)
- [Cognitive Complexity](https://sonarcloud.io/project/activity?id=se-pixs_frontend&graph=custom&custom_metrics=cognitive_complexity)

We decided to focus on these two kinds of metrics, as they are the main points for which our application needs improvement. Therefore, the code has been refactored in order to decrease these metrics. The initial state of the code before refactoring (the “before-code”) can be found [here](https://github.com/se-pixs/frontend/commit/cefdf62ff49416680bcd65d41a2271f7ad3ad2f7) and the “after-code” is depicted [here](https://github.com/se-pixs/frontend/commit/69b373714958952f6eaee989713c2f70fb1e3973). In general, changes in our application affected multiple files which is why we won’t show screenshots of these lines of code due to the code’s complexity. A comparison of these metrics can be seen in the following: 

| Metric | before | after |
|--------|--------|-------|
| Security Hotspots | 2 | 0 |
| Cognitive Complexity | 234 | 182 |

As depicted, we were able to diminish several security risks within our app as well as reduce the complexity of the code as such. Nevertheless, the PiXS team is aware of the fact that the cognitive complexity can still be reduced. 


