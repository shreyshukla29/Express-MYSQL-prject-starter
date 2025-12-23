# Node.js Base Project Template

This repository provides a base Node.js project template designed with clean architecture principles, scalability, and maintainability in mind.
It follows industry-recommended project management and coding best practices.

Feel free to modify or extend this template according to your project requirements.

---

## Project Structure

```
.
├── src
│   ├── config
│   ├── routes
│   ├── middlewares
│   ├── controllers
│   ├── services
│   ├── repositories
│   ├── utils
│   └── index.js
├── .env
├── package.json
└── README.md
```

> Note:
The `src` directory contains only the application source code.
Tests should be placed in a separate `tests` directory outside `src`.

---

## Folder Overview

### src/
Contains the complete application source code.

### src/config/
Handles all configuration and initialization logic such as:
- Environment variables setup using `dotenv`
- Logger configuration
- Database setup
- Third-party library initialization

Example files:
- server-config.js
- logger-config.js
- db-config.js

### src/routes/
Responsible for defining and registering API routes along with their middlewares and controllers.

### src/middlewares/
Contains middleware functions that intercept incoming requests, such as:
- Authentication and authorization
- Request validation
- Rate limiting
- Request logging

### src/controllers/
Controllers act as the last middleware layer. They:
- Receive incoming request data
- Call service layer methods
- Structure and send API responses
- Do not contain business logic

### src/services/
Contains the core business logic of the application.
Services interact with repositories to fetch or persist data.

### src/repositories/
Handles all database operations, including:
- Raw SQL queries
- ORM (Sequelize) queries
- Direct database interactions

### src/utils/
Contains reusable utilities such as:
- Custom error classes
- Helper functions
- Constants
- Formatters

---

## Project Setup

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd <project-folder>
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Environment Configuration

Create a `.env` file in the root directory and add:

```env
PORT=3000
```

Change the port number if required.

### Step 4: Initialize Sequelize

Navigate to the `src` directory and run:

```bash
npx sequelize init
```

This command will generate:
- migrations/
- seeders/
- config/config.json

### Step 5: Database Configuration

Update `config/config.json` according to your environment.

For development:
- Set database username
- Set database password
- Set database name
- Set dialect (mysql, postgres, mariadb, etc.)

For test or production:
- Replace host with the hosted database URL
- Use environment variables for credentials

---

## Running the Application

To start the development server, run:

```bash
npm run dev
```

The server will start on the port specified in the `.env` file.

---

## Design Principles

- Clean separation of concerns
- Scalable and maintainable structure
- Thin controllers
- Business logic isolated in services
- Database logic isolated in repositories
- Easy testing and extensibility

---

## License

This project is open-source and available under the MIT License.
