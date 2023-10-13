Welcome to the ie-bank-be wiki!

# Software Requirements Specification (SRS) for IE Bank Corp Application:

## Table of Contents:
### Introduction
### Project Overview
### Constraints
### General System Description
### Functional Requirements
### Interface Requirements
### Non-Functional Requirements
### Software Modelling
### Software Quality Assurance (SQA) Requirements
### Git Feature Workflow Strategy
### Appendix A: Branch Protection Rules

**Introduction:**
The purpose of this document is to provide a comprehensive Software Requirements Specification (SRS) for the IE Bank Corp application. This document outlines the requirements for the entire project, including the front-end, back-end, and infrastructure components.

**Project Overview:**
The IE Bank Corp application is a web-based platform designed to provide users with a seamless banking experience. It consists of three main components: the front-end, back-end, and infrastructure.

**Constraints:**
The project must adhere to the following constraints:

- Front-end and back-end are developed using Vue.js and Python, respectively.
Compatibility constraints: The application must work with Node v18.17.1, npm 9.6.7, and Python 3.8.

- Infrastructure is deployed on Azure cloud services.

**General System Description:**
The IE Bank Corp application offers a web-based interface that allows users to interact with their banking services. The system comprises the front-end, back-end, and cloud infrastructure components.
The system architecture follows a client-server model. The Vue.js framework is used for the front-end, Python for the back-end, and Azure cloud services for infrastructure. The application will be deployed in different environments, including development, testing, and production. GitHub Actions will be used for continuous integration and continuous deployment (CI/CD).

The FRONT-END is a web-based user interface that allows users to interact with the IE Bank application. It serves as the primary gateway for users to access and manage their accounts:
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

The BACK-END system acts as the central component of the IE Bank application. It processes incoming requests, communicates with the database, and returns data to the front-end:
- - System:
Development environment: Local development with SQLite
Production environment: Azure App Service with PostgreSQL
- - System Architecture Design: The back-end is designed using a microservices architecture, employing the Flask framework. It follows a RESTful API design for communication with the front-end.
- - Release Strategy & Environments Design:
Codebase is managed on GitHub.
Deployment environments include local development, UAT, and production.
Azure Application Insights is used for monitoring.


The INFRASTRUCTURE system is responsible for provisioning and managing the cloud resources required for hosting and running the front-end and back-end of the IE Bank application:
- - System Development environment: Local development using Azure CLI and Bicep. Production environment: Microsoft Azure cloud platform.
- - System Architecture Design Utilizes Azure resources to host the web app services and database. Uses Azure Bicep templates for infrastructure as code.
- - Release Strategy & Environments Design Codebase is managed on GitHub. Deployment environments include local development and Azure cloud for production. GitHub Actions are used for CI/CD.

**Functional Requirements**
The application must provide the following functionality:
- Display a user-friendly homepage for customers.
- Allow customers to view their accounts, including account details and balances.
- Provide a test connection feature to display environment information.
- Implement necessary banking operations (e.g., deposits, withdrawals).

The FRONT-END must provide the following functionality: Display a homepage when users access the root URL. Allow users to view accounts, including account name, account number, account balance, account currency, and country. Provide a test connection feature to display environment information from the back-end.

The BACK-END must provide the following functionality: Create and manage bank accounts with data fields, including name, currency, and country. Handle account operations. Provide a test connection feature for environment verification. Handle user authentication and authorization.

The INFRASTRUCTURE must provide the following functionality: Provision Azure resources for the front-end and back-end. Set up Azure App Service Plans for hosting web apps. Create Azure App Services for the front-end and back-end. Provision an Azure Database to store data. Configure environment variables for different deployment environments. Enable CI/CD for automatic deployment.


**Interface Requirements:**
The application must interact with the back-end via HTTP requests to retrieve and display account information. User interfaces must be responsive and user-friendly.

- The front-end will interact with the back-end via HTTP requests to retrieve and display account information & user interfaces must be responsive and user-friendly.
- The back-end will expose a restful API for communication with the front-end & interface with the database to store and retrieve account information.
- The infrastructure will interface with Azure CLI and Azure Bicep for resource provisioning & utilize environment variables for configuring web app settings.


**Non-Functional Requirements**
Performance: The application must load quickly and respond promptly.
Security: Ensure secure communication and data protection.
Scalability: The application should be scalable to accommodate future growth.
Usability: The interface should be intuitive and user-friendly.
Maintainability: Regular maintenance and updates are required for security and functionality.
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


**Software Modelling**
Use cases may include customer login, account management, and transactions.
Sequential models outline the flow of actions for each use case.
- Use Case and Sequential Model Use cases may include "View Accounts," "Test Connection," etc. Sequential models outline the flow of actions for each use case. - Class Model State Management Class for managing the application state, including user date, session information, and global application variables. 
API Service Class: interacts with the back-end services via HTTP requests, fetching and sending data to and from the server. 
- Database Modelling User Data: may include username, email, user Id etc. Account Information: contains details such as account name, account number, balance, currency, and country. Local Cache: the front-end employs a local data cache to store temporary data or improve application performance.

**Software Quality Assurance (SQA) Requirements:**
Conduct thorough testing, including unit, integration, and user acceptance testing.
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
13. Appendix A: Branch Protection Rules
This section provides details on the branch protection rules defined in the GitHub repository for code quality and collaboration standards.
By incorporating these sections into your SRS, you provide a comprehensive and structured document that communicates the project's requirements, constraints, and development strategy effectively. It serves as a reference point for all team members, ensuring a shared understanding of the project's scope and goals.