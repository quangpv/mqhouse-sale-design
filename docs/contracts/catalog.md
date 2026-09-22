# Catalog (System Catalog)

The shared reference data: property types, room types, furniture, amenities, and services.

_Source: Spec.md lines 49-52, 456-474, catalog entities._

## Purpose
Catalog entries power drop-downs and attached extras across properties and rooms. Some are managed only by the Super Admin, others are shared and user-contributed with ownership rules.

## Key concepts
- Two categories:
  - **Types** — Property types and Room types (managed only by Super Admin).
  - **Extras** — Furniture (with icon), Amenities (with icon + distance), Services (with price + unit). User-contributed, with ownership rules.
- Statuses for all catalog items: **Active** or **Locked**.
- Catalog is **publicly viewable** by everyone.

## Rules

### Property types & room types
- Only the **Super Administrator** may create, edit, or delete them.
- Fields: type name, description.
- **Cannot be deleted while in use** by any property (property type) or any room (room type).

### Furniture
- Created by **Super Admin, Admin, Manager, or Householder**.
- Fields: name, description, icon.
- Delete/edit rules (ownership):
  - Items created by the **Super Admin** (default/system items) **cannot be deleted by any other member**.
  - A **Manager or Householder** edits/deletes only items they created.
  - An **Admin** edits/deletes their own items plus those of Managers and Householders.
  - The **Super Admin** edits/deletes everything.
- Attached without extra attributes to properties/rooms (many-to-many).

### Amenities
- Same creation and ownership rules as Furniture.
- Fields: name, description, icon, distance (metres).
- Distance (m) is recorded per property/room attachment.

### Services
- Same creation and ownership rules as Furniture/Amenities.
- Fields: name, description, price (VND), unit (**month / year / m²**), payment cycle, type (**mandatory / optional**), initial meter reading (for electricity/water).
- Price must be **> 0 if the service is mandatory**.
- Attached to rooms with price, unit, cycle, and initial reading.

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Manage property/room types | ✔ | – | – | – | – |
| Create furniture/amenity/service | ✔ | ✔ | ✔ | ✔ | – |
| Edit/delete own extras | ✔ | ✔ (own + others below) | ✔ (own) | ✔ (own) | – |
| Edit/delete default (Super Admin) extras | ✔ | – | – | – | – |
| View catalog | ✔ | ✔ | ✔ | ✔ | ✔ |