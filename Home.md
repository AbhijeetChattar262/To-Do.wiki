# Magic Software To Do App

## Description

This is a ToDo App with a secure login system where users can register and log in. Todos are isolated for each user, allowing for personalized task management. The application is built using **ts-node** for the backend and React for the frontend. The app is compatible with multiple databases (MSSQL, MySQL, PostgreSQL) using Prisma as the ORM.

## Features

- User registration and login
- Isolated todos for each user
- Add, edit, delete, and mark tasks as completed
- Responsive design using React-Bootstrap
- Typescript for type safety
- **Prisma adapter** for database management
- **Database compatibility** with **MSSQL**, **MySQL**, and **PostgreSQL**

## Tech Stack

- **Frontend:** React, React-Router, React-Bootstrap, sweetalert2
- **Backend:** ts-node, Express, Typescript, Prisma, Bcrypt, JWT
- **Database:** MSSQL (Primary), MySQL, PostgreSQL (compatible)

## Installation

### Backend

 1.  Navigate to the backend directory:

```bash
cd backend
```

 2.  Install required packages:

```install
npm install
```

 3.Set up Prisma:
```prisma setup
npx prisma init
```
 4.Update your Prisma schema in prisma/schema.prisma to reflect the MSSQL, MySQL, or PostgreSQL database you want to use.

## Frontend
Navigate to the frontend directory:
```
cd frontend
```

Install required packages:
```
npm install
```
# Usage
## Running the Backend
Ensure that your MSSQL, MySQL, or PostgreSQL server is running.
Update your database connection settings in .env (Prisma will use this for database connection).
Start the backend server using ts-node:
bash
Copy code
npx prisma generate
ts-node src/server.ts
Running the Frontend
Navigate to the frontend directory (if not already there):

bash
Copy code
cd frontend
Start the React application:

bash
Copy code
npm start
Database Configuration
To configure the database for MSSQL, MySQL, or PostgreSQL, modify the connection URL in your .env file as follows:

env
Copy code
DATABASE_URL="mssql://username:password@localhost:1433/database_name"
# For MySQL
# DATABASE_URL="mysql://username:password@localhost:3306/database_name"
# For PostgreSQL
# DATABASE_URL="postgresql://username:password@localhost:5432/database_name"
Contributing
Contributions are welcome! Feel free to open an issue or submit a pull request.

License
This project is licensed under the MIT License.