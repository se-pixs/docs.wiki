# PiXS - Software Architecture Document

## 1. Introduction
### 1.1 Purpose
This document provides an overview of our software architecture. With several architectural views it depicts different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made for the system. 

### 1.2 Scope
This document describes the architecture of the PiXS project.


### 1.3 Definitions, Acronyms and Abbreviations
| Abbrevation | Explanation                                     |
| ----------- | ----------------------------------------------- |
| SRS         | Software Requirements Specification             |
| API         | Application Programming Interface               |
| MVC         | Model View Controller                           |
| FLUX        | extended MVC software architecture from Facebook|
| REST        | Representational State Transfer                 |
| UC          | Use Case                                        |
| n/a         | not applicable                                  |
| tbd         | to be determined                                |
| UCD         | Use Case Diagram                                |
| webapp      | Web Application                                 |
| SPA         | Single page application                         |


### 1.4 References
| Title | Date | Publishing organization |
| --------------- | --- | ------------------------------------ |
| [Blog](https://seproject9463912.wordpress.com/) | 01.12.2021 | PiXS |
| [GitHub](https://github.com/se-pixs) | 01.12.2021 | PiXS |
| [UC convert to/from jpeg](https://github.com/se-pixs/docs/wiki/Use-Case:-Convert-to-from-jpeg) | 01.12.2021 | PiXS |
| [UC convert to low poly](https://github.com/se-pixs/docs/wiki/Use-Case:-Convert-to-low-polygon-art) | 01.12.2021 | PiXS |
| [UC download image](https://github.com/se-pixs/docs/wiki/Use-Case:-Download-image) | 01.12.2021 | PiXS |
| [UC split landscape photo](https://github.com/se-pixs/docs/wiki/Use-Case:-Split-panorama-image-for-Instagram) | 01.12.2021 | PiXS |
| [UC upload image](https://github.com/se-pixs/docs/wiki/Use-Case:-Upload-image) | 01.12.2021 | PiXS |
| [FLUX](https://github.com/facebook/flux) | 01.12.2021 | PiXS |
| [NextJS](https://nextjs.org/) | 01.12.2021 | Vercel |
| [React](https://reactjs.org/) | 01.12.2021 | Facebook |
| [Django](https://www.djangoproject.com/) | 01.12.2021 | Django Software Foundation |

### 1.5 Overview
This document contains the architectural representation, goals and constraints as well as the logical, deployment, implementation and data views.

## 2. Architectural Representation
This project uses the FLUX architecture for backend and frontend. FLUX is an architecture designed by Facebook for creating SPAs. In some ways, it is an extension to the MVC architecture pattern. 
As shown in the picture below, it consist of 4 different parts.
1. **Action**:
An action is an object which contains all information necessary to do that action. In the context of our application, such an action could be uploading an image.

2. **Store**:
The store is FLUX's equivalent to MVC's model part. In simple words, it manages the application's state as well as the data which is used. Furthermore, it is responsible for handling data changes.

3. **Dispatcher**:
The dispatcher can be seen as the main controller in an application. It's responsible for broadcasting actions/events to all registered stores.

4. **View**:
The view is the visual part of an application - the user interface. In this project, this is done with the NextJS framework, which is based on ReactJS.

![Flux architecture](https://facebook.github.io/flux/img/overview/flux-simple-f8-diagram-with-client-action-1300w.png "FLUX architecture")

## 3. Architectural Goals and Constraints

## 4. Use-Case View
Below, you can see our UCD.
![Use case diagram](https://raw.githubusercontent.com/se-pixs/docs/main/ucd/ucd-srs.drawio.svg)

### 4.1 Use-Case Realizations
Every use case is specified by a corresponding FLUX action in the backend. As the communication between the frontend and backend happens via JSON, these actions are also defined in the JSON format. For further information of how each use case is defined, please refer to our [SRS](https://github.com/se-pixs/docs/wiki/Software-Requirements-Specification).

## 5. Logical View
### 5.1 Overview
In general, our application consist of two main layers: backend and frontend. However, each is split into some sublayers. Although, the frontend is mainly focussed on displaying data, it also handles the performed action of our FLUX architecture. The backend on the other side, takes care of the store and the webapp's dispatcher. The whole process is shown in the picture below:
![PiXS architecture](https://raw.githubusercontent.com/se-pixs/docs/main/architecture/architecture.svg)

The process starts with the user requesting data from our webapp. This initial request is handled by the dispatcher (1a) which indirectly updates the view (3) via the action store (2a). This updated view is then sent to the client (4). Later, when the user wants to manipulate an image, the process changes a bit. The initial request to the dispatcher is now replaced by a request directed by an action (1b). The flow of data is, therefore, one-directional. In the end, the user only interacts with the view component.

### 5.2 Architecturally Significant Design Packages
Text

## 6. Process View

## 7. Deployment View

## 8. Implementation View
### 8.1. Overview
Text

### 8.2. Layers
Text

## 9. Data View

## 10. Size and Performance

## 11. Quality