# PiXS - Software Architecture Document

- [PiXS - Software Architecture Document](#pixs---software-architecture-document)
  - [1. Introduction](#1-introduction)
    - [1.1 Purpose](#11-purpose)
    - [1.2 Scope](#12-scope)
    - [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
    - [1.4 References](#14-references)
    - [1.5 Overview](#15-overview)
  - [2. Architectural Representation](#2-architectural-representation)
  - [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
  - [4. Use-Case View](#4-use-case-view)
    - [4.1 Use-Case Realizations](#41-use-case-realizations)
  - [5. Logical View](#5-logical-view)
    - [5.1 Overview](#51-overview)
    - [5.2 Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
        - [5.2.1 Command Design Pattern](#521-command-design-pattern)
  - [6. Process View](#6-process-view)
  - [7. Deployment View](#7-deployment-view)
  - [8. Implementation View](#8-implementation-view)
    - [8.1. Overview](#81-overview)
    - [8.2. Layers](#82-layers)
  - [9. Data View](#9-data-view)
  - [10. Size and Performance](#10-size-and-performance)
  - [11. Quality](#11-quality)

## 1. Introduction
### 1.1 Purpose
This document provides an overview of our software architecture. It depicts different aspects of the system with several architectural views. It is intended to capture and convey the significant architectural decisions that have been made for the system. 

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
| JSON        | Java Script Object Notation                     |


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
| [FLUX](https://github.com/facebook/flux) | 01.12.2021 | Facebook |
| [NextJS](https://nextjs.org/) | 01.12.2021 | Vercel |
| [React](https://reactjs.org/) | 01.12.2021 | Facebook |
| [Django](https://www.djangoproject.com/) | 01.12.2021 | Django Software Foundation |

### 1.5 Overview
This document contains the architectural representation, goals and constraints as well as the logical, deployment, implementation and data views.

## 2. Architectural Representation
This project uses the FLUX architecture for backend and frontend. FLUX is an architecture designed by Facebook for creating SPAs. In some ways, it is an extension to the MVC architecture pattern. 
As shown in the picture below, it consists of 4 different parts.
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
Our architecture is designed to be as dynamic as possible. For that reason, both the backend and frontend will be hosted separately from each other and all possible actions will be defined in a JSON format, which is further explained in section [9. Data View](#9-data-view).

The frontend where all the interaction with the user takes place, is developed with the JavaScript library NextJS and is also responsible for sending the actions selected by the user to our backend.

Our backend, which handles all the actions received from the frontend (including the image up-/ or download), is realized as a RESTful web service with the Python web framework django. It is also responsible for providing the frontend with the allowed actions and the according parameters to set by the user as well as other requirements f.e. image format etc. The images are only temporarily saved and identified. 

![Architecture overview](https://github.com/se-pixs/docs/blob/main/architecture/sad-basic-architecture.svg)

As already mentioned, the allowed actions are defined in a JSON format which includes all relevant parameters of the action for the frontend, e.g. name of the action, description, API route to call the action and the input parameters. 
When a user accesses our index page, the frontend first requests the action JSON from the backend and then displays all received actions dynamically, including each input parameter than can be tuned by the user (f.e. colorpicker, slider or valuefield). 

This gives us the ability to simply add another action by adding an action JSON or disable an action by removing it from the JSON configuration. We can also change the underlying Python implementation, e.g. for performance improvements of the action, without changing anything in the frontend. The JSON configuration also helps in the backend to validate the parameters sent with the action.

Because no permanent data is stored, no authentification is necessary.

Despite the fact that our application is intended mainly to be accessed through our own instance, it is of course possible for everyone to set up their own instance. For that, you only need to create a Python virtual environment or conda environment. After that, you need to install the dependencies defined in the requirements.txt in the backend and migrate/start the Django app. After that, you need to clone the frontend repo with all the required packages and start the NextJS app.

## 4. Use-Case View
Below, you can see our UCD.
![Use case diagram](https://raw.githubusercontent.com/se-pixs/docs/main/ucd/ucd-srs.drawio.svg)

### 4.1 Use-Case Realizations
Every use case is specified by a corresponding FLUX action in the backend. As the communication between the frontend and backend happens via JSON, these actions are also defined in the JSON format. For further information on how each use case is defined, please refer to our [SRS](https://github.com/se-pixs/docs/wiki/Software-Requirements-Specification).

## 5. Logical View
### 5.1 Overview
In general, our application consist of two main layers: backend and frontend. However, each is split into some sublayers. Although, the frontend is mainly focused on displaying data, it also handles the performed action of our FLUX architecture. The backend, on the other hand, takes care of the store and the webapp's dispatcher. The whole process is shown in the picture below:

![PiXS architecture](https://raw.githubusercontent.com/se-pixs/docs/main/architecture/architecture.svg)

The process starts with the user requesting data from our webapp. This initial request is handled by the dispatcher (1a) which indirectly updates the view (3) via the action store (2a). This updated view is then sent to the client (4). Later, when the user wants to manipulate an image, the process changes a bit. The initial request to the dispatcher is now replaced by a request directed by an action (1b). The flow of data is, therefore, one-directional. In the end, the user only interacts with the view component.

![PiXS architecture](https://raw.githubusercontent.com/se-pixs/docs/main/architecture/json-view-parsing.svg)

Due to the fact that we have several actions which can be performed to manipulate an image, we decided to automate this process. In general, each manipulation action needs some user input e.g. the file format in which an image should be exported or the intensity of a property. This so-called *configurations section* is generated automatically with data from the backend server - a FLUX action. As already mentioned, the action store sits in the backend and stores any data concerning the available FLUX actions. In the context of our webapp, these FLUX actions are single image manipulations. These actions are immutable JSON documents which are server to the frontend on request. First, a client makes a request for an action by choosing it from the webapp's sidebar. Then, several things happen in the backend which, finally, lead to the action store (1). The action store then sends the data for the requested action to the frontend. The frontend has a parser for this data (2). This parser then generates a view component from this action data by requesting several other view components (3a) and putting them all together (3b). This combined view is then sent to a parent view to insert these configuration view into the webapp's user interface (4). In the end, the view data is sent to the client which, then, can give some user input for an action. 

### 5.2 Architecturally Significant Design Packages
In this section, you can find our class diagrams for the backend. For obvious reasons, the complete frontend fulfills the controller tasks of the application. But the frontend is also responsible for creating action requests. 
In the backend, the action collection part and the image entity represent the store part of the FLUX application. The executor class is responsible for all tasks regarding the dispatcher.
Here you can find the class diagrams for the backend and frontend:

![backend](https://github.com/se-pixs/docs/blob/main/class-diagrams/class-diagram-Backend.drawio.svg)

![frontend](https://github.com/se-pixs/docs/blob/main/class-diagrams/class-diagram-frontend.drawio.svg)

#### 5.2.1 Command Design Pattern
tbd.
For refactoring purposes, the Command Design pattern has been implemented in the backend of the codebase. The Command design pattern is all about modularization. The intent of this design pattern is to encapsulate requests and, thereby, parametrize the behavior between frontend and backend. To be precise: it’ll be separating the method invoker (client) from the executor (server). In the end, this is achieved by using abstract classes and a kind of polymorphism. This way, the actions in the backend can be modularized. 

On the surface, this change can be witnessed by looking at the request: 
- old request: https://domain.com/execute/instagramPanoSplit
- new request: https://domain.com/execute

In the end, those patterns help to get a more clear overview of the codebase and to be able to extend it in an easier way. 
The following picture depicts the architectural view of this design pattern. 

![backend](https://github.com/se-pixs/docs/blob/main/class-diagrams/class-diagram-Backend.drawio.svg)

## 6. Process View

## 7. Deployment View
Although this project hasn't been deployed yet, there is a plan for its deployment. It can be seen in the following image:

![PiXS deployment](https://raw.githubusercontent.com/se-pixs/docs/main/architecture/deployment-view.svg)

The image shows that we want to deploy the application in several containers. This is because of its ease in handling each application. These containers will be publicly reachable through an Nginx endpoint. It will additionally serve as a reverse proxy. 

## 8. Implementation View
n/a

### 8.1. Overview
n/a

### 8.2. Layers
n/a

## 9. Data View
As already mentioned in [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints) no data is saved permanently. The uploaded images are saved by using the filesystem of the host and are only associated with the session ID.
However, the possible actions of a PiXS instance and their parameters are defined within multiple JSON files. These JSON files are stored and served to the frontend through the backend. 
Each action has its own distinct JSON file, describing the action and its parameters. Each action JSON contains at least a unique name, a display name, a description and a path used to request and execute the action. Furthermore, the action JSON contains a `parameters` object which includes arrays for all PiXS supported input types. These arrays can be empty if no input is required. The PiXS supported input types are also defined as JSON objects, containing at least one unique name regarding the other inputs of the action and a description. Each input object also contains a value object which defines e.g. the default value or the minimum and maximum of the input, depending on the input type. A simple example of an action JSON file is shown below:
```json
{
  "name": "exampleAction",
  "displayName": "example action",
  "description": "executes an example action",
  "path": "/execute/exampleAction",
  "parameters": {
    "valuefields": [{
        "name": "exampleInput",
        "description": "example Input for example action",
        "value": {
          "type": "integer",
          "default": "420"
        }
      }
    ],
    "colorpickers": [],
    "sliders": [],
  }
}
```
As a PiXS backend instance can be started in development or production mode, different actions can be included for each mode. The included actions are also defined in a JSON file. The JSON file includes a `title`, a `description` and the arrays `initAction`, `baseAction` and `customActions`. The `title` and `description` are self-explanatory, while the `initAction` defines the actions that are allowed even when the app is accessed with no previously existing session. The `baseAction` defines the actions which must exist in every PiXS instance and are only allowed when the app is accessed with a previously valid session. The `customAction` defines the actions which are allowed when the app is accessed with a previously existing valid session but which are optional to include. Only the actions that are included in one of the three arrays will be available to the user. An exemplary JSON file to include actions is shown below:
```json
{
  "title": "Example actions",
  "description": "Actions that can be performed on a example instance",
  "initActions": ["upload"],
  "baseActions": ["download"],
  "customActions": ["customAction1","customAction2","customAction3"]
}
```

## 10. Size and Performance
n/a

## 11. Quality
Currently, no information for this section can be provided here. Information will be added soon (second semester).