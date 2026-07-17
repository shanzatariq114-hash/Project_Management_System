# Project Management System

A full-stack Project Management System built using React, Node.js, Express.js, and MongoDB.

## Features

- User Login & Registration
- JWT Authentication
- Project Management
- Task Management
- Dashboard
- Search, Filter & Sort
- Responsive Design

## Technologies Used

- React (Vite)
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- Axios
- JWT

# How I Built This Project

## Step 1: Project Planning
- Analyzed the project requirements.
- Identified the required features such as authentication, project management, task management, dashboard, search, filtering, and sorting.
- Planned the frontend and backend architecture.

## Step 2: Backend Development
- Created the backend using Node.js and Express.js.
- Connected the application with MongoDB Atlas using Mongoose.
- Created database models for:
  - User
  - Project
  - Task
- Implemented REST APIs for authentication, projects, tasks, and dashboard.

## Step 3: Authentication
- Implemented user registration and login.
- Hashed passwords using bcryptjs.
- Generated JWT tokens after successful login.
- Protected API routes using JWT middleware.

## Step 4: Frontend Development
- Created the frontend using React with Vite.
- Set up React Router for page navigation.
- Built the following pages:
  - Login
  - Register
  - Dashboard
  - Projects
  - Tasks
- Used Axios to communicate with the backend APIs.

## Step 5: Project Management Module
- Implemented CRUD operations for projects.
- Prevented project deletion until all tasks were completed.

## Step 6: Task Management Module
- Implemented CRUD operations for tasks.
- Prevented editing of completed tasks.
- Added due date validation.

## Step 7: Dashboard
- Displayed:
  - Total Projects
  - Pending Tasks
  - Completed Tasks
  - Overdue Tasks

## Step 8: Search, Filter and Sort
- Added search functionality.
- Implemented filtering by status.
- Added sorting for better project and task management.

## Step 9: User Interface
- Designed a responsive interface using React and CSS.
- Ensured compatibility across desktop, tablet, and mobile devices.

## Step 10: Testing
- Tested all APIs using the frontend.
- Verified authentication, CRUD operations, dashboard, search, filtering, and sorting.
- Fixed bugs and validated business rules.

## Step 11: Version Control
- Managed the project using Git.
- Uploaded the complete project to GitHub with meaningful commits.

## Step 12: Deployment
- Frontend deployed on Netlify.
- Backend deployed on Railway.
- Database hosted on MongoDB Atlas.