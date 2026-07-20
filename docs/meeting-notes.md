# Meeting Notes

This document records important project decisions.

---

## Initial Planning Meeting

### Decisions Made

- Project name: CampusConnect
- Architecture: Frontend + Backend separation
- Frontend: Next.js with TypeScript
- Backend: Express.js with TypeScript
- Database: PostgreSQL
- ORM: Drizzle ORM

---

## Core Design Decisions

- Announcement is the central entity.
- Personalized feeds will be used.
- Role-based access control will manage permissions.
- Club announcements may require CR approval.
- Users will authenticate using institutional email.
- Hybrid account creation approach will be used.

---

## Future Discussions

- Database schema
- API structure
- Deployment strategy
- Notification implementation