# Business Contracts

This folder is the agreed **business contract** for the MQ Sale system, written in English for product owners and business readers. It describes *what* the system must do and *why*, not *how* it is built. No database names, field codes, or technical identifiers appear in these rules.

## How to read these contracts

- `README.md` (this file) — cross-domain rules that apply across every area of the product.
- One file per business domain — detailed rules for that area.
- Each domain file follows the same pattern: Purpose → Statuses → Rules → Permissions → Limits & constraints.

## Source

These contracts are distilled from `design/docs/Spec.md` plus the resolved product decisions below. Where the spec left an ambiguity, the resolution is recorded inline as a *resolved decision* so business and engineering agree on the intended behaviour.

## Glossary (business terms)

| Business term | Meaning |
|---|---|
| Property | A real-estate listing (building/house/apartment unit) offered for rent |
| Room | An individual rentable room inside a property |
| Property Owner (Householder) | A user who owns/manages their own properties and rooms |
| Area Manager | A user who manages all properties and rooms in one or more assigned regions |
| Sales Agent (Sale) | A user who markets rooms and manages tenant bookings, subject to approval |
| Administrator | A user who manages day-to-day system operations |
| Super Administrator | The highest-privilege account that manages roles and system-wide settings |
| Tenant | A customer who rents a room |
| Lease Contract | The legally agreed rental agreement for a room |
| Region | An administrative area (province → district → ward) |
| Managed Region | The region(s) assigned to an Area Manager |
| Furniture / Amenity / Service | Catalog extras attached to a property or room |
| Featured | A property flagged to appear prominently and in suggestions |
| Locked property | An approved property whose publish flag is off — hidden from the public but still approved |

## Roles at a glance

| Role | One-line description |
|---|---|
| Super Admin | Owns everything: roles, permissions, regions, catalog, and all business data |
| Admin | Manages day-to-day operations, approvals, users, and notifications |
| Area Manager | Runs properties/rooms and users within their assigned regions |
| Householder | Owns and manages their own properties and rooms |
| Sales Agent | Finds tenants and manages room status within their assigned areas, subject to approval |

A user who is not logged in is a **Guest** and can only view approved public content.

## Approval workflow pattern

The product uses one shared approval pattern for Properties and Room status changes:

1. Someone **requests** a change (submits a new property, or requests a room status change).
2. The item enters a **pending review** state.
3. An authorised approver **approves** (change becomes live) or **rejects** (change is refused, with a reason).
4. The requester is **automatically notified** of the outcome.
5. Every change is **recorded in history** (who did what and when).

Who requests and who approves differs per domain — see `properties.md` and `rooms.md`.

## Cross-domain rules

### R1 — Review, expiry and public visibility
- Only items in an **approved/live** state are shown to the public, including guests.
- **Locked** approved properties are also hidden from the public.
- Drafts and pending items are visible only to their owner/creator and to approvers.
- Items have an **expiry date**; they are automatically hidden and marked expired when they expire, and may be renewed by an Administrator or Super Administrator.

### R2 — Data ownership and region scoping
- A user may **act on** (edit/delete) only data they created — unless a higher role grants wider scope.
- An **Area Manager** may act within their assigned regions (see resolved decision below).
- **Administrators** act across the whole system, **Super Administrators** act everywhere including roles and settings.
- Applies to: properties, rooms, tenants, catalog extras, notifications.

*Resolved decision (from product discussion):* an Area Manager may edit every property and room **within their managed region**, not only those they created. This supersedes the stricter Spec wording for Managers and matches the Manager epic. Householders remain limited to their own data.

### R3 — Deletion protections (hard constraints)
A record **cannot be deleted** while any of these hold:
- A role still has users assigned to it.
- A user still has live properties.
- A property/room type is still used by any property/room.
- A room or property still has an **active** lease contract.
- A region still has child regions, or is referenced by a Managed Region assignment or a property.
- The target is the **Super Administrator** account, or a **default role**.

### R4 — Deletion cascades
What happens to related data when something is deleted:

| Deleted item | Result on related data |
|---|---|
| User | Their managed regions, favorites, and view history are removed. Catalog extras, files, and sent notifications they created are unlinked (kept but orphaned). Notifications they received are removed. |
| Property | Its rooms, images, favorites, and view history are removed. |
| Room | Its favorites are removed. Blocks deletion if it has an active contract. |
| Room type / property type | Blocks deletion if still in use. |
| Region | Blocks deletion if it has children or is referenced. |
| Role | Its permissions are removed; blocks deletion if users are assigned. |

### R5 — Notification trigger map
The system automatically sends a notification on these business events:

| Event | Recipient |
|---|---|
| Property approved / rejected | Creator of the property |
| Property deleted | Property owner |
| Room status change approved / rejected | Sales Agent who requested it |
| Property about to expire (within 7 days) | Administrator / Super Administrator |
| Property expired | Administrator / Super Administrator |
| New user account created | The new user |
| Authentication successful | The user (optional type) |

### R6 — Security rules (applies to all domains)
- Passwords are stored hashed (bcrypt), never in plain text.
- Authentication uses JWTs; every request checks token expiry.
- Only **active** accounts can log in. Locked accounts are rejected instantly, including their existing tokens.
- Password reset uses a **4-digit OTP**, valid **5 minutes**, **single use**.
- After a successful password reset, OTP tokens are invalidated.
- A new password must not equal the old password.

### R7 — Login attempts and OTP limits (recommended)
- 5 failed login attempts → account temporarily locked for 15 minutes.
- OTP resend limited to 3 times per hour.

### R8 — Files
- Image uploads: jpg / png / webp; documents (contracts): PDF.
- Recommended maximum file size: 10 MB per file.
- Images are public; contracts (PDF) are restricted to those allowed to view them.

## Record of resolved decisions

| # | Question | Resolution |
|---|---|---|
| 1 | May a Sales Agent create or edit properties? | No. Sales Agents access properties read-only through the public approved search. |
| 2 | Does region scoping apply to Managers AND ownership to Householders? | Yes. Area Managers operate within their assigned regions; Householders within their own data. |
| 3 | May an owner resubmit an expired property for re-approval? | Yes — the owner may edit an expired property and resubmit it, which sends it back to **pending review**. |
| 4 | Are "featured" and "renew" separate from general editing? | Yes — they are distinct privileges, granted only to Admin / Super Admin. |
| 5 | Is "approve" assignable to an Area Manager? | The permission exists and may be assigned, but by default Area Managers do **not** have approve rights, so Manager-created properties require approval. |
| 6 | Property deletion rules | Spec requires blocking deletion while an active contract exists. This is a **required business rule**; the backend must be updated to enforce it. |
| 7 | What may a Sales Agent access? | A Sales Agent views approved properties/rooms and requests room status changes **within their assigned areas** (same region-assignment mechanism as Area Managers), read-only; no property or room create/edit. |
| 8 | May managers / owners view contracts? | Yes — Managers may view contracts within their managed region, and Householders within their own property's rooms, subject to per-row access control. |
| 9 | Who manages property/room types, bookings and assessments? | Property/room types are managed only by the Super Administrator; `bookings` and `assessment` powers are Super-Admin-only and dormant. |
| 10 | May anyone change a locked property's room status? | No. While a property is locked, only its creator may change room status; Admin / Super Admin keep escalation rights. Managers and Sales Agents in the region are blocked. |

## Traceability

Each domain file cites its source lines in `design/docs/Spec.md`.

## Cross-domain inventory

| Rule | Filed under |
|---|---|
| Roles & RBAC matrix | `access-control.md` |
| Approval pattern | `README.md` (this file) + `properties.md`, `rooms.md` |
| Security (hash, JWT, OTP) | `authentication.md` |
| Hard constraints / cascades | `README.md` (this file) |
| Notification triggers | `notifications.md` |
| Region scoping | `users.md`, `access-control.md` |