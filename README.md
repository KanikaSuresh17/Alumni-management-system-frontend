# Alumni Management System (AMS) - Frontend

## Overview

The Alumni Management System (AMS) Frontend is a React-based web application that connects alumni, students, and administrators through a centralized platform.

The application provides role-based dashboards and features for managing alumni activities, events, job opportunities, donations, and mentorship programs.

---

## Features

### Authentication

* User Login
* User Registration
* Role-Based Access Control
* Protected Routes

### Admin Module

* Admin Dashboard
* Alumni Management
* Event Management
* Job Management
* Donation Management

### Alumni Module

* Alumni Dashboard
* Profile Management
* View and Participate in Events
* Job Posting and Management
* Donation Management
* Mentorship Programs

### Student Module

* Student Dashboard
* Profile Management
* Mentorship Participation
* View Alumni Activities

---

## Technology Stack

### Frontend

* React 19
* React Router DOM
* Axios
* JavaScript (ES6+)

### Build Tool

* Vite

### Styling

* CSS

---

## Project Structure

```text
src
├── components
│   └── Sidebar
│
├── pages
│   ├── admin
│   │   ├── AdminDashboard
│   │   ├── AlumniProfile
│   │   ├── EventsManagement
│   │   ├── Jobs
│   │   └── Donation
│   │
│   ├── alumni
│   │   ├── AlumniDashboard
│   │   ├── AlumniProfile
│   │   ├── AlumniEvents
│   │   ├── AlumniJobs
│   │   ├── AlumniDonation
│   │   └── AlumniMentorship
│   │
│   ├── student
│   │   ├── StudentDashboard
│   │   ├── StudentProfile
│   │   └── StudentMentorship
│   │
│   ├── LoginPage
│   ├── SignupPage
│   ├── Unauthorized
│   └── NotFound
│
├── AuthContext.jsx
├── App.jsx
└── main.jsx
```

---

## Prerequisites

Before running the project, ensure you have:

* Node.js (v18 or later)
* npm
* Backend API running

---

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd alumni
```

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

The application will start on:

```text
http://localhost:5173
```

---

## Build for Production

```bash
npm run build
```

---

## Preview Production Build

```bash
npm run preview
```

---

## Available Scripts

### Run Development Server

```bash
npm run dev
```

### Build Project

```bash
npm run build
```

### Preview Build

```bash
npm run preview
```

### Run ESLint

```bash
npm run lint
```

---

## User Roles

### Admin

* Manage alumni records
* Manage events
* Manage jobs
* Monitor donations

### Alumni

* Manage profile
* Post jobs
* Participate in events
* Donate
* Conduct mentorship sessions

### Student

* View dashboard
* Update profile
* Participate in mentorship programs

---

## Backend Integration

The frontend communicates with the AMS Backend REST APIs using Axios.

Ensure the backend server is running before starting the frontend application.

---

## Future Enhancements

* JWT Authentication
* Email Notifications
* Real-Time Chat
* Alumni Networking Features
* Event Registration System
* Analytics Dashboard
* Mobile Responsive Improvements

---

## Author

Developed using React and Vite as the frontend for the Alumni Management System.
