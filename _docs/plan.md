# Wedding RSVP Website & Management Platform

## Project specification --- working document

**Status:** Initial database tables created in Supabase. Authentication,
Row Level Security (RLS), application routes, and the website are still
to be implemented.

------------------------------------------------------------------------

## 1. Product overview

Build a reusable wedding invitation and RSVP website service for
multiple clients (couples).

Each couple receives: - A customised public wedding website. - An RSVP
form for invited guests. - A private dashboard to view and manage
responses. - A guest-list export (CSV/Excel). - Data isolation so one
couple cannot see another couple's wedding or guest information.

The platform should be built as a **multi-tenant application**. Multiple
weddings share the same application and database schema, while access
controls ensure each couple only sees the data associated with their
wedding.

The couple should not need to know or handle database IDs. The
application identifies the wedding from its page/slug and authenticated
admin relationship.

## 2. Core user types and permissions

### Public guest

-   Can visit a wedding's public page without an account.
-   Can submit an RSVP without signing in.
-   Cannot read the RSVP table or view other guests' private
    information.
-   May eventually be able to edit their own RSVP through a secure,
    unique edit link (not yet specified for the MVP).

### Wedding admin (couple or designated organiser)

-   Signs in using Supabase Auth (initially email/password).
-   Can view and manage only weddings to which they have been assigned.
-   Can view RSVP responses for their wedding.
-   Can see response and attendance summaries.
-   Can export their guest list.
-   Cannot access another wedding's records.

### Platform owner

-   The service operator needs a way to create and manage weddings and
    assign admins.
-   A platform-wide management dashboard is a possible later feature,
    not part of the initial MVP.
-   Platform-owner access should be deliberately designed; do not grant
    broad access through client-side code or a public policy.

## 3. Proposed technology

  Area                              Technology
  --------------------------------- ---------------------------------------------------
  Frontend / public wedding sites   Next.js
  Styling                           Tailwind CSS
  Database                          Supabase PostgreSQL
  Authentication                    Supabase Auth
  Database access control           PostgreSQL Row Level Security (RLS)
  Hosting                           Vercel
  Image storage                     Supabase Storage or Cloudinary (decision pending)
  RSVP export                       CSV initially; Excel can be added
  Notifications                     Email, not required for MVP

The first working version should remain small: **Next.js + Supabase +
Vercel**.

## 4. Public website design and content specification
The public-facing website is a responsive, multi-template digital wedding invitation and RSVP microsite. Each wedding website should have its own visual identity while sharing the same underlying application, components, and functionality.

## 4.1 Design system and templates
- The platform supports multiple professionally designed website templates.
- Each wedding is assigned a template during setup.
- Templates may differ in layout, typography, colour palettes, visual elements, animations and overall aesthetic.
- Design directions may include:
  - Editorial/Luxury: Sophisticated typography, elegant layouts, refined spacing and premium visual details.
  - Modern Nigerian Wedding: Contemporary layouts incorporating Nigerian cultural influences, traditional patterns, colours or design elements where appropriate.
  - Romantic/Soft: Delicate typography, soft colour palettes, floral elements and romantic visual treatments.
  - Minimalist: Clean layouts, restrained colours, generous whitespace and simple typography.
- Templates must be reusable and independently maintainable. Adding or updating a template should not require changes to the underlying wedding or RSVP data structures.
- The design should be mobile-first and responsive across mobile phones, tablets and desktop screens.
## 4.2 Website sections and content
The following sections are available for use across templates. The exact sections and their order may vary depending on the selected template and the couple's preferences.

1. Hero / Digital Invitation
- Couple's names.
- Wedding date.
- Invitation headline or personalised invitation message.
- Prominent RSVP call-to-action.
- Optional background image, video or decorative visual treatment.
2. Wedding Story (Optional)
- A short account of the couple's relationship.
- Personalised text and supporting photographs.
3. Event Details
- Wedding date.
- Ceremony time.
- Venue name.
- Venue address.
- Directions or map link.
4. Schedule / Timeline (Optional)
- Key activities and their corresponding times.
- Displayed as a chronological timeline or another template-appropriate layout.
5. Countdown (Optional)
- Countdown to the wedding date.
- Automatically updates as the event approaches.
- Disappears or changes presentation after the wedding.
6. Photo Gallery (Optional)
- A collection of couple-provided photographs.
- Template-appropriate gallery layouts.
- Support for multiple images and optimised image display.
7. RSVP Section
- RSVP form integrated into the website.
- Supports both open and invitation-only RSVP modes.
- Form fields and guest allowances depend on the wedding's RSVP configuration.
- Displays an on-screen confirmation after successful submission.
- RSVP functionality is disabled when the website enters archive mode.
8. Closing Section
- Personalised thank-you or closing message.
- Optional decorative elements or final photograph.

## 4.3 Client-specific customisation
Each website should reflect the couple's preferences while remaining within the capabilities of the selected template.

Customisable elements include:
- Couple's names and invitation wording.
- Wedding date, time and venue information.
- Colours and typography within supported template options.
- Photographs and gallery content.
- Section visibility and ordering, where supported by the template.
- Wedding story and schedule content.
- Decorative elements and animations.
- Optional background music.
Website customisation is developer-controlled. Couples provide their preferences and content during onboarding, but cannot independently edit website content, change templates, modify layouts or alter the visual design through their dashboard. All website updates are handled by the platform owner.
## 4.4 RSVP and invitation integration
- The RSVP section must integrate with the platform's central RSVP system.
- Each wedding website has its own unique URL using the platform's URL path structure (e.g. yourplatform.com/couple-names).
- Open RSVP allows visitors with the website link to submit responses.
- Invitation-only RSVP restricts submissions to guests with valid invitations.
- Household/group invitations are supported.
- Whether additional guests are permitted is configurable per wedding or invitation.
- The RSVP experience must adapt to the selected invitation and guest allowance rules.

## 4.5 Archive presentation
After the wedding, the website enters archive mode.
- The public website remains accessible.
- Wedding information, photographs and other published content remain viewable.
- RSVP submission is disabled.
- The RSVP call-to-action is removed or replaced with an appropriate post-wedding message.
- The website should communicate that the event has already taken place without making the archived experience feel broken or unfinished.

## 4.6 General design and experience requirements
- The website must be responsive and optimised for mobile devices.
- Navigation should be intuitive, with smooth scrolling where appropriate.
- Visual hierarchy should make the couple's names, wedding date and invitation prominent.
- RSVP should be easy to locate and complete.
- Images should be optimised for performance without compromising visual quality.
- Animations and transitions should enhance the experience without affecting usability or loading performance.
- Optional music must never autoplay unexpectedly; visitors should have control over playback.
- Each website should have appropriate page titles, descriptions and social-sharing preview images.
- The website should maintain accessibility through readable contrast, legible typography, keyboard navigation and appropriate image descriptions.
## 4.7 Content ownership and setup
- Couples provide their photographs, text, wedding details and design preferences.
- The platform owner is responsible for entering content, configuring the selected template and publishing the website.
- Each wedding's content and visual configuration must remain separate from other weddings.
- The same template can be reused across multiple weddings without sharing wedding-specific content or images.

## 5. RSVP form requirements

Initial fields proposed: - Guest full name (required). - Phone number (
required ). - Attending? (required yes/no). -
Number of additional guests (non-negative integer; default 0). - Names
of additional guests (optional; format to be refined). - Message to the
couple (optional). Bride or Groom guest (required checkbox)

Potential future fields: - Children/guest details. - Secure RSVP editing link.

### Important counting rule

Do not confuse the number of RSVP submissions with the number of people
attending.

Track and display separately: - Total RSVP responses. - Attending
responses. - Declined responses. - Additional guests. - Expected total
attendance.

For the current field design, expected attendance is:

`number of attending primary guests + sum of number_of_guests for attending responses`

A declined response contributes zero people to expected attendance, even
if an old guest-count value remains in the row. Consider automatically
setting `number_of_guests = 0` when `attending = false`, or ensure all
summary queries exclude declined responses.

Clarify in the form whether "number of guests" means **additional guests
besides the person submitting the RSVP**. The current proposed database
field is `number_of_guests`, intended to mean additional guests.

## 6. Database design

### Multi-wedding data model

Use one shared `rsvps` table with a `wedding_id` foreign key. Do **not**
create a separate physical RSVP table for every wedding.

Each RSVP belongs to one wedding. The app and RLS policies scope data to
the relevant wedding. A couple sees a normal wedding-specific guest list
and never has to manually filter by ID.

Conceptual relationships:

``` text
Supabase Auth users
        |
        | one-to-one by matching UUID
        v
     profiles
        |
        | user_id
        v
  wedding_admins  ------ wedding_id ------> weddings
                                                |
                                                | one-to-many
                                                v
                                              rsvps
```

### Table: `profiles`

Purpose: application-specific user information associated with a
Supabase Auth account.

Proposed columns: - `id` --- UUID primary key; references
`auth.users(id)`; same UUID as the Auth user. - `full_name` --- optional
display name. - `created_at` --- timestamp.

The authentication credentials and email are managed by Supabase Auth.
The profile is for additional application information. Wedding/couple
details belong in `weddings`, not `profiles`.

Possible later additions: phone, avatar URL, business name. Not needed
now.

### Table: `weddings`

Purpose: one record per client wedding.

Proposed columns: - `id` --- UUID primary key. - `slug` --- unique
public URL identifier. - `couple_names` --- display name for the
couple. - `bride_name` --- optional. - `groom_name` --- optional. -
`wedding_date` --- date. - `ceremony_time` --- optional time. -
`reception_time` --- optional time. - `venue_name` --- optional. -
`venue_address` --- optional. - `created_at` --- timestamp. -
`updated_at` --- timestamp.

Future configurable content may include colours, fonts, hero image,
story, gallery, schedule, RSVP settings, and other per-wedding
presentation options. These fields have not yet been designed.

### Table: `wedding_admins`

Purpose: associate authenticated users with the weddings they may
administer.

Proposed columns: - `id` --- UUID primary key. - `user_id` ---
references `profiles(id)`. - `wedding_id` --- references
`weddings(id)`. - `role` --- currently constrained to `owner` or
`admin`; defaults to `owner`. - `created_at` --- timestamp. - Unique
constraint on `(user_id, wedding_id)`.

This supports one user managing multiple weddings and multiple admins
managing one wedding.

### Table: `rsvps`

Purpose: store guest responses for all weddings, with strict per-wedding
access controls.

Proposed columns: - `id` --- UUID primary key. - `wedding_id` ---
required foreign key to `weddings(id)`. - `name` --- required guest
name. - `email` --- optional. - `phone` --- optional. - `attending` ---
required boolean. - `number_of_guests` --- non-negative integer, default
0; intended to count additional guests, not the submitting guest. -
`guest_names` --- optional text for additional guest names (may be
normalised into a separate table later if needed). - `message` ---
optional message to the couple. - `created_at` --- timestamp. -
`updated_at` --- timestamp.

### Indexes and timestamp triggers

The initial SQL also creates indexes for: - `weddings.slug` -
`wedding_admins.user_id` - `wedding_admins.wedding_id` -
`rsvps.wedding_id` - `rsvps.created_at`

A shared `update_updated_at()` trigger function automatically updates
`updated_at` on changes to `weddings` and `rsvps`.

## 7. Database and application security

Security is a core requirement, not a later enhancement.

### Row Level Security

Enable RLS on all tables exposed through the Supabase API, and write
explicit policies. Also review table grants; RLS policies and SQL
privileges work together.

Intended access rules: - A user can read/update their own profile
only. - A wedding admin can read/manage only weddings linked to their
user ID in `wedding_admins`. - A wedding admin can read/manage RSVP rows
only when the RSVP's `wedding_id` is one they administer. - Public
visitors must not be able to select/read RSVP rows. - Public visitors
must not be able to access the private dashboard or other couples'
data. - Do not allow a client to choose an arbitrary wedding ID and
thereby gain access to that wedding's data.

Use policies that derive the permitted wedding IDs from the
authenticated user's `wedding_admins` records. Avoid circular or
recursively evaluated RLS policies; design and test helper functions
carefully if needed.

### Public RSVP submission architecture

Preferred flow:

``` text
Guest browser
    |
    v
Public wedding page / RSVP form
    |
    v
Next.js server/API route
    |
    v
Validate wedding slug, fields, and request
    |
    v
Supabase database
```

Do not expose the Supabase service-role key in browser code. If a
server-side service-role key is used for public RSVP insertion, it must
remain server-only and the route must validate input, resolve the
wedding from its slug, constrain the inserted `wedding_id`, and include
appropriate anti-spam/rate-limiting protections. Never trust a
`wedding_id` supplied by the browser without verifying it against the
requested wedding.

For admin dashboard access, use Supabase Auth and RLS with the user's
authenticated session. Do not use the service-role key for ordinary
admin reads.

### Authentication

Initial approach: - Supabase Auth email/password. - Wedding admins have
accounts. - Guests do not need accounts to submit an RSVP. - A database
trigger creates a `profiles` row when a new Auth user is created.

The proposed profile trigger uses `auth.users` metadata field
`full_name` to populate `profiles.full_name`. Test it with a new user
and handle profile creation safely.

## 8. Admin dashboard requirements

Each couple gets a private dashboard for their wedding.

Initial dashboard: - Total RSVP responses. - Number of attending
responses. - Number of declined responses. - Additional guest count. -
Expected total attendance. - Guest list with name, attendance status,
additional guest count, whether they are the bride or groom's guest, and submission date. - CSV export (Excel export
can be added).

The dashboard should identify the wedding through the authenticated
admin relationship and/or a safe wedding-specific route. The couple
should not need to manually enter a database ID.

Potential later features: - Search/filter guest list. - Edit or delete
RSVP records. - RSVP editing links for guests. - Multiple admins. -
Check-in/QR codes. - Seating arrangements. - WhatsApp/email reminders. -
Platform-owner overview of all client weddings.

## 9. Current implementation status

Completed: - Supabase project creation was the first setup step. -
Initial SQL has been run successfully (user confirmed the tables were
created). - Tables created: `profiles`, `weddings`, `wedding_admins`,
`rsvps`. - Foreign keys, constraints, indexes, and `updated_at` triggers
are included in the initial SQL.

Not yet completed: - Confirm/configure Supabase Email Auth settings. -
Create/test an Auth user. - Add the `handle_new_user()` trigger to
create profiles automatically. - Enable RLS on the relevant tables. -
Create and test RLS policies and grants. - Build the Next.js
application. - Build the public wedding page and RSVP API route. - Build
the authenticated admin dashboard. - Implement guest-list export. - Add
deployment and production testing.

**Important:** The tables currently exist, but the platform is not yet
secure or production-ready. Do not expose guest data or launch public
RSVP collection until RLS, grants, server-side validation, and access
tests are complete.

## 10. Suggested implementation sequence

1.  Verify the existing Supabase tables, constraints, indexes, and
    triggers.
2.  Configure Supabase Auth (email/password).
3.  Add and test the automatic profile-creation trigger.
4.  Enable RLS and design table grants/policies.
5.  Create a test wedding and link a test admin through
    `wedding_admins`.
6.  Test that the admin can access only their wedding and its RSVPs.
7.  Test that an unauthenticated visitor cannot read RSVP data.
8.  Build the Next.js project and connect Supabase.
9.  Build the public wedding lookup/page using the wedding slug.
10. Build the server-side RSVP submission route with validation and
    anti-spam controls.
11. Build the private admin dashboard and attendance calculations.
12. Add CSV export.
13. Build and customise the wedding-site design.
14. Deploy to Vercel and run end-to-end, security, and mobile tests.

## 11. Development approach and constraints

-   Work in small, verifiable steps 
-   Explain each database/security concept before implementing it.
-   After each change, run the relevant SQL or application tests and
    verify the result before moving on.
-   keep tasks focused
-   Prioritise a secure, working MVP over optional features and visual
    polish.
-   Do not claim a feature is complete until it has been implemented and
    tested.


------------------------------------------------------------------------

**Guiding principle:** Build one reusable, secure platform that can host
many individually branded wedding websites. Keep the data in shared
relational tables, and enforce wedding-by-wedding isolation in the
database and application security---not by relying on couples to filter
records themselves.
