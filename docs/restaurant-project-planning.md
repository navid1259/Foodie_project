# Restaurant Review Platform — Planning baseline

Status: working draft; implementation may begin. Project name temporary. No fixed delivery deadline.

## Purpose and current state
The existing restaurant blog has approximately 3–4 static HTML/CSS pages with restaurant photographs and experiences. It has no backend, database, accounts or dynamic interactions. Content changes require source edits. The goal is to enable community contributions and easier content management while learning full-stack development, testing, Linux administration, networking and DevOps. The original source has not yet been inspected.

## Scope
Build a responsive web application with accounts, restaurant listings and submissions, reviews and overall ratings, favourites, administrative moderation and photo management, persistent storage, testing and self-hosting. Payments, delivery, reservations, private messaging and native mobile apps are outside current scope. Public deployment and automation follow a working local application.

## Stakeholders and actors
The owner/developer/system administrator/content administrator is Navid. Visitors and registered users are end users; restaurant owners and original contributors may be affected. Confirm permission to reuse original photographs and content before public release.

| Action | Guest | Registered user | Admin |
|---|---|---|---|
| Browse, search, view photos and reviews | Yes | Yes | Yes |
| Register/login | Yes | — | — |
| Logout, add restaurants, submit reviews | No | Yes | Yes |
| Edit/delete own reviews, manage own favourites | No | Yes | Yes |
| Edit/delete restaurants, moderate reviews | No | No | Yes |
| Upload/delete photos, access admin dashboard | No | No | Yes |

## Functional requirements
IDs below follow the latest working draft. Priorities are proposed implementation order, not removal of features.

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Register account | Must |
| FR-002 | Login | Must |
| FR-003 | Logout | Must |
| FR-004 | Enforce permissions | Must |
| FR-005 | View own profile | Should |
| FR-006 | Browse restaurants | Must |
| FR-007 | View restaurant details | Must |
| FR-008 | Registered users add restaurants | Must |
| FR-009 | Admin updates restaurants | Must |
| FR-010 | Admin deletes restaurants | Must |
| FR-011 | Search by name | Should |
| FR-012 | Filter by cuisine | Should |
| FR-013 | Submit reviews | Must |
| FR-014 | Overall rating 1–5 | Must |
| FR-015 | Edit own review | Must |
| FR-016 | Delete own review | Must |
| FR-017 | Calculate average rating | Must |
| FR-018 | Display review count | Must |
| FR-019 | Admin removes inappropriate reviews | Must |
| FR-020 | Multiple reviews per restaurant per user | Must |
| FR-021 | Add favourite | Should |
| FR-022 | Remove favourite | Should |
| FR-023 | View own favourites | Should |
| FR-024 | Prevent duplicate favourites | Must when enabled |
| FR-025 | View restaurant photographs | Must |
| FR-026 | Admin uploads photographs | Should |
| FR-027 | Admin deletes photographs | Should |
| FR-028 | Validate upload type and size | Must when enabled |
| FR-029 | Admin dashboard | Should |
| FR-030 | Admin manages restaurant content | Must (interface may follow) |
| FR-031 | Admin moderates reviews | Must (interface may follow) |
| FR-032 | Prevent duplicate restaurant listings | Must |
| FR-033 | Display review author and publication date | Must |
| FR-034 | Support multiple photos per restaurant | Should |

## Non-functional requirements
- NFR-001: Secure password hashing.
- NFR-002: Server-side authorization, including ownership checks.
- NFR-003: Validate input on backend; safely render user content to prevent XSS.
- NFR-004: Parameterized SQL queries.
- NFR-005: HTTPS before public access.
- NFR-006: Desktop and mobile usability.
- NFR-007: Meaningful errors without exposing secrets.
- NFR-008: Automatic backend restart after unexpected process failure.
- NFR-009: Daily database backups in deployed environment.
- NFR-010: Verify restoration.
- NFR-011: Proposed local API response target under one second under light load; test conditions TBD.
- NFR-012: Modular backend.
- NFR-013: Automated tests for critical functionality.
- NFR-014: Application error logging.
- NFR-015: Installation and deployment documentation.
- NFR-016: Secrets outside source code; least-privilege server and database accounts.
- NFR-017: Rate limiting and CSRF protection where applicable before public access.

## Business rules (working draft)
- Only authenticated users contribute; only administrators edit/delete restaurant records and manage photos.
- Reviews combine a comment and overall integer rating 1–5. Multiple reviews for separate visits are allowed. Users edit/delete their own reviews; administrators may remove inappropriate reviews.
- A favourite is unique per user and restaurant.
- Restaurant duplicates should be checked by name and address; exact normalization rules TBD.
- Account email uniqueness, field lengths, deletion behavior, moderation policy and upload limits will be decided when implementing relevant features.

## Proposed technical direction
Reuse HTML/CSS and add vanilla JavaScript as needed. Node.js, TypeScript, Express, PostgreSQL with pg and parameterized SQL. Modular monolith; sessions with secure cookies and production session store; password hashing using Argon2 or bcrypt. Vitest/Supertest proposed. Git/GitHub. Debian, Nginx, systemd, SSH, firewall, backups and timers. Cloudflare Tunnel is a possible public access option, not yet selected. Docker and CI/CD after manual deployment.

Conceptual entities: User, Restaurant, Review, Favourite, Photograph. Final schema and API contracts will be designed feature by feature.

## Constraints, risks and success
One developer, initial free-time learning period (not deadline), Intel i5 8th generation, 8 GB RAM, 128 GB storage, Wi-Fi only. Debian wireless compatibility and network reachability are unverified. Mitigate data loss with backups, public abuse with authorization/moderation and security controls, and complexity with incremental implementation.

Success: demonstrate working local application with persistent data, correct permissions, tested core functionality, Debian deployment and recovery; independently explain implementation decisions. Public hosting follows security verification. Portfolio documentation should reflect only completed work.

## Implementation sequence
1. Inspect original frontend and establish Git baseline.
2. Set up Node.js/TypeScript/Express development environment.
3. Build first vertical slice: restaurant listing API and frontend integration, then persistent database storage.
4. Add authentication, restaurant submissions, reviews, favourites and administration incrementally, with tests.
5. Deploy locally on Debian; verify backups and security; then evaluate public access and automation.

Detailed ERD, API contracts, use cases and architecture decisions are deferred until relevant implementation steps, not finalized here.
