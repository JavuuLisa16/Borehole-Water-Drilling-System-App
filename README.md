Borehole Water Drilling Management System

Project Overview

The Borehole Water Drilling Management System is a desktop application developed using C# Windows Forms and Microsoft SQL Server. The system is designed to manage and streamline borehole drilling services by providing a centralised platform for handling clients, service requests, site assessments, technician assignments, payments and service delivery.

The application uses a database-driven approach to store, retrieve, update and manage information efficiently.

Technologies Used

- Programming Language: C#
- Application Framework: Windows Forms (.NET)
- Database Management System: Microsoft SQL Server
- Database Development Tool: SQL Server Management Studio (SSMS)
- Development Environment: Visual Studio
- Version Control: Git and GitHub

System Features

1. User Management

- User authentication and login.
- Role-based access for different system users.
- Management of clients, clerks and technicians.

2. Client Management

- Register new clients.
- View client information.
- Update existing client records.
- Delete client records where permitted.

3. Service Request Management

- Clients can submit borehole-related service requests.
- Manage and track service request statuses.
- Associate requests with relevant service providers and services.

4. Site Assessment

- Assign specialised technicians to conduct site assessments.
- Record site conditions, accessibility and suitability.
- Allow clerks to review assessment results before approving requests.

5. Payment Management

- Record client payments.
- Track payment statuses.
- Ensure service delivery assignments follow the required payment process.

6. Technician Management

- Manage technician information and specialisations.
- Assign technicians to site assessments and service delivery.
- Track technician assignment statuses.

7. Site Visits and Field Data

- Record site visits.
- Capture field information such as soil type and water depth.
- Track drilling progress and related remarks.

8. Reviews and Feedback

- Allow clients to submit reviews after completed services.
- Allow clerks to respond to client reviews.

Database Design

The system uses a Microsoft SQL Server database named "BoreholeDrillingDB".

The database is structured around an Entity Relationship Diagram (ERD), using primary keys and foreign keys to establish relationships between entities.

The database includes tables for:

- Persons and Credentials
- Clients, Clerks and Technicians
- Drilling Service Providers
- Provinces, Cities and Locations
- Services and Provider Services
- Service Requests
- Technician Assignments
- Site Visits and Field Data
- Payments
- Reviews

Additional relationship tables support the association between clients, service providers and services.

Service Management Workflow

The system follows this general workflow:

1. A client submits a service request.
2. An organisation assigns a site-inspection technician.
3. The technician performs the site assessment.
4. A clerk reviews the assessment and approves suitable requests.
5. The client makes payment.
6. A service-delivery technician is assigned after payment confirmation.
7. Site visits and field data are recorded.
8. The service request is marked as completed.
9. The client can submit a review.
10. A clerk can respond to the review.

Installation and Setup

Prerequisites

Before running the application, ensure that you have:

- Microsoft Visual Studio.
- SQL Server.
- SQL Server Management Studio (SSMS).
- The required .NET Framework or .NET runtime compatible with the project.

Database Setup

1. Open SQL Server Management Studio.
2. Connect to your SQL Server instance.
3. Create or restore the "BoreholeDrillingDB" database.
4. Execute the supplied SQL database script to create the required tables and relationships.
5. Update the database connection string in the application to match your SQL Server instance.
Running the Application

1. Clone or download this repository.
2. Open the ".sln" solution file in Visual Studio.
3. Restore any required NuGet packages, if applicable.
4. Confirm that the SQL Server database connection string is configured correctly.
5. Build and run the application.

Repository Structure

Borehole-Water-Drilling-System-App/
│
├── WindowsFormsApp1.sln
│
├── WindowsFormsApp1/
│   ├── Forms/
│   ├── Models/
│   ├── Services/
│   └── Other project files
│
├── Database/
│   └── BoreholeDrillingDB_Schema.sql
│
└── README.md


Project Purpose

This project demonstrates the development of a database-driven desktop application, integrating C# Windows Forms with Microsoft SQL Server to support the management of borehole drilling services.

It demonstrates database design, CRUD operations, relational database management, user interface development and application-database integration.

Author
Mr L Javu


Developed as an academic project for Information and Communication Technology (ICT).
