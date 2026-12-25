<h1 align="center">🗂️ BackendCRUD</h1>

<p align="center">
  <strong>A small Node.js and Express REST API</strong> that performs create, read, update and delete operations on an <code>employees</code> table in MySQL.
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-backend-5FA04E?logo=nodedotjs&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-mysql2-4479A1?logo=mysql&logoColor=white">
  <img alt="REST API" src="https://img.shields.io/badge/API-REST-blue">
</p>

## Features

- Full CRUD on employees over a JSON REST API
- 404 response when an employee is not found
- Parameterized SQL queries (`?` placeholders)
- Built-in `express.json()` for JSON request bodies

## Tech Stack

| Area | Choice |
| --- | --- |
| Runtime | Node.js |
| Framework | Express |
| Database | MySQL (`mysql2` driver) |
| Dev tooling | nodemon (`npm run dev`) |

## Getting Started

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
   npm start
   ```

   The server listens on `PORT` or 3000. Database settings (host `localhost`, user `root`, empty password, database `employee_management`) are currently hard-coded at the top of `index.js`; edit them to match your MySQL setup.

3. Try it:

   ```bash
   curl -X POST localhost:3000/employees -H 'Content-Type: application/json' \
     -d '{"name":"Asha","email":"asha@example.com","department":"Engineering"}'
   curl localhost:3000/employees
   ```

## API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/employees` | List all employees |
| `GET` | `/employees/:id` | Fetch one employee (404 if not found) |
| `POST` | `/employees` | Create an employee (`name`, `email`, `department`) |
| `PUT` | `/employees/:id` | Update an employee |
| `DELETE` | `/employees/:id` | Delete an employee |

## Project Structure

```
index.js          working employees CRUD API (entry point to run)
src/index.js      work-in-progress layered Express setup (helmet, cors, morgan, versioned routes);
                  its referenced modules (config, routes, middleware) are not implemented yet
.env.example      environment variable template for the layered setup
```

## Status

`index.js` is the runnable implementation and `npm start` runs it. `src/index.js` is an unused scaffold for a future layered architecture.

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**
