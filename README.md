# DCU Statistics Community

A responsive student community website prototype for students across Dhaka Central University.

## Included
- Responsive dashboard and navigation
- Community feed with browser-local demo posts
- Academic resource library and category filter
- Student directory, discussion, notices, events and opportunities pages
- Light/dark theme and mobile navigation
- Student Admin concept area for Super Admin and authorized Student Admins

## Important
This is a front-end prototype. Demo posts are stored in browser localStorage. Authentication, student identity verification, admin approval and role enforcement, private messaging, real file uploads/downloads, notifications and shared persistent data are not connected. Do not collect real passwords or sensitive student documents using this prototype.

For production, connect Supabase Auth, PostgreSQL, Storage and Realtime. Implement verified student onboarding, server-side authorization, row-level security, upload validation and moderation. Only Super Admin and explicitly authorized Student Admin roles should exist. No teacher account, portal, dashboard or role is included.

## Run
Open index.html in a browser. To publish with GitHub Pages, open repository Settings, then Pages, select Deploy from a branch, choose main and the root folder, and save.
