# Deployment Overview (after backend phase)

Planned architecture:
- Next.js application: Vercel
- PostgreSQL, Auth and file storage: Supabase
- Domain: purchased and connected by the gym owner/client

Do not deploy this UI preview as a production management system. The database, authentication, role access, server-side validation, backups and security tests must be completed first.

Client handover should include domain ownership, Vercel project ownership, Supabase organization/project ownership, admin account setup, recovery email, backup/restore guide and a user manual. Do not send service-role keys to the client in chat or include them in source code.
