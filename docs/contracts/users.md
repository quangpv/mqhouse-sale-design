# Users & Account Management

Describes how user accounts are created, edited, viewed, locked, and removed.

_Source: Spec.md lines 405-437, 545-550, user entity._

## Purpose
Administrators manage the people who use the system. Each person has one role and, if they are an Area Manager, a set of managed regions.

## Key concepts
- **Roles** give users their privileges (see `access-control.md`).
- **Managed Regions** define the geographic areas an Area Manager is responsible for.
- Statuses: **Pending**, **Active**, **Locked** (may also appear as pending-approval at creation).

## Rules

### Creating a user
- Only an Administrator or Super Administrator may create users.
- The creator selects a role for the user.
- If the role is **Area Manager**, at least **one managed region must be selected** (required).
- Multiple managed regions can be selected (province / district / ward level).
- An optional profile picture (avatar) may be uploaded.
- When a new account is created, the system automatically notifies the new user.

### Editing a user
- Only an Administrator or Super Administrator may edit: full name, email, phone number, role, managed regions.
- A new user may be created with status **Pending** (resolved for approval) or **Active**; Administrator/Super Administrator may set this.
- The **login name (username) can never be changed** after creation.
- An Administrator cannot change the role of the Super Administrator.
- An Administrator cannot edit the personal information of the Super Administrator.
- Only a Super Administrator can change the Super Administrator's data.

### Viewing users
- Administrators, Super Administrators, and Area Managers may view the user list.
- An **Area Manager may only view users within their managed regions**.
- The list supports paging, searching, and filtering by role and status.

### Locking / unlocking
- Only Administrators and Super Administrators may lock or unlock accounts.
- The Super Administrator can never be locked.
- Locking immediately prevents sign-in and invalidates active tokens.
- Lock / unlock history is recorded.

### Deleting a user
- Only an Administrator or Super Administrator may delete.
- **Blocked** if the user still has any live properties (must resolve those first).
- The Super Administrator can never be deleted.
- On deletion: managed regions, favorites, and view history are removed; catalog extras, files, and sent notifications created by that user become unlinked (kept but orphaned); notifications received by that user are removed.

### Account credentials rules
- Login name: no spaces, no special characters, must be unique.
- Password: minimum 6 characters, must contain letters and numbers.
- Email must be a valid format.
- Phone number: 10–11 digits, must start with 0.

## Personal profile (any signed-in user)

*Source: Spec.md lines 54-57.*

- A user may view and edit their own **full name, email, and phone number**.
- A user may **change their avatar**.
- A user may **change their password** (see `authentication.md`; new password must not equal the old one).
- A user can **view their own permission set** and the **managed regions** they are assigned to (without granting/editing them).
- A user cannot change their own **role** or **login name** through the profile — these are administrator-controlled.

## Permissions

| Action | Who may do it |
|---|---|
| Create / edit / delete users | Administrator, Super Administrator |
| Lock / unlock users | Administrator, Super Administrator |
| Grant managed regions | Administrator, Super Administrator |
| View user list (all) | Administrator, Super Administrator |
| View user list (region-scoped) | Area Manager |
| View own profile / permissions / regions | Any signed-in user |