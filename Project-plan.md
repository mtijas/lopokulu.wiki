# Introduction

## 1.1 Introduction

The project aims to create a web application for vehicle fuel usage monitoring.

## 1.2 Project Scope and Outcome

This web application would include few components: refuel data input, fuel usage reports and REST API. These components might not get fully completed in the course time frame.

Project outcome:

*   Production-ready website for fuel usage tracking with modular design allowing future development of different modules possibly importing, exporting, showing or modifying underlying data.
    
*   Speed! Inputting fillup/refuel data should be as fast as possible with low-end devices (down to Nokia 8110 4G).
    
*   Ability to use external database for fuel consumption data.
    
*   Installation instructions for generic Debian-based web server.
    

## 1.3 Project Limitations

*   No need for automatic importing or exporting of data.
    
*   The website does not need to be tested on IE at all.
    
*   The reports and graphs does not need to work on text-based browsers or low-end mobile devices (mainly elinks and Nokia 8110 4G).
    

# Organization

## 2.1 Project Group

|     |     |
| --- | --- |
| **Name** | **Contact information** |
| Markus Ijäs | <redacted> |
| Markus Murto | <redacted> |
| Jani Lehtinen | <redacted> |

## 2.2 Customer Information

|     |     |
| --- | --- |
| **Name** | **Contact information** |
| <redacted> | <redacted> |

## 2.3 Reviewer Information

|     |     |
| --- | --- |
| **Name** | **Contact information** |
| <redacted> | <redacted> |

# Project Implementation Plan

## 3.1 Schedule

Project start date: 13.9.2021

_Project ended right before Christmas 2021._

## 3.2 Cost Estimate

The costs of this project are: The project group will use about 10 hours per week per member. Project group members are trainees which means the cost of 50 € per person per hour. The project will take 12 weeks which amounts to the total of 18 000 euros. This practically includes the cost of project management since each member of the group will act as a manager when needed.

## 3.3 Resource plan

|     |     |     |
| --- | --- | --- |
| Name | Hours/week | Notes |
| Markus Ijäs | 10  |     |
| Markus Murto | 10  |     |
| Jani Lehtinen | 10  |     |

## 3.4 Software and Hardware

### Development tools

*   Editors: Vim, Geany and VSCode (or the developer’s favourite editor)
    

### Hardware

*   Local development hardware is any existing computers developers may already have.
    
*   Testing/staging server: run in several local docker containers at developer’s computer
    
*   Production demo server: a Virtual Private Server (VPS) rented from OVH
    

### Programming languages

*   Backend: Python 3 with Django framework.
    
    *   Style guide: [https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)
        
*   Frontend: HTML 5, CSS 3 and JavaScript with possible React framework.
    

### Licensing

*   All the development tools are free software.
    

## 3.5 Outcome Delivery

The customer will be provided with a link to the Github repository containing the software and installation instructions. The produced programming code is licensed under the MIT license. Documentation and possible artwork is licensed under the CC0 license.

# Project management plan

## 4.1 Meetings and communication

### External meetings and communication

The course related material is returned to the ItsLearning web service as requested. The teacher of the course <redacted> will be invited to review progress at project’s Jira issue tracker service. The sprint planning meetings are conducted in the beginning of each sprint and in the end of each sprint the sprint results are presented in sprint review meeting.

### Internal meetings and communication

The project group communicates internally with Microsoft Teams. Jira is used for project management. The development progress is tracked using Jira with it’s sprint-wide Kanban board as well as project-wide Epics, Product backlog and sprint planning features. The project uses the Scrum development methodology with sprints lasting 2-3 weeks. The project group organizes daily scrum meetings once a week and retrospective in the end of each sprint.

Lean methodologies will be applied throughout the project by deciding which work is actually necessary and which can be left out at the time. The pair programming XP principle will also be utilized as necessary.

## 4.2 Documentation Storage and Code Repository

The project uses git for version control, and the git repository is hosted on Github [https://github.com/mtijas/lopokulu](https://github.com/mtijas/lopokulu).

All code is pushed to the repository at least at the end of each working day. Continuous Integration practices will be followed with the repository: all work will be done in a single branch called _development_ with new branches created only if absolutely necessary. That means we need to have solid unit tests and that the code committed to the repository must not break the product (i.e. fix the code before going to sleep).

All documents related to project management will be written in Confluence and linked to project’s Jira issue tracker. All design documents will be stored in the same git repository as the code itself.

## 4.3 Project Quality Goals

All code is peer reviewed once the code is merged from `development` branch to the `main`.

## 4.4 Project Risk Analysis

|     |     |     |     |     |
| --- | --- | --- | --- | --- |
| **ID** | **Risk** | **Risk consequence** | **How to avoid** | **Plan B** |
| 1   | The Django framework is unfamiliar to project members | Development slows down significantly | Learn Django from it’s manuals and documentation. Plan on using extra time to learn Django | Switch to an easier framework like Laravel. This requires changing development language from Python to PHP |
| 2   | The React framework is unfamiliar to project members | Development slows down significantly | Learn React from it’s manuals and documentation. Plan on using extra time to learn React | Develop a plain HTML+CSS frontend without using JavaScript and RESTful API’s |
| 3   | A member drops out | More work to remaining members | Communicating feelings between project members | Limit project scope accordingly |