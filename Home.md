Welcome to the ie-bank-be wiki!
Software Requirements Specification (SRS) for IE Bank Corp Application
Table of Contents
Introduction
Project Overview
Constraints
General System Description
System Architecture Design
Release Strategy & Environments Design
Functional Requirements
Interface Requirements
Non-Functional Requirements
Software Modelling
10a. Use Case and Sequential Model
10b. Class Model
10c. Database Modelling
Software Quality Assurance (SQA) Requirements
11a. Test Plan
Git Feature Workflow Strategy
Appendix A: Branch Protection Rules
1. Introduction
The purpose of this document is to provide a comprehensive Software Requirements Specification (SRS) for the IE Bank Corp application. This document outlines the requirements for the entire project, including the front-end, back-end, and infrastructure components.

2. Project Overview
The IE Bank Corp application is a web-based platform designed to provide users with a seamless banking experience. It consists of three main components: the front-end, back-end, and infrastructure.

3. Constraints
The project must adhere to the following constraints:

Front-end and back-end are developed using Vue.js and Python, respectively.
Compatibility constraints: The application must work with Node v18.17.1, npm 9.6.7, and Python 3.8.
Infrastructure is deployed on Azure cloud services.
4. General System Description
The IE Bank Corp application offers a web-based interface that allows users to interact with their banking services. The system comprises the front-end, back-end, and cloud infrastructure components.

5. System Architecture Design
The system architecture follows a client-server model. The Vue.js framework is used for the front-end, Python for the back-end, and Azure cloud services for infrastructure.

6. Release Strategy & Environments Design
The application will be deployed in different environments, including development, testing, and production. GitHub Actions will be used for continuous integration and continuous deployment (CI/CD).

7. Functional Requirements
The application must provide the following functionality:

Display a user-friendly homepage for customers.
Allow customers to view their accounts, including account details and balances.
Provide a test connection feature to display environment information.
Implement necessary banking operations (e.g., deposits, withdrawals).
8. Interface Requirements
The application must interact with the back-end via HTTP requests to retrieve and display account information. User interfaces must be responsive and user-friendly.

9. Non-Functional Requirements
Performance: The application must load quickly and respond promptly.
Security: Ensure secure communication and data protection.
Scalability: The application should be scalable to accommodate future growth.
Usability: The interface should be intuitive and user-friendly.
Maintainability: Regular maintenance and updates are required for security and functionality.
10. Software Modelling
10a. Use Case and Sequential Model
Use cases may include customer login, account management, and transactions.
Sequential models outline the flow of actions for each use case.
10b. Class Model
Define classes representing components and data structures in the application.
Include classes for customers, accounts, and transactions.
10c. Database Modelling
Describe the data structure for database tables (e.g., customer information, account details).
11. Software Quality Assurance (SQA) Requirements
Conduct thorough testing, including unit, integration, and user acceptance testing.
Implement automated testing tools and frameworks.
11a. Test Plan
Define test cases and scenarios for each feature and use case.
Specify testing environments and tools.
Establish criteria for success and failure.
12. Git Feature Workflow Strategy
The Git Feature workflow is adopted for code development and collaboration.
Branch protection rules are configured in the repository to ensure code quality and collaboration standards.
13. Appendix A: Branch Protection Rules
This section provides details on the branch protection rules defined in the GitHub repository for code quality and collaboration standards.
By incorporating these sections into your SRS, you provide a comprehensive and structured document that communicates the project's requirements, constraints, and development strategy effectively. It serves as a reference point for all team members, ensuring a shared understanding of the project's scope and goals.