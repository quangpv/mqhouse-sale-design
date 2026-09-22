# Tenants (Customers)

The people who rent rooms — how they are created, edited, and removed.

_Source: Spec.md lines 499-507, customer entity._

## Purpose
Tenants are the customers renting rooms. They are captured when a deposit is taken and managed as an address-book for rooms and contracts.

## Key concepts
- Statuses: **Active** or **Locked**.
- A tenant can have a profile photo, phone, email, and notes.
- A room that is rented/deposited references its current tenant.

## Rules

### Creating a tenant
- A tenant is **created automatically** when a room is put on **deposit** — using the required tenant details (name, phone, photo) entered at that moment.
- Alternatively, **Admin, Super Admin, Manager, or Householder** may create a tenant directly (e.g., in advance).
- A Sales Agent does **not** create standalone tenant records (no direct property/create access).

### Editing a tenant
- Only **Admin or Super Admin** may edit tenant details.

### Deleting a tenant
- Deleting a tenant **removes the tenant reference from any room** currently renting them (room keeps existing, tenant field becomes empty).
- *Cascade:* per README, deleting a tenant is safe to do; related room references are cleared.

### Viewing
- Tenant information needed to rent a room is captured from the room flow; admins can view tenant records.

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Auto-create on deposit | ✔ | ✔ | ✔ | ✔ | ✔ (via request, subject to approval) |
| Create directly | ✔ | ✔ | ✔ | ✔ | – |
| Edit | ✔ | ✔ | – | – | – |
| Delete | ✔ | ✔ | – | – | – |
| View | ✔ | ✔ | ✔ (region) | ✔ (own) | ✔ (own requests) |