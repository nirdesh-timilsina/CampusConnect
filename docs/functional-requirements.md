# Functional Requirements

## Overview

Functional requirements describe the features and capabilities that CampusConnect must provide to users.

The system is centered around announcement management, personalized information delivery, and controlled communication between campus entities.

---

# FR-01: User Authentication

## Description

The system shall provide secure authentication for authorized campus users.

## Requirements

- Users shall log in using institutional email credentials.
- Account creation shall follow a hybrid approach:
    - Initial accounts are created/imported by administrators.
    - Users verify their accounts and complete setup.
- Users shall only access features permitted by their assigned roles.

---

# FR-02: User Management

## Description

The system shall allow administrators to manage users and their campus affiliations.

## Requirements

Administrators shall be able to:

- Create users
- Update user information
- Assign roles
- Manage department/program associations
- Manage account status

User information includes:

- Name
- Email
- Role
- Department
- Program
- Batch
- Semester
- Section

---

# FR-03: Role-Based Access Control

## Description

The system shall restrict actions based on user roles and responsibilities.

## Requirements

The system shall support:

- Super Admin
- Campus Administration
- Department Administrator
- Teacher
- Class Representative
- Club Administrator
- Student

Each role shall have different permissions for:

- Creating announcements
- Approving announcements
- Managing users
- Viewing information

---

# FR-04: Announcement Creation

## Description

Authorized users shall be able to create announcements.

Each announcement shall contain:

- Title
- Description
- Category
- Target Audience
- Attachments
- Publish Date
- Expiry Date
- Important Flag

---

# FR-05: Announcement Categories

## Description

Announcements shall be classified to improve organization and filtering.

Supported categories include:

- Academic
- Event
- Internship
- Scholarship
- Research
- Emergency
- Holiday
- Club
- Lost and Found

---

# FR-06: Audience Targeting

## Description

Users shall only target audiences permitted by their role.

Supported audiences:

- Entire Campus
- Department
- Program
- Batch
- Semester
- Section
- Club
- Faculty
- Administration

The system shall prevent unauthorized communication between unrelated groups.

---

# FR-07: Personalized Feed

## Description

Users shall receive a customized feed based on their identity and affiliations.

Feed generation shall consider:

- User role
- Department
- Program
- Batch
- Semester
- Section
- Club membership
- Teaching assignments

---

# FR-08: Announcement Approval Workflow

## Description

Certain announcements shall require approval before becoming visible.

Example:

Club announcement:

Club Admin

↓

Announcement Request

↓

CR Review

↓

Approved

↓

Published


The system shall support:

- Pending status
- Approval
- Rejection
- Reviewer information

---

# FR-09: Teacher Communication

## Description

Teachers shall be able to communicate with students currently assigned to their courses.

Requirements:

- Teachers belong to departments.
- Teachers may teach students from multiple departments.
- Posting permissions depend on current teaching assignments.

---

# FR-10: Club Communication

## Description

Student clubs shall be able to publish announcements.

Requirements:

- Clubs may have multiple administrators.
- Club accounts shall support multiple authorized users.
- Club announcements may require approval.

---

# FR-11: Notification System

## Description

The system shall notify users about relevant announcements.

Notification channels:

- In-app notifications
- Push notifications
- Optional email notifications

Important announcements may receive higher notification priority.

---

# FR-12: Attachment Management

## Description

Announcements shall support attachments.

Supported content:

- Documents
- Images
- Videos
- External URLs
- Google Drive links
- Google Forms links

---

# FR-13: Search and Filtering

## Description

Users should be able to locate relevant information easily.

Filtering options:

- Category
- Date
- Department
- Announcement type

---

# FR-14: Announcement Management

Authorized users shall be able to:

- Edit announcements
- Delete announcements
- View announcement history

---

# FR-15: Audit Information

The system shall maintain information about:

- Announcement creator
- Creation date
- Approval history
- Modification history