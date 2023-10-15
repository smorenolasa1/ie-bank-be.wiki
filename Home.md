Welcome to the ie-bank wiki!

# Software Requirements Specification (SRS) for IE Bank Corp Application:

## Table of Contents:
1. Introduction
2. Project Overview
3. Constraints
4. General System Description
5. Functional Requirements
6. Interface Requirements
7. Non-Functional Requirements
8. Software Modelling
9. Software Quality Assurance (SQA) Requirements
10. Git Feature Workflow Strategy
11. Appendix A: Branch Protection Rules

**1. Introduction:**
The purpose of this document is to provide a comprehensive Software Requirements Specification (SRS) for the IE Bank Corp application. This document outlines the requirements for the entire project, including the front-end, back-end, and infrastructure components.
_Why the Software (Upgrade) is Being Developed:_
The software is being developed to enhance the IE Bank Corp's account management system, addressing business analysts' requirements and resolving existing technical debt. 

_Most Important Features and Capabilities:_
- Homepage: A user-friendly homepage accessible at the root URL, providing a more engaging starting point for users.
- Account Data Enhancement: Users can now input the "country" field when creating new bank accounts.
- Technical Debt Resolution: including documentation, unit and functional tests, the Git Feature workflow, Azure Application Insights integration for monitoring, and the deployment of a UAT environment.

_Objectives of the Software Project:_
The software project intends to achieve the following objectives:
- Feature Enhancement: Deliver new functionalities requested by business analysts to improve the bank account management system's capabilities.
- Technical Debt Reduction: Address technical debt, enhance software reliability, and maintainability through documentation and testing.
- UAT Environment Deployment: Set up a User Acceptance Testing (UAT) environment to rigorously test the software before it's released into production, ensuring high-quality and reliable software.

**2. Project Overview:**
The IE Bank Corp application is a web-based platform designed to provide users with a seamless banking experience. It consists of three main components: the front-end, back-end, and infrastructure.

**3. Constraints:**
Preferred Software Programming Language: The front-end uses Vue.js, and the back-end is developed in Python.
- Front-end and back-end are developed using Vue.js and Python, respectively.
Compatibility constraints: The application must work with Node v18.17.1, npm 9.6.7, and Python 3.8. We will also need: Git, Python, Flask, GitHub, PostgreSQL database and Azure Service Principal
- Infrastructure Deployment: The infrastructure is hosted on Azure cloud services, limiting the project's hosting options to the Azure environment.

**4. General System Description:**
The IE Bank Corp application offers a web-based interface that allows users to interact with their banking services. The system comprises the front-end, back-end, and cloud infrastructure components.
The system architecture follows a client-server model. The Vue.js framework is used for the front-end, Python for the back-end, and Azure cloud services for infrastructure. The application will be deployed in different environments, including development, testing, and production. GitHub Actions will be used for continuous integration and continuous deployment (CI/CD).

The FRONT-END is a web-based user interface that allows users to interact with the IE Bank application. It serves as the primary gateway for users to access and manage their accounts. It provides functions for displaying account information, adding a country field, and testing connections. It interfaces with the back-end for data retrieval and submission.
- - System:
The front-end system includes the following components:
User interface components developed with Vue.js.
Dependencies managed using npm.
- - System Architecture Design:
The front-end follows a client-server architecture.
The Vue.js framework is used to create a responsive and interactive user interface.
- - Release Strategy & Environments Design:
The front-end will be deployed to different environments, including development, testing, and production.
GitHub Actions will be used for continuous integration and continuous deployment (CI/CD).

The BACK-END system acts as the central component of the IE Bank application. It processes incoming requests, communicates with the database, and returns data to the front-end. It exposes APIs to the front-end for account operations and interacts with the database to manage account information.
- - System:
Development environment: Local development with SQLite
Production environment: Azure App Service with PostgreSQL
- - System Architecture Design: The back-end is designed using a microservices architecture, employing the Flask framework. It follows a RESTful API design for communication with the front-end.
- - Release Strategy & Environments Design:
Codebase is managed on GitHub.
Deployment environments include local development, UAT, and production.
Azure Application Insights is used for monitoring.

The INFRASTRUCTURE system is responsible for the deployment and management of the application environment. It manages the cloud resources required for hosting and running the front-end and back-end of the IE Bank application:
- - System Development environment: Local development using Azure CLI and Bicep. Production environment: Microsoft Azure cloud platform.
- - System Architecture Design Utilizes Azure resources to host the web app services and database. Uses Azure Bicep templates for infrastructure as code.
- - Release Strategy & Environments Design Codebase is managed on GitHub. Deployment environments include local development and Azure cloud for production. GitHub Actions are used for CI/CD.

To summarize, 
The interfaces between these components include HTTP-based communication from the front-end to the back-end for data retrieval and submission. The infrastructure component interfaces with Azure services and resources, providing the necessary environment for the front-end and back-end to operate effectively.

**5. Functional Requirements**
The application must provide the following functionality:
- Display a user-friendly homepage for customers.
- Allow customers to view their accounts, including account details and balances.
- Provide a test connection feature to display environment information.
- Implement necessary banking operations.
- Add country field when creating new account

The FRONT-END must provide the following functionality: Display a homepage when users access the root URL. Allow users to view accounts, including account name, account number, account balance, account currency, and country. Provide a test connection feature to display environment information from the back-end.

The BACK-END must provide the following functionality: Create and manage bank accounts with data fields, including name, currency, and country. Handle account operations. Provide a test connection feature for environment verification. Handle user authentication and authorization.

The INFRASTRUCTURE must provide the following functionality: Provision Azure resources for the front-end and back-end. Set up Azure App Service Plans for hosting web apps. Create Azure App Services for the front-end and back-end. Provision an Azure Database to store data. Configure environment variables for different deployment environments. Enable CI/CD for automatic deployment.

_Processing requirements:_
> Validity checks on inputs are carried out.

> Sequence of operations: Create, Read, Update, Delete (CRUD) operations on account data.

> Error handling for incorrect inputs and database issues.

> Responses to abnormal situations, such as displaying error messages.

> Degraded operations: The system should provide a basic interface even if the connection to the back-end is unavailable.

**6. Interface Requirements:**
The application must interact with the back-end via HTTP requests to retrieve and display account information. User interfaces must be responsive and user-friendly.

_User Interface (UI):_
> The primary interface for users to interact with the application. It provides a web-based front-end for creating and managing bank accounts.

> Interfaces with: Back-end API for data retrieval and updates.

_External Interfaces:_
> Back-End API (Application Programming Interface): The API interface that serves as a bridge between the front-end and back-end components. It handles user requests, data processing, and database interactions.

> Interfaces with: Front-end UI for user interaction & PostgreSQL Database for data storage and retrieval.

_PostgreSQL Database:_
> The database where account information is stored. 

> Interfaces with: Back-end API for data storage and retrieval.

_GitHub:_
> The source code repository and workflow automation platform used for version control and (CI/CD).

- The front-end will interact with the back-end via HTTP requests to retrieve and display account information.
- The back-end will expose a restful API for communication with the front-end & interface with the database to store and retrieve account information.
- The infrastructure will interface with Azure CLI and Azure Bicep for resource provisioning & utilize environment variables for configuring web app settings.


**7. Non-Functional Requirements**
- The front-end must load quickly and respond to user actions promptly. It must ensure secure communication with the back-end and protect sensitive user data. The application should be scalable to accommodate future growth. The front-end should have an intuitive and user-friendly design.
- - System Maintenance and Support:
Regular maintenance and updates will be required to keep the application secure and up to date.

- The back-end must ensure efficient API responses and minimal latency. It must implement secure data transmission and storage. It should also support a growing number of users and provide an intuitive API structure whilst maintaining high availability in the production environment.
- - System Maintenance and Support:
Regular updates for security and bug fixes.
Monitoring and issue resolution.
Environment-specific configurations for development, testing, and production.

- The infrastructure must ensure optimal resource allocation in Azure. Support horizontal and vertical scaling for web apps. Implement secure configurations and access controls. Ensure the availability of web apps and the database. Implement backup and recovery strategies for the database. Optimize for minimal latency and high throughput.

- - System Maintenance and Support:
Regular updates for resource scaling and optimization. 
Monitoring for resource performance and cost management. 
Environment-specific configurations for development and production.


**8. Software Modelling**
Use cases may include customer login, account management, and transactions.
Sequential models outline the flow of actions for each use case.
- Use Case and Sequential Model Use cases may include "View Accounts," "Test Connection," etc. Sequential models outline the flow of actions for each use case.

- Class Model State Management Class for managing the application state, including user date, session information, and global application variables. 
API Service Class: interacts with the back-end services via HTTP requests, fetching and sending data to and from the server. 

- Database Modelling User Data: may include username, email, user Id etc. Account Information: contains details such as account name, account number, balance, currency, and country. Local Cache: the front-end employs a local data cache to store temporary data or improve application performance.

_Summary:_ This use case allows users to access the homepage, which provides options to view accounts and test the connection to the backend system.

_Basic Flow:_
> 1. The use case begins when a user accesses the homepage.

> 2. The user is presented with options to view accounts or test the connection.

> 3. If the user selects "View Accounts," the system displays a page listing account details, including Account Name, Account Number, Account Balance, Account Currency, Country, and Account Status.

> 4. If the user chooses to "Test Connection," the system checks the connection to the backend.

_Alternative Flows:_
> Step 4: In the event of connection issues during the "Test Connection" process, the system handles the error and provides relevant feedback.

> Postconditions: Users can view account details and test the connection to the backend system.

_Business Rules:_
> The web application does not require a username and password for access.

> The account page displays account information, including Account Name, Account Number, Account Balance, Account Currency, Country, and Account Status.

**9. Software Quality Assurance (SQA) Requirements:**
Conducted thorough testing, including unit, integration, and user acceptance testing.
Implement automated testing tools and frameworks.

FRONT-END:
Conduct thorough testing to ensure the front-end functions as expected. Perform unit testing, integration testing, and user acceptance testing.
- Test Plan Unit Testing: to validate individual components of the application, ensuring they perform as expected, we can use: 
- - Integration Testing: to validate the interaction between various components within the front-end. 
- - User Acceptance Testing (UAT): evaluates the front-end application's functionality from an end-user perspective. 
- - Test cases: homepage display, view accounts functionality, test connection feature.

BACK-END:
Unit tests and functional tests for the backend code. Continuous integration using GitHub Actions. Azure Application Insights for monitoring.
- Test Plan:
- - Specify test cases for different aspects of the back-end, including API endpoints, database operations, and error handling.
- - Include unit testing and integration testing.
- - Define testing environments, including UAT and production.

INFRASTRUCTURE:
Automated deployment using GitHub Actions. GitHub Secrets for secure credential management. Azure Application Insights for monitoring infrastructure performance.
- Test Plan:
- - Define test cases for infrastructure provisioning. 
- - Verify Azure resource creation, web app deployment, and database setup. 
- - Test resource scaling and failover scenarios. 
- - Ensure environment-specific configurations are correctly applied.


Git Feature Workflow Strategy
The Git Feature workflow is adopted for code development and collaboration.
Branch protection rules are configured in the repository to ensure code quality and collaboration standards.
Git Feature Workflow

The Git Feature Workflow has been chosen to optimize our development processes, offering a structured framework for organizing work into feature branches. It prioritizes efficient code reviews and contributes to maintaining a stable and dependable codebase. This workflow places strong emphasis on code quality, teamwork, and effective release management.

In this workflow:
- Feature Branches: Feature branches are employed to isolate and develop new features or tasks independently.

- Pull Requests (PRs): Pull Requests are initiated to facilitate code review and merging of changes into the main codebase.

- Code Reviews: Code reviews are a critical component in upholding code quality and ensuring that the highest standards are maintained.

- Continuous Integration (CI): Continuous Integration tools are integrated to automate testing and deployment processes, enhancing efficiency and reliability.

- Release Management: The workflow incorporates systematic release preparation, guaranteeing a stable and dependable product for our customers.

This strategic approach not only streamlines our development lifecycle but also encourages effective collaboration within our development team. Ultimately, it enables us to deliver a robust and dependable Bank Account Management System that meets the evolving needs of our users.