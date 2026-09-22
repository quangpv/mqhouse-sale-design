# Roles & Access Control (RBAC)

Defines the five system roles, what each may do, and how roles and permissions are managed.

_Source: Spec.md lines 439-454, permission codes, roles._

## Purpose
Every user holds exactly **one role**. A role bundles a set of permissions. Permissions decide who may view, create, edit, approve, and delete each kind of business data.

## The five default roles

| Role | Scope of data they see and act on |
|---|---|
| Super Admin | Everything, system-wide, including roles and settings |
| Admin | Everything business-wide (properties, rooms, contracts, notifications) but not role management |
| Manager (Area Manager) | All properties, rooms, tenants, and users **within their assigned managed regions** |
| Householder (Chủ nhà) | Only their own properties and rooms |
| Sale (Sales Agent) | Read-only access to approved properties **within their assigned areas**; manages room status changes subject to approval |

## Permission model

Permissions are coarse-grained and mirror the domain areas:

- View (xem) / Create (thêm) / Edit (sửa) / Delete (xóa) / Approve (duyệt) for: **Properties** and **Rooms**
- Full management for: **Users**, **Permissions**, **Regions**
- View-only for: **Dashboard**
- **Property types / room types** are managed only by the Super Administrator (see `catalog.md`); this applies to all other roles.

*Resolved decisions (from product discussion):*

1. A Sales Agent has **no** property or room create/edit permissions. Their only property access is reading **approved** listings within their **assigned areas**. They request room status changes (approved by others).
2. Two additional privileges exist beyond the base list, granted **only** to Admin and Super Admin:
   - **Mark a property as Featured**
   - **Renew / extend a property's expiry**
3. The **approve** privilege exists and *could* be assigned to an Area Manager, but by default Managers are **not** seeded with it — Manager-created properties still require Admin/Super Admin approval.
4. A Sales Agent's assigned areas come from the same region-assignment mechanism used for Area Managers; those areas bound which approved properties and rooms the agent may see in the public search and which room status changes they may request.

## Who can do what (default matrix)

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Create / edit own property | ✔ | ✔ | ✔ (region) | ✔ (own) | – |
| Approve / reject property | ✔ | ✔ | – | – | – |
| Delete property | ✔ | ✔ | – | – | – |
| Mark property featured | ✔ | ✔ | – | – | – |
| Renew property | ✔ | ✔ | – | – | – |
| Change room status (direct) | ✔ | ✔ | ✔ (region) | ✔ (own) | – (requests only) |
| Approve room status change | ✔ | ✔ | ✔ (region) | ✔ (own room) | – |
| Create / edit / delete room | ✔ | ✔ | ✔ (region) | ✔ (own) | – |
| Manage contracts | ✔ | ✔ | View (region) | View own property's rooms only | – |
| Manage users | ✔ | ✔ | View region-scoped | – | – |
| Manage roles & permissions | ✔ | – | – | – | – |
| Manage catalog (furniture/amenities/services) | ✔ | ✔ | ✔ (own) | ✔ (own) | – |
| Manage regions | ✔ | – | – | – | – |
| Send system notifications | ✔ | ✔ | – | – | – |
| View dashboard | ✔ | ✔ | ✔ (region) | ✔ (own) | – |

## Rules

### Managing roles
- Only the **Super Administrator** can create, edit, or delete roles.
- Each role can hold many permissions.
- **Default roles can never be deleted** (Super Admin, Admin, Manager, Householder, Sale).
- A role **cannot be deleted while any user is assigned to it**.
- Deleting a role also removes that role's permissions.
- Roles have statuses: **Active** or **Locked**.

### Managing permissions
- Only the **Super Administrator** can view or edit permissions.
- The permissions screen shows a checkbox grid with select-all / deselect-all.
- **Changes take effect immediately** after saving.

### Region scoping
- Managed regions are assigned by Admin / Super Admin to Area Managers.
- An Area Manager acts on data in their managed regions; otherwise their access falls back to own-data rules.
- **Sales Agents** are assigned areas through the same mechanism; those areas bound which approved listings they see and which rooms they may request status changes on.

### Guests
- A user who is not signed in can only view **approved** public content (properties, rooms).