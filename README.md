💼 Employee Management System (MERN Stack)

A full-stack Employee Management System built using MongoDB, Express, React, Node.js, and TailwindCSS.
This system provides secure authentication, employee & department management, and a clean dashboard interface.

🚀 Features
🔐 Authentication

User Registration

User Login

JWT-based secure authentication

Auth context management (React Context API)

👨‍💼 Employee Management

Add New Employees

Edit Employee Details

Delete Employees

View All Employees

🏢 Department Management

Add Departments

Edit Department Information

Delete Departments

List All Departments

📊 Dashboard

Overview of employees & departments

Quick navigation to important sections

🎨 Frontend

React (Vite or CRA depending on your setup)

TailwindCSS styling

Reusable UI components

Loading spinner included

🛠 Backend

Node.js + Express.js server

REST API architecture

Middleware for authentication

MongoDB + Mongoose models

📁 Project Structure

root/

│── server.js

│── package.json              # Backend dependencies

│── routes/                   # API routes

│   ├── auth.js

│   ├── employees.js

│   └── departments.js

│── models/                   # Mongoose models

│   ├── user.js

│   ├── employee.js

│   └── department.js

│── middleware/

│   └── auth.js

│── client/                   # React frontend

    ├── package.json
    
    ├── public/
    
    ├── src/

        ├── app.js

        ├── contexts/authcontext.js
        
        ├── components/

            ├── auth/
            
            ├── common/
            
            ├── employees/
            
            ├── departments/
            
            └── dashboard/


