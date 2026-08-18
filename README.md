# Eventify – Event Management Platform

Eventify is a full-stack web application designed to help users discover and manage events through a user-friendly web interface.

## Project Structure

Eventify/
├── Eventify-Frontend-main/   # React frontend
├── Eventify-Backend-main/    # Backend/API
└── README.md


## Features

* User-friendly event management interface
* Event browsing and interaction
* Frontend and backend separated into independent modules
* REST API based communication between frontend and backend
* Responsive web interface

## Technologies

### Frontend

* React.js
* JavaScript
* HTML
* CSS
* React Router

### Backend

* Node.js
* Express.js
* REST APIs
* Database integration

## Running the Project

### Frontend

cd Eventify-Frontend-main
npm install
npm start

The frontend runs locally at:
http://localhost:3000


### Backend
cd Eventify-Backend-main
npm install
npm start
```

> The backend configuration may require environment variables depending on the database and API configuration.

## Architecture

```text
                 ┌──────────────────────┐
                 │       User           │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │   React Frontend     │
                 └──────────┬───────────┘
                            │
                         REST API
                            │
                            ▼
                 ┌──────────────────────┐
                 │   Node/Express       │
                 │      Backend         │
                 └──────────┬───────────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │      Database        │
                 └──────────────────────┘

## Purpose

The project demonstrates full-stack web development by connecting a React-based frontend with a backend API and database.

## Future Improvements

* Authentication and authorization
* Event search and filtering
* Event recommendations
* Improved notification system
* Deployment using cloud infrastructure
* Automated CI/CD pipeline

## License

This project is developed for educational and project purposes.
