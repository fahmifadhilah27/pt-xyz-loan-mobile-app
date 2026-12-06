PT. XYZ – Loan Mobile Application

Repository: pt.xyz-loan-mobile-app  
Project Type: Solution Design & Technical Documentation  
Status: In Progress

1. About the Project

PT. XYZ plans to develop a mobile application that allows users to access loan services more easily. Through this application, users will be able to register, manage their accounts, apply for loans, and keep track of their repayments.
This project covers the initial analysis and system design of the application. It focuses on understanding what users need and how those requirements can be translated into a system that is practical, secure, and easy to use.
The documentation in this repository will serve as a reference for the proposed system, including its business processes, application architecture, database structure, API design, and screen behavior.

2. Project Scope
The application will cover several main features:
- User Registration: Users can create an account by providing their personal information, email address, phone number, and uploading a photo of their KTP.
- Login & Authentication: Users can access their accounts using a password. Biometric login will also be available for devices that support it.
- Loan Dashboard: Users can view their current outstanding loan balance and monthly payment details, if they have an active loan.
- Loan Application: Users can submit a loan request with a maximum amount of Rp12,000,000 and a repayment period of up to 12 months.
- Loan Assessment: Every submitted application will go through an assessment process. The result will be either approved or rejected.
- Notifications: Users will receive notifications through their registered email address and phone number when their loan application is approved.
- Loan Eligibility: Users cannot submit another loan application while their previous application is still being processed or they have an outstanding loan.

3. Repository Structure
To keep the documentation organized, the project is divided into several folders based on the activities and deliverables.

Folder | Description
1. 01-requirement-analysis/
   Business requirements, functional requirements, business rules, assumptions.
2. 02-system-architecture/
   High-level architecture, system components, integration, security.
3. 03-system-design/
   Screen flow, ERD, data dictionary, database relationships.
4. 04-api-design/
   API catalogue, endpoint details, request/response, sequence diagrams. 
5. 05-screen-design/
   Screen behavior, validation, error handling, and UI wireframes.

4. Project Approach
The project will be carried out in several stages. Each stage will build on the previous one to ensure that the business requirements and technical design remain aligned.
A. Requirement Analysis
   Understand the business needs, identify user requirements, and define the main business rules of the application.
B. System Architecture
   Define the overall system architecture, including the mobile application, backend services, database, and external integrations.
C. System Design
   Prepare the application flow, identify the required data entities, and define their relationships through an ERD.
D. API Design
   Define the APIs needed by the application, including their endpoints, request parameters, response structures, and validation rules.
E. Screen Behavior Design
   Describe how each screen behaves, what happens when users perform certain actions, and how the system handles different conditions.

5. Key Design Considerations
There are several things that need to be considered during the design process:
- Loan eligibility and application validation will be handled by the backend to prevent users from bypassing business rules through the mobile application.
- Personal information and KTP documents must be handled securely and only accessible to authorized parties.
- Biometric authentication will use the security features provided by the user's device. The application will not store biometric data.
- Loan balances and repayment information must always reflect the latest records available in the system.
- Application status changes and loan-related transactions should be properly recorded for tracking and auditing purposes.
- Any business rules or technical details that have not yet been confirmed will be documented as assumptions and reviewed further before implementation.

6. Project Progress
The following table shows the current progress of the project documentation.
