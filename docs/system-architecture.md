# System Architecture

## Overview

CampusConnect follows a three-tier architecture consisting of:

1. Frontend Layer
2. Backend Layer
3. Database Layer

---

# High-Level Architecture

            Users

              |

              |

         Next.js Frontend

              |

          REST API

              |

        Express Backend

              |

         Drizzle ORM

              |

        PostgreSQL Database


---

# Frontend

## Technology

- Next.js
- TypeScript

## Responsibilities

- User interface
- Authentication screens
- Dashboards
- Feed display
- Announcement creation forms
- Notification display

---

# Backend

## Technology

- Express.js
- TypeScript

## Responsibilities

- Business logic
- Authentication
- Authorization
- Announcement management
- Approval workflows
- Notification handling

---

# Database

## Technology

- PostgreSQL
- Drizzle ORM

## Responsibilities

Store:

- Users
- Roles
- Departments
- Programs
- Announcements
- Categories
- Notifications
- Approvals
- Attachments

---

# Authentication Flow

User Login

↓

Backend Verification

↓

JWT Generation

↓

Frontend Stores Session

↓

Access Controlled Resources


---

# Authorization Flow

Request

↓

Authentication Check

↓

Role Verification

↓

Permission Check

↓

Resource Access


---

# Announcement Flow

Creator

↓

Create Announcement

↓

Audience Selection

↓

Approval Required?
    |

   Yes

    |
Approval Process

    |

Published

    |
Personalized Feed


---

# Technology Decisions

## Frontend

Next.js was selected because it provides:

- Structured routing
- React ecosystem
- Good developer experience

## Backend

Express.js was selected because:

- Team familiarity
- Large ecosystem
- Flexible architecture

## Database

PostgreSQL was selected because:

- Strong relational modeling
- Complex relationships
- Data consistency

## ORM

Drizzle ORM was selected because:

- SQL-friendly approach
- Type safety
- Lightweight abstraction