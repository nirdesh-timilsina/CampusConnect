# CampusConnect

A centralized campus information management platform for streamlined communication between students, teachers, departments, administration, and student organizations through role-based access control and personalized information feeds.

---

## Overview

CampusConnect aims to solve the problem of fragmented campus communication by providing a single trusted platform where authorized campus bodies can publish announcements to their intended audience.

Currently, important information is distributed across multiple channels such as messaging groups, social media pages, notice boards, and informal communication networks. This often results in students missing relevant information or receiving unnecessary information.

CampusConnect provides:

- Personalized information feeds
- Role-based posting permissions
- Approval-based communication workflows
- Centralized announcements
- Notification management

---

## Objectives

The primary objectives of CampusConnect are:

- Create a centralized communication platform for campus information.
- Ensure information reaches the correct audience.
- Reduce dependency on informal communication channels.
- Provide controlled publishing rights based on user roles.
- Improve transparency between students, faculty, departments, clubs, and administration.

---

## Target Users

CampusConnect supports multiple categories of users:

- System Administrators
- Campus Administration
- Department Administrators
- Teachers
- Class Representatives
- Student Clubs
- Students

---

## Core Features

### Announcement Management

Authorized users can create announcements with:

- Title
- Description
- Attachments
- Category
- Target Audience
- Publish Date
- Expiry Date
- Importance Flag

---

### Personalized Feed

Users receive announcements relevant to:

- Their department
- Program
- Batch
- Semester
- Section
- Roles and memberships

---

### Role-Based Access Control

Different users have different permissions based on their responsibilities.

Examples:

- Teachers can post to students they currently teach.
- Departments can communicate with their own department.
- Clubs can publish announcements through approval workflows.
- Administration can communicate campus-wide.

---

### Approval Workflow

Certain announcements require approval before publication.

Example:

Club Announcement

    ↓

CR Review

    ↓

Approved

    ↓

Published


---

## Technology Stack

### Frontend

- Next.js
- TypeScript

### Backend

- Express.js
- TypeScript

### Database

- PostgreSQL

### ORM

- Drizzle ORM

### Version Control

- Git
- GitHub

---

## Repository Structure
campus-information-management-system/

- ├── frontend/ # Next.js application
- ├── backend/ # Express API server
- ├── docs/ # Project documentation
- ├── .github/ # GitHub configurations
- ├── README.md
- ├── CONTRIBUTING.md
- └── .gitignore


---

## Development Status

Currently in the planning and architecture phase.

Upcoming milestones:

- Project setup
- Database design
- Authentication system
- Role and permission system
- Announcement module
- Notification system
- Testing and deployment

---

## Project Scope Limitations

The following features are currently outside the project scope:

- Online classes
- Attendance management
- Payment systems
- Full Learning Management System
- Internal chat system
- Alumni portal
- Guest accounts

---

## Team

- Nirdesh Timilsina
- Prabesh Bastola
- Satyam Lamsal
- Shristi Pokharel
- Shruti Maharjan
- Swarnima Khadka
---