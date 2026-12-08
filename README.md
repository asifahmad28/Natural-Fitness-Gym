# NATURAL FITNESS GYM — Phase 1 UI Foundation

This is the first development package for the Natural Fitness Gym website and management platform.

## Included in this phase
- Premium public homepage using the supplied Natural Fitness Gym logo
- Responsive visual design system (black / charcoal / fitness red)
- Admin dashboard visual preview at `/admin`
- Member portal visual preview at `/member`
- Next.js + React + TypeScript project foundation

## Important status
The Admin and Member pages currently contain clearly labelled sample/demo information. They are **not yet connected to a database**, and login, payments, attendance, CRUD actions and reports are not live features in this phase. These will be implemented and tested in later phases.

## Requirements
- Node.js 20.9 or later
- npm

## Run locally
1. Extract this ZIP.
2. Open the extracted `NATURAL-FITNESS-GYM` folder in VS Code.
3. Open a terminal in that folder.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open http://localhost:3000

## Next phase
Set up Supabase PostgreSQL, Supabase Auth, Storage, role permissions and database migrations. Do not enter real member or payment data into this UI-only preview.

## Environment
Copy `.env.example` to `.env.local` only after creating a Supabase project. Never commit `.env.local` or share secret keys.
