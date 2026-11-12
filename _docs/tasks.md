# Vowelle implementation backlog

## 1. Create an empty Next.js project with a passing test
Goal: Establish the minimal application foundation and prove that the test setup works.
Description: Create a Next.js App Router project using TypeScript and Tailwind CSS, with the agreed package manager and basic environment-file conventions. Add one trivial automated test that passes in a clean checkout, and document the local development and test commands.

## 2. Add application configuration and environment validation
Goal: Make required Supabase configuration explicit and fail safely when it is missing.
Description: Define the public Supabase URL and publishable key configuration, plus any server-only secrets required by the application. Add startup or request-time validation that reports a clear configuration error without exposing secret values, and provide a safe example environment file.

## 3. Create the Supabase server and browser clients
Goal: Provide consistent, correctly scoped Supabase clients for browser and server code.
Description: Implement the application’s client factories for browser use, server-rendered requests, and route handlers. Document which client is appropriate for public pages, authenticated dashboard requests, and server-only operations, while ensuring the service-role key can never enter browser bundles.

## 4. Verify the existing Supabase schema and database constraints
Goal: Confirm that the existing tables match the documented multi-wedding data model before application work depends on them.
Description: Inspect the `profiles`, `weddings`, `wedding_admins`, and `rsvps` tables, foreign keys, unique constraints, indexes, and timestamp triggers. Record any mismatch or missing constraint and create a focused database change only where necessary; do not redesign the schema in this task.

## 5. Configure and test Supabase email/password authentication
Goal: Establish a working administrator sign-in flow in Supabase Auth.
Description: Configure email/password authentication for the project and create a controlled test user. Verify successful sign-in, failed sign-in, sign-out, and session persistence, while documenting any email confirmation setting required for development and production.

## 6. Add and test automatic profile creation
Goal: Ensure every newly created Auth user receives one corresponding application profile.
Description: Add the `handle_new_user()` database trigger using the Auth user UUID and optional `full_name` metadata. Test creation, duplicate-safe behavior, and missing metadata, and verify that a failed profile insert does not silently create an unusable account state.

## 7. Enable RLS and define table grants
Goal: Ensure tables exposed through Supabase cannot be accessed beyond explicitly granted operations.
Description: Enable Row Level Security on all application tables exposed through the API and review the underlying table grants. Define the minimum required privileges for public submission, authenticated administrators, and server-only operations, with no reliance on client-side filtering.

## 8. Implement profile isolation policies
Goal: Allow an authenticated user to access only their own profile.
Description: Add and test RLS policies for selecting and updating the current user’s `profiles` row by Auth UUID. Verify that an unauthenticated user cannot read or modify profiles and that one authenticated user cannot access another user’s profile.

## 9. Implement wedding-admin relationship policies
Goal: Restrict wedding administration to users explicitly assigned through `wedding_admins`.
Description: Add policies that allow an authenticated user to view and manage only their assigned wedding relationships and the relevant wedding records. Avoid recursive RLS policy evaluation, and test users with no assignments, one assignment, and multiple assignments.

## 10. Implement private RSVP access policies
Goal: Ensure wedding administrators can access only RSVP records belonging to their weddings.
Description: Add RLS policies for administrator reads and any MVP-approved updates or deletes on `rsvps`, deriving access from `wedding_admins`. Test cross-wedding access attempts and confirm that changing a client-supplied wedding ID cannot bypass the policy.

## 11. Lock down public RSVP data exposure
Goal: Prevent unauthenticated visitors from reading private RSVP information.
Description: Verify that anonymous requests cannot select, update, or delete RSVP records. Define the narrowest permitted insertion path for public RSVPs, preferring a server-side route with validated wedding resolution, and add database-level checks that support this boundary.

## 12. Build an automated RLS security test fixture
Goal: Make tenant isolation and public-data protections repeatable before UI development.
Description: Create a test setup with at least two weddings, two administrators, and representative RSVP rows. Add automated checks for allowed access, denied cross-wedding access, denied anonymous reads, and cleanup or isolation of test data so the suite can run reliably.

## 13. Create the public wedding route by slug
Goal: Render a wedding page from a safe public slug without exposing internal identifiers.
Description: Add the public route structure for a wedding slug and resolve the corresponding published wedding record server-side. Handle missing, invalid, and archived weddings with appropriate responses, and ensure the page does not accept a browser-supplied arbitrary `wedding_id` as its authority.

## 14. Define the wedding content and template configuration model
Goal: Represent reusable templates and per-wedding presentation settings without coupling them to RSVP records.
Description: Decide and document the MVP content model for names, invitation copy, event details, sections, colours, typography, images, and template selection. Add only the required schema or typed configuration changes, preserving wedding-specific content isolation and allowing templates to evolve independently.

## 15. Build the reusable template selection system
Goal: Render different wedding visual designs through a stable shared interface.
Description: Define the contract that every wedding template receives, including wedding content, section visibility, and supported customisation values. Implement the template registry and one initial template, with an explicit fallback for an unknown or unavailable template.

## 16. Implement the responsive wedding information sections
Goal: Display the MVP wedding content clearly across mobile, tablet, and desktop layouts.
Description: Build the initial template sections for the hero invitation, event details, optional story, schedule, countdown, gallery, and closing message using the agreed content model. Keep section rendering reusable and accessible, and ensure missing optional content does not leave broken or empty layout areas.

## 17. Add wedding image storage and optimised delivery
Goal: Allow wedding-specific images to be stored and displayed without mixing client assets.
Description: Configure Supabase Storage buckets and access rules for wedding images, including an ownership or wedding association strategy. Add server-side or controlled upload handling and render images with responsive sizing, appropriate alt text, and sensible performance defaults.

## 18. Add public wedding metadata and archive mode
Goal: Make each public wedding page shareable and preserve a complete post-wedding experience.
Description: Generate page titles, descriptions, and social preview metadata from wedding content without exposing private RSVP data. Add archive behavior that keeps published wedding content available, disables RSVP submission, and replaces the RSVP call to action with a clear post-wedding message.

## 19. Define and validate the RSVP input contract
Goal: Establish one authoritative validation rule set for public RSVP submissions.
Description: Define the MVP RSVP fields, including the bride-or-groom guest indicator, attendance, additional guest count, optional guest names, phone number, and message. Validate required fields, lengths, formats, non-negative counts, and the rule that declined responses contribute zero additional guests.

## 20. Build the server-side public RSVP submission route
Goal: Accept valid RSVP submissions for the wedding identified by the requested slug.
Description: Add a server-side route that resolves the wedding from its slug, validates the request body, constrains the inserted `wedding_id`, and writes the RSVP through a server-appropriate Supabase client. Return safe success and error responses without revealing database details or allowing the browser to choose an unrelated wedding ID.

## 21. Add RSVP form UX and confirmation states
Goal: Give guests a clear, accessible way to submit an RSVP from a public wedding page.
Description: Build the RSVP form against the server-side submission contract, including conditional fields for attendance and additional guests. Add loading, validation, success, failure, and archive-mode states, prevent duplicate submissions during a request, and ensure the form works with keyboard and screen-reader navigation.

## 22. Add public RSVP abuse protections
Goal: Reduce spam and automated abuse before enabling public RSVP collection.
Description: Add request rate limiting and a lightweight anti-spam measure appropriate for the deployment environment. Ensure protections do not expose private data, do not rely only on hidden form fields, and return a safe generic response when a request is rejected.

## 23. Build authenticated admin route protection
Goal: Ensure unauthenticated visitors cannot reach the private dashboard.
Description: Add the dashboard route structure and server-side session checks using Supabase Auth. Redirect unauthenticated users to sign-in, handle expired sessions safely, and ensure route protection is enforced on the server rather than only by hiding client-side navigation.

## 24. Build the administrator sign-in and sign-out screens
Goal: Provide a usable email/password authentication experience for wedding administrators.
Description: Implement sign-in, sign-out, and authentication error states using the configured Supabase Auth flow. Keep the screens accessible and avoid displaying sensitive authentication or database information in errors.

## 25. Build the wedding admin dashboard summary
Goal: Show administrators accurate attendance metrics for only their wedding.
Description: Add dashboard queries and UI for total RSVP responses, attending responses, declined responses, additional guests, and expected total attendance. Calculate expected attendance according to the documented rule and verify that declined rows never inflate the attendance total.

## 26. Build the wedding admin guest list
Goal: Let an administrator inspect the RSVP responses for their assigned wedding.
Description: Display guest name, attendance status, additional guest count, bride-or-groom guest status, and submission date. Use authenticated Supabase access protected by RLS, handle empty and loading states, and verify that the dashboard never presents another wedding’s records.

## 27. Add CSV guest-list export
Goal: Allow an administrator to download their wedding’s RSVP data as a CSV file.
Description: Add a server-side export action or route that uses the authenticated administrator session and the RLS-protected wedding scope. Include the dashboard fields needed by the couple, escape CSV values correctly, use a safe filename, and test that cross-wedding rows cannot appear in the export.

## 28. Add administrator wedding selection for multiple assignments
Goal: Support one authenticated administrator managing more than one assigned wedding without weakening isolation.
Description: Add a safe wedding selector or wedding-specific dashboard route based only on the user’s `wedding_admins` relationships. Verify that an administrator can switch between assigned weddings and receives a not-found or forbidden response for an unassigned wedding.

## 29. Add platform-owner provisioning workflow
Goal: Provide a deliberate server-side method for creating weddings and assigning administrators.
Description: Design and implement the smallest controlled provisioning workflow for the platform owner, including wedding creation, slug uniqueness, administrator assignment, and initial template configuration. Keep platform-owner authority out of public client code and document how the first platform owner is managed.

## 30. Add production security and deployment configuration
Goal: Prepare the application for a controlled production deployment without exposing secrets or private data.
Description: Configure Vercel deployment settings, production environment variables, Supabase redirect URLs, secure cookie behavior, and server-only secrets. Verify that builds do not include service-role credentials and that public, dashboard, RSVP, storage, and export paths use production-safe settings.

## 31. Run end-to-end, accessibility, mobile, and security checks
Goal: Demonstrate that the MVP is safe and usable across its critical workflows.
Description: Test the complete flows for public wedding viewing, valid and invalid RSVP submission, archived weddings, sign-in, dashboard access, CSV export, and cross-wedding isolation. Include mobile viewport checks, keyboard and accessibility checks, error handling, rate limiting, and a final review confirming that no guest data is publicly readable.
