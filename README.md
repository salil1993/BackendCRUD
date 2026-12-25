# BackendCRUD

A small Node.js and Express REST API that performs create, read, update and delete operations on an `employees` table in MySQL.

## Features

- `GET /employees` - list all employees
- `GET /employees/:id` - fetch one employee (404 if not found)
- `POST /employees` - create an employee (`name`, `email`, `department`)
- `PUT /employees/:id` - update an employee
- `DELETE /employees/:id` - delete an employee
- Parameterized SQL queries (`?` placeholders)

## Tech stack

- Node.js, Express
- MySQL (`mysql` driver)
- `body-parser` for JSON request bodies

## Getting started

Prerequisites: Node.js and a running MySQL server.

1. Create the database and table that `index.js` expects:

   ```sql
   CREATE DATABASE employee_management;
   USE employee_management;
   CREATE TABLE employees (
     id INT PRIMARY KEY AUTO_INCREMENT,
     name VARCHAR(255),
     email VARCHAR(255),
     department VARCHAR(255)
   );
   ```

2. Install and run:

   ```bash
   git clone https://github.com/salil1993/BackendCRUD.git
   cd BackendCRUD
   npm install
   npm install mysql body-parser   # used by index.js; not yet listed in package.json
   node index.js
   ```

   The server listens on `PORT` or 3000. Database settings (host `localhost`, user `root`, empty password, database `employee_management`) are currently hard-coded at the top of `index.js`; edit them to match your MySQL setup.

3. Try it:

   ```bash
   curl -X POST localhost:3000/employees -H 'Content-Type: application/json' \
     -d '{"name":"Asha","email":"asha@example.com","department":"Engineering"}'
   curl localhost:3000/employees
   ```

## Project structure

```
index.js          working employees CRUD API (entry point to run)
src/index.js      work-in-progress layered Express setup (helmet, cors, morgan, versioned routes);
                  its referenced modules (config, routes, middleware) are not implemented yet
.env.example      environment variable template for the layered setup
```

## Status

`index.js` is the runnable implementation. `src/index.js` (and the `npm start` / `npm run dev` scripts that point to it) is a scaffold for a future layered architecture and will not start until its referenced modules are added.

## Author

Salil Samdarshy - https://github.com/salil1993
