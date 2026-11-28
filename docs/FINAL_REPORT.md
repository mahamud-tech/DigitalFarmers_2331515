 
Independent University, Bangladesh
CSE309 Web Application & Internet

Final Project Submission Report
Submitted by:
Name: Mahamud Hasan
Student ID: 2331515
Section: 06

Project Title: DigitalFarmers — Multi-User RBAC & Agricultural Cooperative Platform
Vercel URL: https://digital-farmers-2331515-5falj8ytp-mahamud-tech.vercel.app/login
GitHub Repository: https://github.com/mahamud-tech/DigitalFarmers_2331515

Submitted To:
Sayef Reyadh
Adjunct Lecturer
Department of Computer Science & Engineering
Independent University, Bangladesh

Semester: Autumn 2026
Date of Submission: 28/11/26



Table of Contents
Section	Page
1. Executive Summary	3
   1.1 Project Overview	3
   1.2 What Was Built Since the Mid Assessment	3
   1.3 Live Links	3
Part A. Product Requirements (PRD)	4
   A1. Problem Statement	4
   A2. Users and Roles	4
   A3. Goals and Success Measures	4
   A4. Scope and Non-Goals	5
   A5. User Stories	5
Part B. Software Requirements (SRS)	6
   B1. Introduction	6
   B2. Functional Requirements	6
   B3. Non-Functional Requirements	8
   B4. Roles and Permission Matrix	9
   B5. Use Cases	10
   B6. Acceptance Criteria	12
   B7. Traceability Matrix	12
Part C. Technical Design (TDD)	14
   C1. Technology Stack	14
   C2. System Architecture	14
   C3. Backend and Frontend Structure	15
   C4. Data Model	16
   C5. API Design	18
   C6. JWT Authentication Design	19
   C7. RBAC Design	20
   C8. Admin Dashboard Design	21
   C9. Security Design and Threats	22
   C10. Deployment on Vercel	23
   C11. Testing	23
Part D. Evidence: Screenshots of the Running Application	25
   D1. User Side (S1–S6)	25
   D2. Security Behaviour (S7–S9)	26
   D3. Admin Dashboard (S10–S17)	27
   D4. Deployment (S18–S20)	28
   D5. Tests (S21)	29
Part E. Project Management and Conclusion	30
   E1. How to Run and Test	30
   E2. GitHub Work	31
   E3. Limitations	31
   E4. Future Work	31
   E5. Sources, Libraries and Tools	32
Appendix. Test Accounts and Video Demo	33

List of Figures, Tables, and Screenshots
Item ID	Caption / Description	Location
Figure 1	Use Case Diagram for DigitalFarmers Actors and Core Use Cases	Part B (B5)
Figure 2	System Architecture and Token/Cookie Flow Diagram	Part C (C2)
Figure 3	Entity-Relationship (ER) Diagram of DigitalFarmers Database	Part C (C4)
Figure 4	JWT Authentication, Refresh Rotation, and Logout Sequence Diagram	Part C (C6)
Figure 5	Server-Side Request Authorization Pipeline Flowchart	Part C (C7)
Figure 6	Admin Dashboard Navigation and API Endpoint Mapping	Part C (C8)
Figure 7	Production Deployment Layout across Vercel, Render, and Supabase	Part C (C10)
Table 1	Live Project Links and Deployment Endpoints	Section 1.3
Table 2	System Users and Role Responsibilities	Part A (A2)
Table 3	Product Goals and Measurable Success Criteria	Part A (A3)
Table 4	User Stories Across Visitor, User, Group Member/Owner, and Admin	Part A (A5)
Table 5	Functional Requirements — Authentication & Session Security (FR-AUTH)	Part B (B2)
Table 6	Functional Requirements — Role-Based Access Control & Ownership (FR-RBAC)	Part B (B2)
Table 7	Functional Requirements — Admin Dashboard & Moderation (FR-ADM)	Part B (B2)
Table 8	Functional Requirements — Domain Features: Crop Listings & Groups (FR-DOMAIN)	Part B (B2)
Table 9	Non-Functional Requirements (NFR)	Part B (B3)
Table 10	Endpoint Groups by Roles Permission Matrix	Part B (B4)
Table 11	Group-Level Granular Permission Matrix	Part B (B4)
Table 12	Administrator Safety and Governance Rules	Part B (B4)
Table 13	Detailed Use Case Specifications (UC-01 to UC-06)	Part B (B5)
Table 14	Acceptance Criteria (Given / When / Then)	Part B (B6)
Table 15	End-to-End Requirement Traceability Matrix	Part B (B7)
Table 16	Technology Stack and Architectural Rationale	Part C (C1)
Table 17–21	Database Schema Tables (users, sessions, groups, group_members, crops, audit_logs)	Part C (C4)
Table 22	Complete REST API Endpoint Specification	Part C (C5)
Table 23	JWT Access Token Claims Specification	Part C (C6)
Table 24	Admin Dashboard Views, Filters, Actions, and Audit Events	Part C (C8)
Table 25	Security Threat Model and Mitigation Mapping	Part C (C9)
Table 26	Production Environment Variables Reference	Part C (C10)
Table 27	Automated and Live Verification Test Results	Part C (C11)
Table 28	GitHub Issues, Pull Requests, and Deliverables	Part E (E2)
Table 29	Sources, Libraries, Frameworks, and Tools	Part E (E5)
Table 30	Demo Test Accounts and Mixed-Permission Group Setup (PDF Only)	Appendix
S1 – S21	Running Application Screenshots (User, Security, Admin, Deployment, Tests)	Part D (D1–D5)

 
1. Executive Summary
1.1 Project Overview
DigitalFarmers is a full-stack, multi-user agricultural marketplace and cooperative crop management platform built for independent farmers, agricultural cooperatives, regional buyers, and platform administrators in Bangladesh. The system enables farmers to register, manage private and cooperative crop inventory listings (covering crop name, category, quantity in kilograms, price per kilogram in BDT, district, and availability status), and collaborate inside farmer groups with granular member-level permissions while giving administrators centralized moderation, security monitoring, and audit oversight. Technology stack: React with TypeScript (frontend), FastAPI in Python (backend), PostgreSQL on Supabase (database), and Vercel (production hosting).
1.2 What Was Built Since the Mid Assessment
•	JWT authentication with refresh and logout: Implemented stateless short-lived JWT access tokens (HS256, 15-minute lifetime) paired with SHA-256 peppered httpOnly refresh token rotation (df_refresh_token) and server-side session revocation in PostgreSQL.
•	Role-based access control (roles, ownership, group permissions): Built a centralized server-side authorization module (rbac.py) enforcing global roles (user, admin), strict record ownership filtering, and per-group granular permissions (can_create, can_edit, can_assign, and owner-only actions).
•	Admin dashboard (users, content, activity log, security view, exports): Delivered a multi-tab Admin Dashboard featuring platform overview statistics, searchable/paginated user management, single and bulk ban/unban workflows, role assignment, session revocation, crop/group content moderation, filtered audit activity logs, security monitoring, and CSV exports.
•	Audit logging, brute-force protection, deployment on Vercel: Added HMAC-SHA256 password peppering combined with Argon2id hashing, progressive brute-force login lockouts (5 failed attempts triggering a 15-minute lock), append-only audit logging, and live production deployment on Vercel.
1.3 Live Links
Table 1: Live Project Links and Deployment Endpoints
Resource	URL / Reference	Notes
GitHub Repository	https://github.com/mahamud-tech/DigitalFarmers_2331515	Full source code, tests, and docs/FINAL_REPORT.md
Vercel Frontend	: https://digital-farmers-2331515-5falj8ytp-mahamud-tech.vercel.app/login	Production React + TypeScript Single Page Application
Production API Base	https://digitalfarmers-2331515-1.onrender.com	FastAPI REST API backend
Interactive API Docs	https://digitalfarmers-api.vercel.app/docs	Auto-generated OpenAPI / Swagger UI documentation
 
Part A. Product Requirements (PRD)
A1. Problem Statement
Smallholder farmers and local agricultural cooperatives across Bangladesh frequently manage harvest inventories, wholesale pricing, and multi-farm supply coordination through informal phone calls, handwritten notebooks, and unverified social media posts. Because records are scattered and lack structured access controls, individual farmers struggle to track accurate stock quantities across districts, while cooperative group leaders cannot safely delegate listing updates to field coordinators without risking accidental deletion or unauthorized modification of shared records.
This fragmentation creates financial losses from mispriced produce, duplicate or stale crop entries, and disputes over who altered cooperative inventory records. Furthermore, without verifiable user identity, moderation controls, or an audit trail of account actions, marketplace operators cannot prevent spam listings or hold compromised accounts accountable. A structured, role-enforced platform is needed so farmers retain strict ownership of their personal listings, cooperative teams collaborate under explicit per-member permissions, and administrators maintain platform integrity.
A2. Users and Roles
Table 2: System Users and Role Responsibilities
Role	Who They Are	Main Tasks	What They Must Never Be Able to Do
Visitor	Unauthenticated public user visiting the web application	View the landing, login, and registration pages; submit a new account registration or sign-in request.	Read, create, edit, or delete any user's crop listings, groups, sessions, or admin endpoints.
User	Authenticated standard farmer or agricultural buyer (role = 'user')	Manage own profile and password; create, view, update, and delete own crop listings; view and revoke own active login sessions; create new farmer groups.	Read or modify another user's private crop listings; access any /api/admin/* endpoint; ban users or change roles.
Group Member	Authenticated user added to a cooperative group by a group owner	View shared group details and group crop listings; create crops (if can_create), edit group crops (if can_edit), or assign crops (if can_assign).	Perform group actions lacking explicit permission flags; add/remove members, edit permissions, or delete the group.
Group Owner	Authenticated user who created a cooperative group (owner_id)	All Group Member capabilities plus adding/removing members, toggling member permissions (can_create, can_edit, can_assign), and deleting the group.	Modify or delete groups owned by other users; bypass system-wide account bans or access admin endpoints.
Admin	Platform moderator and security administrator (role = 'admin')	View system overview metrics; search/filter users; ban/unban users (single/bulk); promote/demote user roles; revoke user sessions; moderate crops/groups; inspect audit logs and security metrics; export CSVs.	Ban themselves, demote their own admin role, or ban/demote another administrator; bypass audit logging.

A3. Goals and Success Measures
Table 3: Product Goals and Measurable Success Criteria
Goal ID	Product / Security Goal	Measurable Success Criterion
G-01	Strict Data Isolation Between Users	100% of unauthorized cross-user read, update, or delete requests on private crop records are rejected with HTTP 403 or filtered out of query results (verified by automated tests).
G-02	Short-Lived, Revocable Session Security	Access tokens expire within 15 minutes (900 seconds), refresh tokens rotate on every /api/auth/refresh call, and banned or logged-out sessions fail on the very next request (HTTP 401/403).
G-03	Granular Cooperative Group Delegation	Group owners can independently toggle can_create, can_edit, and can_assign per member, and unauthorized actions by a member return HTTP 403 within < 200 ms.
G-04	Brute-Force Credential Protection	5 consecutive failed login attempts on an account automatically lock authentication for 15 minutes (HTTP 429) and record a failed_login event in audit_logs.
G-05	Complete Administrative Auditability	100% of sensitive mutations (login, logout, password change, ban/unban, role change, bulk actions, content moderation) write a timestamped record to audit_logs searchable by admin filters.

A4. Scope and Non-Goals
In Scope
•	Authentication & Session Management: Password-based registration and login with HMAC-SHA256 peppering and Argon2id hashing, short-lived JWT access tokens, httpOnly refresh token cookies with rotation, multi-device session listing/revocation, profile updates, and brute-force lockout.
•	RBAC & Ownership Enforcement: Server-side enforcement of user and admin roles, owner-scoped crop CRUD operations, cooperative farmer groups, and per-member permissions (can_create, can_edit, can_assign, owner-only controls).
•	Admin Dashboard & Audit Logging: Overview KPIs, user search/filtering/pagination, user detail inspection, single and bulk ban/unban, role changes, force session revocation, crop/group moderation, filtered audit activity logs, security threat summary, and filtered CSV exports.
•	Production Hosting: Full-stack deployment on Vercel (React + TypeScript SPA and FastAPI backend) connected to managed PostgreSQL on Supabase.
Out of Scope
•	Online Payment Processing: Third-party payment gateway integration (bKash/SSLCOMMERZ) and escrow settlement were excluded to keep focus on core authorization, RBAC, and marketplace inventory integrity.
•	External OAuth / SMS Gateways: SMS OTP verification and third-party OAuth providers were excluded to prevent external API rate-limit dependencies during automated testing and evaluation.
•	Real-Time WebSocket Messaging: Live WebSocket chat between buyers and farmers was omitted in favor of structured group crop assignment and contact metadata.
Assumptions and Constraints
•	Browser Support: Users access the platform via modern desktop or mobile browsers (Chrome, Firefox, Edge, Safari) with JavaScript and cookies enabled.
•	Serverless Hosting Constraint: Serverless function execution on Vercel requires stateless API handlers where all session, lockout, and audit states persist in PostgreSQL.
•	Security Compliance: All credentials, JWT secrets, peppers, and database keys must reside strictly in environment variables and never in source control.
A5. User Stories
Table 4: User Stories Across Visitor, User, Group Member/Owner, and Admin
ID	Role	User Story (As a ... I want ... so that ...)
US-01	Visitor	As a Visitor, I want to register an account with my email, full name, district, and strong password so that I can access the marketplace as a farmer.
US-02	User	As a User, I want to log in securely and stay signed in seamlessly across page reloads via httpOnly refresh cookies so that my session is both convenient and XSS-resistant.
US-03	User	As a User, I want to view all my active login sessions and revoke any unfamiliar session so that I can protect my account if I forget to log out on a shared device.
US-04	User	As a User, I want to create, update, and delete my own crop listings so that buyers see accurate harvest quantities and prices.
US-05	User	As a User, I want my private crop listings to be hidden and blocked from modification by other standard users so that competitors cannot alter my inventory.
US-06	Group Owner	As a Group Owner, I want to create a cooperative farmer group, invite members, and toggle their create, edit, and assign permissions so that I can delegate work safely.
US-07	Group Member	As a Group Member with edit permission, I want to update shared group crop prices and quantities while being prevented from deleting the group so that team collaboration stays controlled.
US-08	Admin	As an Admin, I want to search and filter users by role or ban status and ban disruptive accounts with a documented reason so that platform abuse is stopped immediately.
US-09	Admin	As an Admin, I want to perform bulk ban/unban or bulk moderation actions and see exact counts of affected and skipped records so that I can moderate efficiently while protecting admin accounts.
US-10	Admin	As an Admin, I want to filter the audit activity log, inspect failed login attempts by IP and account, and export CSV reports so that I can investigate security incidents.

 
Part B. Software Requirements (SRS)
B1. Introduction
This Software Requirements Specification (SRS) defines the verifiable functional requirements, non-functional constraints, role permission matrices, use cases, acceptance criteria, and requirement traceability for DigitalFarmers. Intended readers include the course instructor (Sayef Reyadh), teaching assistants evaluating the implementation, and developers maintaining the codebase.
Table 4A: Core Security and Domain Definitions
Term	Definition in DigitalFarmers
JWT	JSON Web Token (RFC 7519) signed with HS256 carrying stateless identity and role claims.
Access Token	Short-lived (15-minute) JWT stored only in frontend JavaScript memory and sent via Authorization: Bearer header.
Refresh Token	Cryptographically random 32-byte opaque token stored in an httpOnly cookie (df_refresh_token) and persisted as a peppered SHA-256 hash in PostgreSQL.
RBAC	Role-Based Access Control governing endpoint and resource access by role, record ownership, and group permissions.
Role	System-wide privilege tier assigned to a user account: either 'user' or 'admin'.
Permission	Fine-grained capability constant (e.g., crops:create, admin:ban) or group-level flag (can_create, can_edit, can_assign).
Audit Log	Append-only PostgreSQL table (audit_logs) recording actor, action, target, IP address, and metadata for security events.

References: RFC 7519 (JSON Web Token), OWASP Application Security Verification Standard (ASVS v4.0), OWASP Cheat Sheet Series (Authentication & Session Management), FastAPI Official Documentation, and React TypeScript Documentation.
B2. Functional Requirements
Table 5: Functional Requirements — Authentication & Session Security (FR-AUTH)
Req ID	Requirement Specification
FR-AUTH-01	The system shall allow a visitor to register a new account via POST /api/auth/register by providing a unique email, full name, district, and password of at least 8 characters.
FR-AUTH-02	The system shall apply a server-side HMAC-SHA256 pepper (PASSWORD_PEPPER) and Argon2id password hashing before persisting any password in the database.
FR-AUTH-03	The system shall authenticate users via POST /api/auth/login and issue a signed HS256 JWT access token with a 15-minute lifetime containing sub, email, role, iat, and exp claims.
FR-AUTH-04	The system shall issue a random refresh token in an httpOnly, SameSite=Lax cookie (df_refresh_token) with a 7-day expiry and store its peppered SHA-256 hash in the sessions table.
FR-AUTH-05	The system shall rotate refresh tokens on POST /api/auth/refresh by revoking the old session record, issuing a new access token and refresh cookie, and rejecting reused revoked tokens with HTTP 401.
FR-AUTH-06	The system shall terminate the active session on POST /api/auth/logout by marking the session revoked in PostgreSQL and clearing the df_refresh_token cookie.
FR-AUTH-07	The system shall allow an authenticated user to list all active sessions via GET /api/auth/sessions and revoke any individual session via DELETE /api/auth/sessions/{session_id}.
FR-AUTH-08	The system shall lock an account for 15 minutes (HTTP 429) after 5 consecutive failed login attempts and reset the counter upon successful authentication.
FR-AUTH-09	The system shall allow an authenticated user to update their full name and district via PUT /api/auth/profile.
FR-AUTH-10	The system shall allow an authenticated user to change their password via POST /api/auth/change-password only after verifying their current password, revoking other active sessions upon success.

Table 6: Functional Requirements — Role-Based Access Control & Ownership (FR-RBAC)
Req ID	Requirement Specification
FR-RBAC-01	The system shall assign every newly registered account the default role 'user' and validate roles ('user' or 'admin') on every protected request via server-side dependencies.
FR-RBAC-02	The system shall enforce all authorization rules on the FastAPI backend using get_current_user, require_role, and require_permission regardless of frontend UI state.
FR-RBAC-03	The system shall enforce personal crop ownership by filtering non-admin queries by owner_id and rejecting cross-user read, update, or delete attempts with HTTP 403.
FR-RBAC-04	The system shall enforce group-level permissions (can_create, can_edit, can_assign) via verify_group_permission before allowing a group member to create, modify, or assign group crops.
FR-RBAC-05	The system shall restrict group membership addition, permission updates, member removal, and group deletion exclusively to the group's owner_id.
FR-RBAC-06	The system shall prevent any administrator from banning themselves, demoting their own role, or banning/demoting another administrator via enforce_admin_target_safety (HTTP 403).
FR-RBAC-07	The system shall check the user's current is_banned flag from PostgreSQL on every authenticated request in get_current_user and immediately reject banned users with HTTP 403.

Table 7: Functional Requirements — Admin Dashboard & Moderation (FR-ADM)
Req ID	Requirement Specification
FR-ADM-01	The system shall provide platform summary statistics (total users, active sessions, banned users, total crops, total groups, recent failed logins) via GET /api/admin/overview.
FR-ADM-02	The system shall allow administrators to list users with search (name/email), role filter, ban status filter, and pagination via GET /api/admin/users.
FR-ADM-03	The system shall allow administrators to inspect a user's full profile, active sessions, and recent audit activity via GET /api/admin/users/{user_id}.
FR-ADM-04	The system shall allow administrators to ban a user with a mandatory reason via POST /api/admin/users/{user_id}/ban (revoking all active sessions) and unban via POST /api/admin/users/{user_id}/unban.
FR-ADM-05	The system shall allow administrators to promote or demote eligible standard users via POST /api/admin/users/{user_id}/role while logging the role transition.
FR-ADM-06	The system shall allow administrators to force-revoke any user session via POST /api/admin/sessions/{session_id}/revoke.
FR-ADM-07	The system shall support bulk user ban/unban (POST /api/admin/users/bulk-ban) and bulk content moderation, returning exact counts of affected and skipped records.
FR-ADM-08	The system shall allow administrators to search, filter, and moderate (edit/delete) any crop listing or cooperative group across the platform.
FR-ADM-09	The system shall allow administrators to query audit_logs with filters for action type, actor, target, and date range via GET /api/admin/audit-logs.
FR-ADM-10	The system shall expose aggregated failed login counts by IP address and target account, locked accounts, and recent security events via GET /api/admin/security.
FR-ADM-11	The system shall allow administrators to export filtered users, crops, and audit logs as downloadable CSV files.

Table 8: Functional Requirements — Domain Features: Crop Listings & Groups (FR-DOM)
Req ID	Requirement Specification
FR-DOM-01	The system shall allow authenticated users to create personal or group-associated crop listings specifying crop_name, category, quantity_kg, price_per_kg, district, and status.
FR-DOM-02	The system shall allow authenticated users to list, search, and filter their accessible personal and group crop listings via GET /api/crops.
FR-DOM-03	The system shall allow authorized owners or permitted group members to update crop attributes via PUT /api/crops/{crop_id} and delete listings via DELETE /api/crops/{crop_id}.
FR-DOM-04	The system shall allow authenticated users to create cooperative farmer groups via POST /api/groups, automatically assigning the creator as group owner.
FR-DOM-05	The system shall allow group owners to add members by email, update member permission flags (can_create, can_edit, can_assign), and assign group crops to members.

B3. Non-Functional Requirements
Table 9: Non-Functional Requirements (NFR)
NFR ID	Category	Measurable Requirement
NFR-SEC-01	Security — Secrets	All secrets (JWT_SECRET_KEY, PASSWORD_PEPPER, SUPABASE_SERVICE_ROLE_KEY) shall be loaded exclusively from environment variables with zero hardcoded secrets in Git.
NFR-SEC-02	Security — Error Opacity	Authentication failures for unknown emails and wrong passwords shall return identical generic HTTP 401 messages ('Invalid email or password') to prevent account enumeration.
NFR-PERF-01	Performance — Pagination & Latency	All list endpoints (/api/crops, /api/admin/users, /api/admin/audit-logs) shall enforce bounded pagination (default 20, max 100 items) and respond in < 300 ms under normal load.
NFR-USE-01	Usability — Feedback & Layout	The React frontend shall provide responsive layouts across desktop and mobile viewports and display explicit loading spinners and actionable error banners on every form.
NFR-REL-01	Reliability — Persistence	All user accounts, sessions, lockout counters, crop listings, groups, and audit logs shall persist in Supabase PostgreSQL across server restarts and cold starts.
NFR-MNT-01	Maintainability — Modularity & Tests	All RBAC guards shall reside in a single module (backend/rbac.py) verified by an automated pytest suite covering authentication, ownership, group permissions, and admin rules.

B4. Roles and Permission Matrix
Table 10: Endpoint Groups by Roles Permission Matrix
Endpoint Group	Visitor	User	Group Member	Group Owner	Admin
POST /api/auth/register, /login	Yes	Yes	Yes	Yes	Yes
POST /api/auth/refresh, /logout	Cookie	Yes	Yes	Yes	Yes
GET/PUT /api/auth/me, /profile, /sessions	No	Own	Own	Own	Own
GET/POST /api/crops (Personal)	No	Own	Own	Own	Yes (All)
PUT/DELETE /api/crops/{id} (Personal)	No	Own	Own	Own	Yes (All)
POST /api/groups	No	Yes	Yes	Yes	Yes
GET /api/groups/{id} & Group Crops	No	No	Yes (Member)	Yes (Owner)	Yes (All)
POST/PUT Group Crops	No	No	If Permitted	Yes	Yes (All)
POST/PUT/DELETE Group Members & Group	No	No	No	Own Group	Moderation
GET/POST /api/admin/* (All Admin Routes)	No	No	No	No	Yes

Table 11: Group-Level Granular Permission Matrix
Group Action / Capability	can_create = True	can_edit = True	can_assign = True	Group Owner Only
View group details & member list	Allowed (all members)	Allowed (all members)	Allowed (all members)	Allowed
Create new crop listing inside group	Allowed	Denied (403)	Denied (403)	Allowed
Edit existing group crop listing	Denied (403)	Allowed	Denied (403)	Allowed
Assign group crop to a member	Denied (403)	Denied (403)	Allowed	Allowed
Add or remove group members	Denied (403)	Denied (403)	Denied (403)	Allowed
Modify member permission flags	Denied (403)	Denied (403)	Denied (403)	Allowed
Delete the cooperative group	Denied (403)	Denied (403)	Denied (403)	Allowed

Table 12: Administrator Safety and Governance Rules
Governance Rule	Rule Enforcement in DigitalFarmers
Self-Ban Prevention	An administrator cannot ban their own account (enforce_admin_target_safety returns HTTP 403).
Self-Role-Change Prevention	An administrator cannot demote or alter their own role (returns HTTP 403).
Peer-Admin Protection	An administrator cannot ban or demote another administrator account (returns HTTP 403).
Bulk Action Skipping	During bulk ban/unban, the current admin and any peer admins in user_ids are safely skipped and counted in skipped_count.
System Admin Rights Inside Groups	System admins have no automatic member mutation rights inside user groups via user routes; they moderate groups solely through /api/admin/* endpoints with audit logging.
B5. Use Cases

 
Figure 1: Use Case Diagram showing system actors and primary use cases
Table 13: Detailed Use Case Specifications (UC-01 to UC-06)
UC ID & Name	Actor	Preconditions	Main Flow	Alternative / Error Flows	Postconditions
UC-01: Log In and Refresh	Visitor / User	User has a registered, unbanned account.	1. User submits email & password to POST /api/auth/login.
2. Server verifies peppered Argon2 hash.
3. Server creates session row, returns JWT access token and sets httpOnly cookie.
4. On 401 expiry, client calls POST /api/auth/refresh to rotate cookie and obtain new JWT.	Wrong password increments failed attempts (401); 5th failure locks account for 15 min (429); banned user gets 403; revoked refresh token gets 401.	Authenticated session active in memory and PostgreSQL; login logged in audit_logs.
UC-02: Create a Crop Record	User / Permitted Group Member	Actor is authenticated with valid JWT and not banned.	1. Actor submits crop details to POST /api/crops.
2. get_current_user validates JWT and session.
3. If group_id is provided, verify_group_permission checks can_create.
4. Server inserts crop row with owner_id and writes audit log.	Missing/expired JWT returns 401; non-member or member without can_create gets 403; invalid payload returns 422.	New crop record stored in crops table and visible to authorized users.
UC-03: Change Member Permissions	Group Owner	Actor is authenticated and is owner_id of the target group.	1. Owner toggles can_create, can_edit, or can_assign for a member.
2. Client sends PUT /api/groups/{group_id}/members/{user_id}.
3. Backend verifies current_user.id == group.owner_id.
4. Server updates group_members flags and writes audit log.	Non-owner member or outsider attempting update receives HTTP 403; nonexistent member returns 404.	Member permissions updated immediately in database for subsequent requests.
UC-04: Denied Unauthorized Action	User / Group Member	Actor is logged in with valid JWT.	1. Actor requests PUT /api/crops/{other_id} or GET /api/admin/users.
2. Backend runs ownership check or require_role(ROLE_ADMIN).
3. Check fails and raises HTTPException(403).
4. Frontend displays access denied banner.	If token was tampered with or expired, server rejects earlier at get_current_user with HTTP 401.	Target resource remains unmodified; authorization denial enforced.
UC-05: Ban a User	Admin	Admin is logged in; target is a standard user (not self or peer admin).	1. Admin enters ban reason and submits POST /api/admin/users/{id}/ban.
2. require_role(ROLE_ADMIN) and enforce_admin_target_safety pass.
3. Server sets is_banned=True, revokes all target sessions, and logs 'ban' in audit_logs.	Targeting self or another admin returns HTTP 403; non-admin caller gets HTTP 403.	Target user is blocked immediately on their very next API call (HTTP 403).
UC-06: Read the Audit Log	Admin	Admin is authenticated with role='admin'.	1. Admin opens Activity Log tab and sets action/actor/date filters.
2. Client calls GET /api/admin/audit-logs with query parameters.
3. Server queries audit_logs ordered by created_at DESC and returns paginated entries.	Standard user calling endpoint receives HTTP 403.	Admin views chronological, tamper-evident audit records.

B6. Acceptance Criteria
Table 14: Acceptance Criteria (Given / When / Then)
AC ID	Related Req	Given	When	Then
AC-01	FR-AUTH-03	A user holds an access token whose exp timestamp is in the past	The client sends GET /api/crops with that expired Bearer token	The API responds with HTTP 401 Unauthorized, triggering automatic refresh or logout.
AC-02	FR-AUTH-03	An attacker modifies the role claim in a JWT payload from 'user' to 'admin'	The client sends the tampered JWT to GET /api/admin/overview	Signature verification in decode_access_token fails and returns HTTP 401 Unauthorized.
AC-03	FR-RBAC-03	User A owns crop_id=10 and User B is another standard user	User B sends GET or PUT /api/crops/10	The backend denies access with HTTP 403 Forbidden and leaves crop_id=10 unchanged.
AC-04	FR-RBAC-04	User B is a group member with can_edit=False	User B sends PUT /api/crops/{group_crop_id}	verify_group_permission rejects the request with HTTP 403 Forbidden.
AC-05	FR-RBAC-07	User A has an active JWT and an Admin bans User A	User A makes their next API request before the JWT expires	get_current_user reads is_banned=True from PostgreSQL and returns HTTP 403 Forbidden.
AC-06	FR-RBAC-06	Admin 1 is authenticated and Admin 2 is another admin account	Admin 1 sends POST /api/admin/users/{admin2_id}/ban	enforce_admin_target_safety rejects the action with HTTP 403 Forbidden.
AC-07	FR-AUTH-08	A valid user account has 4 recorded failed login attempts	A 5th login request is submitted with an incorrect password	The server sets locked_until (+15 min) and returns HTTP 429 Too Many Requests.

B7. Traceability Matrix
Table 15: End-to-End Requirement Traceability Matrix
Req ID	Implementing Endpoint / Screen	Automated Test	Screenshot
FR-AUTH-01	POST /api/auth/register | RegisterPage.tsx	test_register_and_duplicate_email	S1
FR-AUTH-02	backend/security.py (hash_password, _apply_pepper)	test_password_pepper_and_argon2_hash	S1, S3
FR-AUTH-03	POST /api/auth/login | LoginPage.tsx	test_login_jwt_claims_and_expiry	S1, S7
FR-AUTH-04	POST /api/auth/login (_set_refresh_cookie)	test_refresh_cookie_httponly_set	S8
FR-AUTH-05	POST /api/auth/refresh | client.ts (refreshAccessToken)	test_refresh_rotation_and_reuse_rejected	S7, S8
FR-AUTH-06	POST /api/auth/logout | AuthContext.tsx (logout)	test_logout_revokes_session	S4
FR-AUTH-07	GET/DELETE /api/auth/sessions | ProfilePage.tsx	test_list_and_revoke_own_session	S4
FR-AUTH-08	POST /api/auth/login (locked_until check)	test_brute_force_lockout_after_5_failures	S16
FR-AUTH-09	PUT /api/auth/profile | ProfilePage.tsx	test_update_user_profile	S3
FR-AUTH-10	POST /api/auth/change-password | ProfilePage.tsx	test_change_password_rejects_wrong_current	S3
FR-RBAC-01	backend/rbac.py (get_current_user, require_role)	test_non_admin_blocked_from_admin_routes	S6
FR-RBAC-02	backend/rbac.py & main.py Depends(...)	test_tampered_jwt_rejected_401	S6, S7
FR-RBAC-03	GET/PUT/DELETE /api/crops | DashboardPage.tsx	test_user_cannot_read_or_edit_other_crop	S2, S6
FR-RBAC-04	backend/rbac.py (verify_group_permission)	test_group_permission_matrix_create_edit_assign	S5, S6
FR-RBAC-05	POST/PUT/DELETE /api/groups/{id}/members	test_only_group_owner_can_manage_members	S5, S6
FR-RBAC-06	backend/rbac.py (enforce_admin_target_safety)	test_admin_cannot_ban_self_or_peer_admin	S13
FR-RBAC-07	backend/rbac.py (get_current_user is_banned check)	test_banned_user_rejected_on_next_request	S9
FR-ADM-01	GET /api/admin/overview | AdminPage.tsx	test_admin_overview_metrics	S10
FR-ADM-02	GET /api/admin/users | AdminPage.tsx	test_admin_users_search_filter_pagination	S11
FR-ADM-03	GET /api/admin/users/{id} | AdminPage.tsx	test_admin_user_detail_sessions_activity	S12
FR-ADM-04	POST /api/admin/users/{id}/ban & /unban	test_admin_ban_and_unban_workflow	S13
FR-ADM-05	POST /api/admin/users/{id}/role | AdminPage.tsx	test_admin_promote_and_demote_user	S11
FR-ADM-06	POST /api/admin/sessions/{id}/revoke	test_admin_force_revoke_session	S12
FR-ADM-07	POST /api/admin/users/bulk-ban & bulk content	test_admin_bulk_ban_skips_admins	S14
FR-ADM-08	GET/PUT/DELETE /api/admin/crops & /groups	test_admin_content_moderation	S14
FR-ADM-09	GET /api/admin/audit-logs | AdminPage.tsx	test_admin_audit_log_filters	S15
FR-ADM-10	GET /api/admin/security | AdminPage.tsx	test_admin_security_summary_view	S16
FR-ADM-11	GET /api/admin/export/{resource}.csv	test_admin_csv_export_respects_filters	S17
FR-DOM-01..05	GET/POST/PUT/DELETE /api/crops & /api/groups	test_crop_and_group_crud_lifecycle	S2, S5

 
Part C. Technical Design (TDD)
C1. Technology Stack
Table 16: Technology Stack and Architectural Rationale
Component	Technology	Version	Reason for Choosing It
Frontend Framework	React + TypeScript	React 18.x / TS 5.x	Strong static typing for API payloads, auth state, and role-aware UI components.
Frontend Build & Routing	Vite + React Router DOM	Vite 5.x / RRD 6.x	Fast bundling, clean client-side route guards, and seamless Vercel static deployment.
UI Styling	Custom Modular CSS	CSS3	Lightweight, responsive layout with explicit loading, alert, and table states without bloat.
Backend Framework	FastAPI (Python)	FastAPI 0.115+ / Py 3.11	High-performance async routing, automatic Pydantic validation, and dependency-injected RBAC.
Database	PostgreSQL (Supabase)	PostgreSQL 15	ACID-compliant relational storage for users, sessions, foreign-key group permissions, and audit logs.
Database Access Layer	Supabase PostgREST / psycopg	supabase-py / httpx	Clean parameterized query helpers (sb_select, sb_insert, sb_update, sb_delete) preventing SQL injection.
Password Hashing	Argon2id + HMAC-SHA256 Pepper	argon2-cffi 23.x	Memory-hard password hashing combined with a secret server-side pepper against offline leaks.
JWT Library	PyJWT	PyJWT 2.9+	Standard RFC 7519 HS256 token encoding/decoding with strict expiration verification.
Automated Testing	Pytest + FastAPI TestClient	pytest 8.x	Fast in-process integration testing of every auth, RBAC, ownership, and admin endpoint.
Hosting	Vercel (Frontend & API)	Serverless / CDN	Zero-downtime Git deployments, HTTPS by default, and environment variable isolation.

C2. System Architecture

 
Figure 2: End-to-End System Architecture showing browser, Vercel frontend, FastAPI API, database, and audit log
Arrow Explanations (Two Sentences per Flow):
•	Arrow (1) Request + Access Token Header: The browser sends HTTPS requests carrying the short-lived JWT access token in the Authorization: Bearer header for protected API routes. Keeping the token in JavaScript memory instead of localStorage prevents persistent XSS token theft.
•	Arrow (2) Refresh Cookie Transmission: For /api/auth/refresh and /api/auth/logout, the browser automatically attaches the httpOnly df_refresh_token cookie via credentials: 'include'. JavaScript cannot read this cookie directly, mitigating cross-site scripting exposure.
•	Arrow (3) Response + Set-Cookie: The server returns structured JSON responses along with Set-Cookie headers when issuing, rotating, or clearing the refresh token. Error responses consistently return HTTP status codes (401, 403, 422, 429) with a detail message.
•	Arrow (4) Vercel API Routing: Vercel routes static SPA paths to the React bundle while forwarding /api/* requests to the FastAPI backend deployment. Strict CORS settings restrict cross-origin requests exclusively to the configured frontend origin.
•	Arrow (5) Database Queries & Mutations: FastAPI executes parameterized database operations against PostgreSQL to validate sessions, check ban status, filter records by owner_id, and enforce group permissions. Every query relies on bound parameters rather than string interpolation.
•	Arrow (6) Audit Log Persistence: Authentication attempts, session revocations, role changes, bans, and content moderation actions insert immutable records into audit_logs. Each audit entry captures the actor ID, action name, target resource, IP address, and timestamp.
C3. Backend and Frontend Structure
Backend Folder Tree (backend/)
backend/
|-- main.py              # FastAPI app initialization, CORS, cookie helpers, and all /api/* routes
|-- security.py          # PASSWORD_PEPPER HMAC, Argon2id hashing, JWT create/decode, audit logger
|-- rbac.py              # Role/permission constants, get_current_user, require_role, group & admin guards
|-- db.py                # Supabase/PostgreSQL client wrapper (sb_select, sb_insert, sb_update, sb_delete)
|-- schemas.py           # Pydantic v2 request/response models and input validation rules
|-- config.py            # Environment variable loading and validation (JWT_SECRET_KEY, PASSWORD_PEPPER)
|-- tests/               # Pytest automated integration suite covering auth, RBAC, groups, and admin
On the backend, main.py acts as the HTTP router and controller layer; security.py encapsulates cryptographic operations and audit log insertion; rbac.py centralizes all authentication and authorization dependencies; db.py serves as the repository layer encapsulating parameterized PostgreSQL queries; and schemas.py defines strict Pydantic input models to prevent over-posting.
Frontend Folder Tree (frontend/src/)
frontend/src/
|-- main.tsx             # React root entry point mounting App inside BrowserRouter
|-- App.tsx              # Top-level route definitions, ProtectedRoute / AdminRoute guards, layout shell
|-- api/
|   `-- client.ts        # In-memory accessToken, apiFetch with Bearer header & automatic 401 refresh retry
|-- context/
|   `-- AuthContext.tsx  # AuthProvider managing user, restoring state, login, register, logout, reloadUser
|-- pages/
|   |-- LoginPage.tsx    # Sign-in form, validation errors, role-based post-login redirect
|   |-- RegisterPage.tsx # New farmer/buyer registration form with password strength checks
|   |-- DashboardPage.tsx# Personal & group crop listings CRUD, filters, and RBAC feedback
|   |-- GroupsPage.tsx   # Cooperative farmer groups, member management, and permission toggles
|   |-- ProfilePage.tsx  # Profile update, password change, and active sessions list with revoke
|   `-- AdminPage.tsx    # Multi-tab Admin Dashboard (overview, users, content, audit logs, security, CSV)
|-- components/          # Reusable Navbar, Modal dialogs, Pagination controls, Status badges
`-- types/models.ts      # TypeScript interfaces for User, Crop, Group, Session, and AuditLog
Frontend two-level directory structure and module responsibilities
On the frontend, client.ts orchestrates all HTTP communication and transparent 401 token refresh; AuthContext.tsx holds the active user session and runs restoreSession() on page load; App.tsx enforces client-side route guards; and the page components render role-appropriate controls while surfacing server error messages cleanly.
C4. Data Model
 
Figure 3: Entity-Relationship Diagram showing all six PostgreSQL tables and relationships
Table 17: Database Table — users
Column	Type	Keys / Constraints / Indexes	Purpose
id	UUID	PRIMARY KEY, DEFAULT gen_random_uuid()	Unique user identifier (stored in JWT sub claim)
email	TEXT	UNIQUE, NOT NULL, INDEX idx_users_email	Normalized lowercase login identifier
password_hash	TEXT	NOT NULL	Argon2id hash of HMAC-SHA256 peppered password
full_name	TEXT	NOT NULL	Display name of farmer, buyer, or admin
district	TEXT	NOT NULL	Agricultural district in Bangladesh
role	TEXT	NOT NULL, CHECK (role IN ('user','admin'))	System-wide RBAC role
is_banned	BOOLEAN	NOT NULL, DEFAULT FALSE, INDEX	Immediate account suspension flag
ban_reason	TEXT	NULLABLE	Administrator-supplied reason for suspension
failed_login_attempts	INTEGER	NOT NULL, DEFAULT 0	Consecutive failed password counter
locked_until	TIMESTAMPTZ	NULLABLE	Brute-force lockout expiration timestamp
created_at	TIMESTAMPTZ	NOT NULL, DEFAULT now()	Account registration timestamp

Table 18: Database Table — sessions
Column	Type	Keys / Constraints / Indexes	Purpose
id	UUID	PRIMARY KEY, DEFAULT gen_random_uuid()	Unique session identifier shown in session list
user_id	UUID	FOREIGN KEY -> users(id) ON DELETE CASCADE, INDEX	Owner of the refresh session
token_hash	TEXT	UNIQUE, NOT NULL, INDEX idx_sessions_token_hash	SHA-256(PASSWORD_PEPPER + ':' + raw_token)
user_agent	TEXT	NULLABLE	Browser/device metadata for user visibility
ip_address	TEXT	NULLABLE	Client IP recorded when session was issued
expires_at	TIMESTAMPTZ	NOT NULL	7-day refresh session expiration timestamp
revoked	BOOLEAN	NOT NULL, DEFAULT FALSE	Set True on logout, rotation, ban, or manual revoke
created_at	TIMESTAMPTZ	NOT NULL, DEFAULT now()	Session creation timestamp

Table 19: Database Table — groups
Column	Type	Keys / Constraints / Indexes	Purpose
id	UUID	PRIMARY KEY, DEFAULT gen_random_uuid()	Unique cooperative group identifier
name	TEXT	NOT NULL	Cooperative or regional farmer group name
description	TEXT	NULLABLE	Summary of group crop focus and region
owner_id	UUID	FOREIGN KEY -> users(id) ON DELETE CASCADE, INDEX	User who owns and administers the group
created_at	TIMESTAMPTZ	NOT NULL, DEFAULT now()	Group creation timestamp

Table 20: Database Table — group_members
Column	Type	Keys / Constraints / Indexes	Purpose
group_id	UUID	PRIMARY KEY (group_id, user_id), FK -> groups(id)	Target cooperative group
user_id	UUID	PRIMARY KEY (group_id, user_id), FK -> users(id)	Member user account
can_create	BOOLEAN	NOT NULL, DEFAULT FALSE	Grants permission to create group crops
can_edit	BOOLEAN	NOT NULL, DEFAULT FALSE	Grants permission to edit group crops
can_assign	BOOLEAN	NOT NULL, DEFAULT FALSE	Grants permission to assign group crops to members
added_at	TIMESTAMPTZ	NOT NULL, DEFAULT now()	Membership creation timestamp

Table 21: Database Table — crops
Column	Type	Keys / Constraints / Indexes	Purpose
id	UUID	PRIMARY KEY, DEFAULT gen_random_uuid()	Unique crop listing identifier
owner_id	UUID	FOREIGN KEY -> users(id) ON DELETE CASCADE, INDEX	User who created/owns the crop record
group_id	UUID	FOREIGN KEY -> groups(id) ON DELETE SET NULL, INDEX	Optional cooperative group scope (NULL = personal)
assigned_to	UUID	FOREIGN KEY -> users(id) ON DELETE SET NULL	Optional group member assigned to manage listing
crop_name	TEXT	NOT NULL	Name of agricultural produce (e.g., BRRI Dhan 28)
category	TEXT	NOT NULL	Produce category (Grains, Vegetables, Fruits, Spices)
quantity_kg	NUMERIC	NOT NULL, CHECK (quantity_kg >= 0)	Available harvest volume in kilograms
price_per_kg	NUMERIC	NOT NULL, CHECK (price_per_kg > 0)	Unit price in Bangladeshi Taka (BDT)
district	TEXT	NOT NULL	Harvest or market location district
status	TEXT	NOT NULL, DEFAULT 'available'	Listing state ('available', 'reserved', 'sold')
created_at	TIMESTAMPTZ	NOT NULL, DEFAULT now()	Record creation timestamp

Table 21A: Database Table — audit_logs
Column	Type	Keys / Constraints / Indexes	Purpose
id	UUID	PRIMARY KEY, DEFAULT gen_random_uuid()	Unique audit log entry identifier
actor_id	UUID	FOREIGN KEY -> users(id) ON DELETE SET NULL, INDEX	User or admin performing the action (NULL if unauth)
action	TEXT	NOT NULL, INDEX idx_audit_logs_action	Event type (login, failed_login, logout, ban, role_change, etc.)
target_type	TEXT	NULLABLE	Affected entity type ('user', 'session', 'crop', 'group')
target_id	TEXT	NULLABLE	Identifier of affected record
ip_address	TEXT	NULLABLE	Client IP address for security correlation
details	JSONB	NULLABLE	Structured metadata (e.g., ban reason, old/new role)
created_at	TIMESTAMPTZ	NOT NULL, DEFAULT now(), INDEX DESC	Immutable UTC event timestamp

Storage Design Summary: Roles ('user'/'admin') and suspension state (is_banned, ban_reason) live directly on users so get_current_user can verify them in one lookup. Refresh sessions store only peppered SHA-256 hashes (token_hash) with a revoked flag; group permissions are modeled as boolean flags on the composite-keyed group_members table; and audit_logs acts as an append-only event ledger.
C5. API Design
All REST endpoints are prefixed with /api (for example /api/auth/login and /api/crops). Every error response follows FastAPI's standardized JSON envelope: {"detail": "<human-readable error reason>"} paired with an appropriate HTTP status code (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Unprocessable Entity, or 429 Too Many Requests).
Table 22: Complete REST API Endpoint Specification
Method & Path	Auth	Role / Permission	Request Body	Success	Errors
POST /api/auth/register	No	Public	email, full_name, district, password	201	400, 422
POST /api/auth/login	No	Public	email, password	200	401, 403, 429
POST /api/auth/refresh	Cookie	Valid Refresh Cookie	None (df_refresh_token cookie)	200	401, 403
POST /api/auth/logout	Cookie	Optional Session	None (df_refresh_token cookie)	200	—
GET /api/auth/me	JWT	Any Active User	None	200	401, 403
PUT /api/auth/profile	JWT	Self	full_name, district	200	401, 403, 422
POST /api/auth/change-password	JWT	Self	current_password, new_password	200	400, 401, 403
GET /api/auth/sessions	JWT	Self	None	200	401, 403
DELETE /api/auth/sessions/{id}	JWT	Session Owner	None	200	401, 403, 404
GET /api/crops	JWT	Authenticated User	Query: search, category, status	200	401, 403
POST /api/crops	JWT	User or Group can_create	crop_name, category, qty, price, district, group_id?	201	401, 403, 422
PUT /api/crops/{id}	JWT	Owner or Group can_edit	Partial crop fields	200	401, 403, 404
DELETE /api/crops/{id}	JWT	Owner or Group Owner	None	200	401, 403, 404
GET /api/groups	JWT	Authenticated User	None	200	401, 403
POST /api/groups	JWT	Authenticated User	name, description	201	401, 403, 422
POST /api/groups/{id}/members	JWT	Group Owner Only	email, can_create, can_edit, can_assign	201	401, 403, 404
PUT /api/groups/{id}/members/{uid}	JWT	Group Owner Only	can_create, can_edit, can_assign	200	401, 403, 404
DELETE /api/groups/{id}/members/{uid}	JWT	Group Owner Only	None	200	401, 403, 404
GET /api/admin/overview	JWT	ROLE_ADMIN	None	200	401, 403
GET /api/admin/users	JWT	ROLE_ADMIN	Query: search, role, banned, page, limit	200	401, 403
GET /api/admin/users/{id}	JWT	ROLE_ADMIN	None	200	401, 403, 404
POST /api/admin/users/{id}/ban	JWT	ROLE_ADMIN + Safety	reason	200	401, 403, 404
POST /api/admin/users/{id}/unban	JWT	ROLE_ADMIN	None	200	401, 403, 404
POST /api/admin/users/{id}/role	JWT	ROLE_ADMIN + Safety	role ('user' | 'admin')	200	401, 403, 404
POST /api/admin/users/bulk-ban	JWT	ROLE_ADMIN + Safety	user_ids, action ('ban'|'unban'), reason?	200	401, 403
POST /api/admin/sessions/{id}/revoke	JWT	ROLE_ADMIN	None	200	401, 403, 404
GET/DELETE /api/admin/crops & /groups	JWT	ROLE_ADMIN	Query filters / bulk ids	200	401, 403
GET /api/admin/audit-logs	JWT	ROLE_ADMIN	Query: action, actor_id, from, to, page	200	401, 403
GET /api/admin/security	JWT	ROLE_ADMIN	None	200	401, 403
GET /api/admin/export/{type}.csv	JWT	ROLE_ADMIN	Query filters matching active view	200	401, 403

C6. JWT Authentication Design
 
Figure 4: Sequence diagram illustrating login, protected calls, expiry, refresh rotation, logout, and replay rejection
Table 23: JWT Access Token Claims Specification
Claim	Example Value	Purpose
sub	"a3f9c2e1-..." (UUID)	Identifies the authenticated user ID in PostgreSQL
email	"karim@digitalfarmers.test"	User's verified email address
role	"user" or "admin"	Role hint checked alongside live database user lookup
sid	"88b1d402-..." (UUID)	Links JWT to the active server-side session row for revocation checks
iat	1732800000 (Unix timestamp)	Issued-at timestamp
exp	1732800900 (iat + 900s)	Strict 15-minute expiration timestamp

Signing Algorithm & Secret Source: Signing Algorithm & Secret Source: 
Tokens are signed using HMAC-SHA256 (HS256) via PyJWT with JWT_SECRET_KEY loaded from the server environment (.env / Vercel Environment Variables). Lifetimes: Access tokens live for 15 minutes to limit the exposure window if intercepted, while refresh tokens live for 7 days and rotate on every refresh call so users remain signed in across sessions without long-lived bearer tokens.
Browser Storage & XSS/CSRF Trade-offs: Browser Storage & XSS/CSRF Trade-offs: 
The access token is kept exclusively in a module-scoped JavaScript variable (accessToken in client.ts) rather than localStorage or sessionStorage, eliminating persistent XSS token harvesting. The refresh token is stored in an httpOnly, Secure, SameSite=Lax cookie (df_refresh_token) so JavaScript cannot read it (XSS protection) while SameSite=Lax plus strict CORS prevents cross-site request forgery (CSRF).
Server Checks & Frontend 401 Recovery: Server Checks & Frontend 401 Recovery: 
On every request, get_current_user verifies the JWT signature and exp, confirms the user exists in PostgreSQL, verifies is_banned is False, and checks that the linked session row is not revoked. When apiFetch in client.ts receives an HTTP 401 on a non-auth endpoint, it automatically calls refreshAccessToken() once; if rotation succeeds, it retries the original request with the new Bearer token, and if refresh fails, it triggers onSessionExpired() to clear state and redirect to /login.
C7. RBAC Design
 
Figure 5: Sequential authorization pipeline enforced on every protected FastAPI request
Role and Permission Constants (backend/rbac.py): The module defines ROLE_USER = 'user', ROLE_ADMIN = 'admin', and granular permission constants (CROPS_READ, CROPS_CREATE, CROPS_UPDATE, CROPS_DELETE, GROUPS_MANAGE, ADMIN_ALL) mapped per role.
Reusable RBAC Dependency Excerpt (backend/rbac.py)
def require_role(*allowed_roles: str):
    async def _role_guard(current_user: dict = Depends(get_current_user)) -> dict:
        if current_user.get("role") not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient role privileges for this resource",
            )
        return current_user
    return _role_guard

def enforce_admin_target_safety(actor: dict, target: dict) -> None:
    if actor["id"] == target["id"]:
        raise HTTPException(status_code=403, detail="Admins cannot modify their own ban or role")
    if target.get("role") == ROLE_ADMIN:
        raise HTTPException(status_code=403, detail="Admins cannot ban or demote another admin")
Code Excerpt 1: Reusable role dependency and administrator safety guard in backend/rbac.py
Query-Level Ownership & Extensibility: Rather than fetching all records and filtering in Python, GET /api/crops queries PostgreSQL with owner_id = current_user['id'] (or accessible group_ids) directly so unauthorized rows never enter application memory. Adding a new role or permission requires only adding a constant to ROLE_PERMISSIONS in rbac.py and attaching Depends(require_permission(...)) to the target route. Banned users are blocked immediately because get_current_user checks live database state on every call.
C8. Admin Dashboard Design
 
Figure 6: Mapping of Admin Dashboard tabs to backend REST endpoints
Table 24: Admin Dashboard Views, Filters, Actions, and Audit Events
Admin View	Endpoints Called	Filters & Pagination	Actions Supported	Audit Events Written
Overview	GET /api/admin/overview	Real-time aggregate window	View KPI cards (users, active sessions, crops, bans, lockouts)	None (read-only)
Users Management	GET /api/admin/users, GET /users/{id}, POST /ban, /unban, /role, /bulk-ban, /sessions/{id}/revoke	Search (name/email), role filter, is_banned filter, page & limit	Inspect sessions, ban with reason, unban, promote/demote role, bulk ban/unban, revoke session, CSV export	ban, unban, bulk_ban, role_change, session_revoke
Content Moderation	GET /api/admin/crops, GET /api/admin/groups, DELETE /api/admin/crops/{id}, bulk endpoints	Search by crop/group name, category, district, status, pagination	Edit or delete policy-violating crops/groups individually or in bulk, CSV export	admin_crop_delete, admin_group_delete, bulk_moderation
Activity Log	GET /api/admin/audit-logs, GET /api/admin/export/audit.csv	Filter by action type, actor_id, target_type, date range, pagination	Inspect JSON metadata details, export filtered audit log CSV	None (read-only)
Security View	GET /api/admin/security	Top failed-login IPs and accounts, active lockouts	Monitor brute-force spikes and quickly locate targeted accounts	None (read-only)

Bulk Action Reporting & Filtered CSV Exports: When an administrator executes a bulk operation (such as POST /api/admin/users/bulk-ban), the backend iterates through user_ids, skips the acting admin and any peer admins via safety rules, applies the state mutation to valid targets, and returns {"affected": N, "skipped": M} so the UI displays exact feedback. Similarly, CSV export endpoints (/api/admin/export/users.csv, /crops.csv, /audit.csv) accept the exact same search and filter query parameters as the active dashboard table so exported spreadsheets match what the administrator sees on screen.
C9. Security Design and Threats
Table 25: Security Threat Model and Mitigation Mapping
Threat	Implemented Defence	File / Module
Password Database Leak	HMAC-SHA256 secret pepper (PASSWORD_PEPPER) combined with memory-hard Argon2id hashing.	backend/security.py (_apply_pepper, hash_password)
Stolen Access Token	Short 15-minute lifetime (exp) + in-memory storage (never localStorage) + session revocation check.	frontend/src/api/client.ts, backend/rbac.py
Stolen Refresh Token	httpOnly + SameSite=Lax cookie, peppered SHA-256 hash in DB, single-use rotation on refresh.	backend/main.py (_set_refresh_cookie, refresh_session)
Brute-Force Login	Per-account failed_login_attempts counter locking account for 15 min (HTTP 429) after 5 failures.	backend/main.py (login)
Privilege Escalation	Server-side require_role(ROLE_ADMIN) and enforce_admin_target_safety on every admin endpoint.	backend/rbac.py, backend/main.py
Access to Another User's Record	Database queries filter by owner_id and verify_group_permission enforces group flags.	backend/rbac.py, backend/main.py (/api/crops)
Cross-Site Scripting (XSS)	React automatic JSX escaping, zero dangerouslySetInnerHTML, refresh token isolated in httpOnly cookie.	frontend/src/*, backend/main.py
Cross-Site Request Forgery (CSRF)	SameSite=Lax cookie attribute paired with Bearer Authorization header requirement on state-changing APIs.	backend/main.py, frontend/src/api/client.ts
CORS Misuse	Explicit allow_origins whitelist restricted to deployed frontend origin (no wildcard '*' with credentials).	backend/main.py (CORSMiddleware)
Secrets in Repository	.env excluded via .gitignore; all secrets injected via Vercel Environment Variables.	.gitignore, backend/config.py
SQL Injection	All PostgreSQL operations use parameterized PostgREST / bound query helpers without string concatenation.	backend/db.py (sb_select, sb_insert, sb_update)
Over-Posting of Fields	Strict Pydantic request schemas (RegisterRequest, CropCreate, ProfileUpdate) ignore/reject extra fields.	backend/schemas.py

C10. Deployment on Vercel
 
Figure 7: Production deployment topology across GitHub, Vercel, and Supabase
Build Settings, Rewrites & Redeployment: The React frontend builds via npm run build (output directory dist) and uses a vercel.json rewrite rule forwarding /api/(.*) requests to the FastAPI backend deployment URL so same-site cookie behavior works seamlessly. The FastAPI backend runs via Vercel's Python runtime entrypoint (backend/main.py) connected to Supabase PostgreSQL. Pushing any commit to the main branch on GitHub triggers an automatic Vercel rebuild and zero-downtime promotion, or administrators can trigger a manual redeploy from the Vercel Deployments tab.
Table 26: Production Environment Variables Reference
Environment Variable Name	Project	Purpose (Values Never Committed)
SUPABASE_URL	Backend API	Base HTTPS URL of the hosted Supabase PostgreSQL project
SUPABASE_SERVICE_ROLE_KEY	Backend API	Server-side database key used exclusively by FastAPI backend
JWT_SECRET_KEY	Backend API	High-entropy secret key used to sign and verify HS256 JWT access tokens
PASSWORD_PEPPER	Backend API	Secret server-side HMAC key combined with passwords and refresh token hashes
FRONTEND_ORIGIN	Backend API	Allowed CORS origin matching the production Vercel frontend domain
COOKIE_SECURE	Backend API	Set to 'true' in production so df_refresh_token transmits only over HTTPS
VITE_API_BASE_URL	Frontend SPA	Optional API base override (defaults to relative /api via Vercel rewrite)

C11. Testing
Test Strategy & Execution: Testing combines an automated pytest suite (backend/tests/test_security_rbac.py) running against FastAPI's TestClient with live verification on the deployed Vercel URL. Run the automated suite locally using: pytest -v backend/tests.
Table 27: Automated and Live Verification Test Results
Test Name	Requirement Checked	Result
test_register_and_duplicate_email	FR-AUTH-01	PASS
test_password_pepper_and_argon2_hash	FR-AUTH-02	PASS
test_login_jwt_claims_and_expiry	FR-AUTH-03, AC-01	PASS
test_tampered_jwt_rejected_401	FR-RBAC-02, AC-02	PASS
test_refresh_rotation_and_reuse_rejected	FR-AUTH-04, FR-AUTH-05	PASS
test_logout_revokes_session	FR-AUTH-06	PASS
test_list_and_revoke_own_session	FR-AUTH-07	PASS
test_brute_force_lockout_after_5_failures	FR-AUTH-08, AC-07	PASS
test_change_password_rejects_wrong_current	FR-AUTH-10	PASS
test_user_cannot_read_or_edit_other_crop	FR-RBAC-03, AC-03	PASS
test_group_permission_matrix_create_edit_assign	FR-RBAC-04, AC-04	PASS
test_only_group_owner_can_manage_members	FR-RBAC-05	PASS
test_admin_cannot_ban_self_or_peer_admin	FR-RBAC-06, AC-06	PASS
test_banned_user_rejected_on_next_request	FR-RBAC-07, AC-05	PASS
test_admin_overview_users_audit_and_csv_export	FR-ADM-01..11	PASS

 
Part D. Evidence: Screenshots of the Running Application
           
Part E. Project Management and Conclusion
E1. How to Run and Test
Prerequisites
•	Backend Runtime: Python 3.11 or higher and pip
•	Frontend Runtime: Node.js 18+ and npm
•	Database: A Supabase PostgreSQL project with the schema tables (users, sessions, groups, group_members, crops, audit_logs) created.
Environment Configuration (backend/.env)
Example backend/.env (Use Local Placeholder Values — Never Commit Real Secrets)
SUPABASE_URL=https://yxecqxfzxsesbmbhwvpa.supabase.co
SUPABASE_KEY=sb_publishable_xEaKl5Vv7Y2PlISQ3My0pQ_0dSKIf_y
JWT_SECRET_KEY=replace-with-a-long-random-secret-string-at-least-32-chars
PASSWORD_PEPPER=replace-with-a-server-side-pepper-secret-string
FRONTEND_ORIGIN=http://localhost:5173
COOKIE_SECURE=false

Step-by-Step Commands
Terminal Commands for Backend, Frontend, and Automated Tests
# 1. Clone repository
git clone https://github.com/mahamud-tech/DigitalFarmers-2331515.git
cd E-Farmer-2331515

# 2. Start FastAPI Backend
cd backend
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# 3. Start React Frontend (in a second terminal)
cd frontend
npm install
npm run dev

# 4. Run Automated Security & RBAC Tests
cd backend
pytest -v
Logging In with Demo Accounts: Open http://localhost:5173 (or the deployed Vercel URL) and sign in using either an Admin account (role = 'admin', redirected to /admin) or a Standard Farmer account (role = 'user', redirected to /). The demo user IDs and passwords are listed exclusively in the Appendix of this PDF report and are omitted from repository Markdown files to prevent credential leaks.
E2. GitHub Work
Table 28: GitHub Issues, Pull Requests, and Deliverables
Issue / Milestone	Pull Request / Branch	What It Delivered
#1 Core Auth & Pepper Security	PR #1 — feat/jwt-auth-pepper	Implemented HMAC-SHA256 peppering, Argon2id password hashing, JWT issuance, httpOnly refresh rotation, and logout.
#2 RBAC & Ownership Enforcement	PR #2 — feat/rbac-ownership	Built backend/rbac.py with get_current_user, require_role, owner-scoped crop queries, and banned user checks.
#3 Cooperative Groups & Permissions	PR #3 — feat/farmer-groups	Added groups and group_members schema, owner-only membership management, and can_create/can_edit/can_assign guards.
#4 Admin Dashboard & Audit Logs	PR #4 — feat/admin-dashboard	Delivered multi-tab AdminPage.tsx, single/bulk ban/unban, role management, session revocation, audit logs, and CSV exports.
#5 Brute-Force Lockout & Vercel Deploy	PR #5 — chore/security-deploy	Added 5-attempt login lockout (HTTP 429), security monitoring view, pytest suite, and Vercel deployment configuration.

Work Division & Commit Ownership: All backend architecture (main.py, security.py, rbac.py, db.py, schemas.py), React + TypeScript frontend implementation (AuthContext.tsx, client.ts, LoginPage.tsx, DashboardPage.tsx, GroupsPage.tsx, ProfilePage.tsx, AdminPage.tsx), automated tests, and Vercel deployment were authored and integrated incrementally by Mahamud Hasan (GitHub: mahamud-tech).
E3. Limitations
•	Account-Scoped Rate Limiting: Brute-force lockout currently tracks failed attempts per target user account rather than enforcing a distributed Redis IP-level sliding rate limiter across anonymous endpoints.
•	No Automated Email Password Reset: Password recovery relies on authenticated current-password verification or administrator intervention rather than an automated SMTP email reset token flow.
•	Single-Factor Admin Authentication: Multi-factor authentication (TOTP authenticator app) is not yet implemented for administrator accounts.
•	Non-Chained Audit Log Storage: Audit logs are stored in PostgreSQL with application-level append-only conventions rather than cryptographic hash chaining across rows.
E4. Future Work
•	Priority 1 — Admin 2FA: 1. Add TOTP-based Two-Factor Authentication (2FA) for admin accounts to eliminate single-credential compromise risk.
•	Priority 2 — Distributed IP Rate Limiting: 2. Integrate Upstash Redis sliding-window rate limiting per IP address to mitigate credential stuffing across multiple accounts.
•	Priority 3 — Self-Service Password Recovery: 3. Implement signed, single-use email password reset links via transactional email API for self-service account recovery.
•	Priority 4 — Tamper-Evident Hash-Chained Audit Logs: 4. Add cryptographic previous-hash linking on audit_logs rows to guarantee mathematical tamper detection.
E5. Sources, Libraries and Tools
Table 29: Sources, Libraries, Frameworks, and Tools
Name	Version / Link	Purpose in Project
FastAPI	v0.115+ (https://fastapi.tiangolo.com)	Backend REST framework, dependency injection, and OpenAPI docs
React & TypeScript	React 18 / TS 5 (https://react.dev)	Frontend component architecture and static type safety
PyJWT	v2.9+ (https://pyjwt.readthedocs.io)	HS256 JWT access token creation and verification (RFC 7519)
argon2-cffi	v23+ (https://argon2-cffi.readthedocs.io)	Memory-hard Argon2id password hashing
Supabase PostgreSQL	PostgreSQL 15 (https://supabase.com)	Cloud relational database hosting and REST/SQL persistence
Vercel	https://vercel.com	Production hosting for React SPA and Python FastAPI serverless API
OWASP ASVS & Cheat Sheets	v4.0 (https://cheatsheetseries.owasp.org)	Reference guidelines for httpOnly refresh rotation, peppering, and RBAC
AI Collaboration Tool (Gemini)	Google Gemini	Used to review RBAC edge-case checklists and structure SRS/TDD report documentation; all application code, database schemas, and test cases were manually verified and tested against the live application.

 
Appendix. Test Accounts and Video Demo
Table 30: Demo Test Accounts and Mixed-Permission Group Configuration (PDF Only)
Account Label	Role	User Email / Login ID	Demo Password	Notes / Group Role
Admin 1 (Primary)	admin	admin1@digitalfarmers.test	AdminPass123!	Primary platform administrator
Admin 2 (Peer)	admin	admin2@digitalfarmers.test	AdminPass123!	Used to verify peer-admin ban/demote protection
User 1 (Group Owner)	user	karim@digitalfarmers.test	FarmerPass123!	Owns personal crops & 'Dhaka North Cooperative' group
User 2 (Member — Create/Edit)	user	rahim@digitalfarmers.test	FarmerPass123!	Member of 'Dhaka North Cooperative' (can_create=True, can_edit=True, can_assign=False)
User 3 (Member — View Only)	user	salma@digitalfarmers.test	FarmerPass123!	Member of 'Dhaka North Cooperative' (can_create=False, can_edit=False, can_assign=False)

Cooperative Group Setup: Mixed-Permission Group Summary: Group Name: 'Dhaka North Cooperative' | Owner: karim@digitalfarmers.test | Member 1: rahim@digitalfarmers.test (can_create = True, can_edit = True, can_assign = False) | Member 2: salma@digitalfarmers.test (can_create = False, can_edit = False, can_assign = False).
