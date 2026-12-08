# HawkerSG | Singapore Hawker Centre Management System

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white) ![SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927) ![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)

## Overview

HawkerSG is a full-stack web application developed as a team project for Back-End Development (BED) and Software Project Management (SPM) coursework at Ngee Ann Polytechnic. It brings hawker centre discovery, food ordering and operational management together in a single platform for four user roles: customers, vendors, operators and NEA officers.

The application uses a modular Express.js REST API, a Microsoft SQL Server relational database and a browser-based interface built with HTML, CSS and JavaScript.

<!-- Add actual application screenshots here once available. -->

## Key Features

| User role | Functionalities |
| --- | --- |
| Customer | Registration, login, profile management, hawker centre discovery, favourites, stall and menu browsing, food ordering, order history, receipts and contact submissions |
| Vendor | Dashboard, stall information, menu management, promotions, order management, feedback and profile management |
| Operator | Dashboard, rental agreements, account management, announcements, cleaning and maintenance schedules, inspection schedules |
| NEA Officer | Dashboard, stall search, inspection records, inspection history and hygiene grade management |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | Microsoft SQL Server, mssql driver |
| Authentication | JSON Web Tokens (JWT), bcrypt |
| Validation | Joi |
| Testing | Jest, Supertest, Postman |
| Configuration | dotenv |
| Version control | Git, GitHub |

## System Architecture

HawkerSG adopts a modular MVC-style architecture that separates the presentation, application and data layers to improve maintainability, scalability and separation of concerns.

```mermaid
flowchart TD
    subgraph Frontend["Presentation Layer"]
        A["Client Browser"]
        B["HTML · CSS · JavaScript"]
        A --> B
    end

    subgraph Backend["Application Layer"]
        C["Node.js / Express.js Server"]
        D["REST API Routes"]
        E["Middleware"]
        E1["JWT Authentication"]
        E2["Role-Based Authorisation"]
        E3["Joi Validation"]
        F["Controllers"]
        G["Models"]

        C --> D --> E --> F --> G
        E --- E1
        E --- E2
        E --- E3
    end

    subgraph Database["Data Layer"]
        H[("Microsoft SQL Server")]
    end

    B <-->|HTTP Requests and Responses| C
    G <-->|SQL Queries and Results| H
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Presentation Layer | Provides the user interface and handles user interactions. |
| REST API Routes | Defines API endpoints and directs incoming HTTP requests. |
| Middleware | Handles authentication, authorisation and input validation where required. |
| Controllers | Processes requests and coordinates application logic. |
| Models | Manages database operations and parameterised SQL queries. |
| Data Layer | Stores and manages relational application data using Microsoft SQL Server. |

### Project Structure

```text
BED-Hawker-Centre-System/
├── controllers/     # Request handling
├── middleware/      # Authentication, authorisation and validation
├── models/          # Database access and queries
├── public/          # Frontend pages, styles, scripts and assets
├── routes/          # REST API endpoints
├── seedData/        # Local test user definitions
├── tests/           # Automated tests
├── app.js           # Express application entry point
├── dbConfig.js      # Database connection configuration
├── seedUsers.js     # Test account seeding script
└── package.json     # Dependencies and npm scripts
```

## Technical Highlights

- JWT authentication and role-based authorisation middleware for protected endpoints.
- bcrypt password hashing for account credentials.
- Joi request validation for selected API operations.
- Parameterised SQL queries in database models.
- SQL transactions for multi-step order creation and test user seeding.
- Environment variables for database configuration and token secrets.

## Selected REST API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/auth/login` | Authenticate a user |
| POST | `/customers/register` | Register a customer |
| GET | `/customers/:id/profile` | Retrieve customer profile |
| PUT | `/customers/:id/profile` | Update customer profile |
| GET | `/hawker-centres` | List hawker centres |
| GET | `/hawker-centres/favourites` | Retrieve favourite hawker centres |
| POST | `/hawker-centres/:id/favourite` | Add a favourite |
| DELETE | `/hawker-centres/:id/favourite` | Remove a favourite |
| GET | `/food-stalls/hawker-centre/:hawkerCentreID` | List stalls at a hawker centre |
| GET | `/menu-items/stall/:stallID` | Retrieve stall menu items |
| POST | `/orders` | Create an order |
| GET | `/orders/customer/:customerID` | Retrieve order history |
| GET | `/orders/customer/:customerID/:orderID/receipt` | Retrieve an order receipt |
| POST | `/contact-submissions` | Submit a contact request |

## Team Contributions

| Team member | Assigned module |
| --- | --- |
| Adawiyah | Customer-facing features, authentication, hawker centre and menu discovery, ordering, contact submissions, test user seeding and order API tests |
| Rui Min | Vendor module |
| Calista | Operator module |
| Dayana | NEA officer module |

## Getting Started

### Prerequisites

- Node.js and npm (a supported modern Node.js release)
- Microsoft SQL Server
- SQL Server Management Studio (SSMS), or an equivalent SQL client
- Git
- Database schema and initial record scripts (not currently included in this repository)

### 1. Clone the repository

```bash
git clone https://github.com/Aori7/BED-Hawker-Centre-System.git
cd BED-Hawker-Centre-System
npm ci
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
DB_USER=your_sql_username
DB_PASSWORD=your_sql_password
DB_SERVER=localhost
DB_DATABASE=hawker_db_bed
DB_PORT=1433
ACCESS_TOKEN_SECRET=replace_with_a_long_random_secret
PORT=3000
```

Use a dedicated local database login with the permissions required by the application. Never commit your `.env` file or real credentials.

### 3. Initialise the database

Create a database named `hawker_db_bed`. Obtain the original coursework SQL scripts from the project team and execute them in this order:

1. `Create_Tables.sql`
2. `Insert_Records.sql`

**Note:** These scripts are required but are currently missing from the repository. Database setup cannot be completed from this repository alone.

Once the schema and initial records are ready, seed the local test accounts:

```bash
node seedUsers.js
```

### 4. Start the application

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Local Test Accounts

The following seeded accounts are for local development and testing only. Do not use these credentials in a deployed environment.

| Role | Email | Password |
| --- | --- | --- |
| Vendor | `stallowner1@hawkersg.com` | `stallowner123` |
| Operator | `operator1@hawkersg.com` | `operator123` |
| NEA Officer | `neaofficer1@hawkersg.com` | `neaofficer123` |

Customers can register through the application.

## Software Testing

The repository includes 21 automated test files covering order API behaviour and selected vendor and NEA controller/model functionality. Jest and Supertest are used to test application behaviour, with mocks used in the order API tests to isolate database dependencies.

```bash
npm test
```

## Troubleshooting

| Issue | Suggested action |
| --- | --- |
| Database login fails | Check SQL Server is running, SQL Server Authentication is enabled and `.env` credentials are correct. |
| Cannot connect to SQL Server | Enable TCP/IP in SQL Server Configuration Manager, check the configured port and restart the SQL Server service. |
| Missing database tables | Obtain and execute the required schema and initial record scripts. |
| Missing dependencies | Run `npm ci` from the project root. |

## Project Status

Academic team project intended for local development and demonstration. It is not presented as a production service or an official NEA system.

## Credits & Acknowledgements

Refer to the **Credit** page in the application for external assets, images, libraries and AI usage acknowledgements.
