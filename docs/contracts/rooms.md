# Rooms

The lifecycle of rentable rooms inside a property: creation, status management (with approval for Sales Agents), tenant capture, and deletion.

_Source: Spec.md lines 35-41, 345-384, state machine lines 552-578, room entity._

## Purpose
Each property contains one or more rooms. Rooms carry a live status that reflects reality (vacant, deposit taken, rented, about to vacate) and may be changed directly by managers/owners or by request from a Sales Agent. A room's status change is center-stage here and every change is recorded.

## Key concepts
- Each room belongs to **one property** and **one room type**.
- Statuses (8): **Available (vacant)**, **Deposit taken**, **Rented**, **About to vacate**, plus four pending-approval states: **Pending deposit**, **Pending rental**, **Pending about-to-vacate**, **Pending available**.
- The four core statuses map to a color: Available (green), Deposit taken (yellow), Rented (red), About to vacate (orange).

## Rules

### Creating rooms
- A **Householder, Area Manager, Admin, or Super Admin** may create a room.
- Multiple rooms can be added to a property **at the same time** (batch).
- When creating: name, area, rental price, deposit price, room type, furniture, amenities, attached services, and photos.

### Editing rooms
- A **Householder or Manager** edits only rooms within their scope (own rooms; Managers additionally within their managed region).
- An **Admin or Super Admin** edits any room.
- **Editing the rental price records a price history** (old value, new value, who changed it, when).
- **While the parent property is locked** (see `properties.md`), only its **creator** (and **Admin/Super Admin**) may edit a room; other Managers and Sales Agents in the region cannot.

### Changing a room's status — direct (no approval)
- **Admin, Super Admin, Manager, Householder** change the status **directly** from the current state to **any of the 4 core statuses** (in either direction):
  - Available ↔ Deposit taken ↔ Rented ↔ About to vacate (all combinations between the 4 core states allowed).
- **While the parent property is locked**, status changes are restricted to the property's **creator** (Householder/owner); **Admin and Super Admin** keep escalation rights. A non-owner Manager or Sales Agent receives a 403.

### Changing a room's status — by a Sales Agent (requires approval)
- A **Sales Agent** may request a status change **only for rooms within their assigned areas**, and may NOT change the status directly. Requesting a change from state X to target state Y moves the room to the matching **Pending Y** state:
  - Available → Deposit taken  ⇒ **Pending deposit**
  - Deposit taken → Rented     ⇒ **Pending rental**
  - Rented → About to vacate   ⇒ **Pending about-to-vacate**
  - Deposit taken → Available  ⇒ **Pending available**
  - Rented → Available         ⇒ **Pending available**
  - About to vacate → Available ⇒ **Pending available**
- The Sales Agent's change is only visible as pending until an approver acts.

### Approving / rejecting a status-change request
- Approvers: **Householder (room owner), Manager (of the room's region), Admin, or Super Admin.**
- **Approve** → the room moves from **Pending Y** to **Y** (status becomes live).
- **Reject** → a reason is required and the room returns to its **previous state**.
- On approve or reject, the **Sales Agent who requested the change is automatically notified**.
- Approving also applies any tenant information updated with the request.

### Tenant capture on status change
- When a room moves to **Deposit taken** or **Rented**, tenant information is **required**:
  - Tenant name (cannot be empty)
  - Tenant phone number (10–11 digits, starts with 0)
  - Tenant photo (uploaded or taken directly)
- When a room moves to **Available**, the current tenant information is **removed** from the room.

### Status change history
- **Every** status change is recorded: previous state, new state, who changed it, and when.

### Deleting a room (soft delete)
- Only **Admin or Super Admin** may delete.
- Deletion is **soft** (marked deleted, not physically removed).
- **Blocked while the room still has an active lease contract.**
- Deleting a room removes its favorites and blocks nothing else of note (see cascades in `README.md`).

### Viewing rooms
- Everyone can view rooms, including guests.

### Technical limits
- Maximum **20 photos per room**.
- Room cover/avatar photo: chosen from the room's photos, default = first; removing the cover switches to the next photo.
- Room photos may carry the **watermark inherited from the parent property**; this can be switched off per room. (Watermark toggle: see `properties.md`.)
- Rental price must be **> 0 VND/month**; area must be **> 0 m²**; deposit **≥ 0 VND**.

## Room status state machine

```
        Available  ←──────────────  Deposit taken
            ↑                           ↑
            |                           |
        About to vacate ←──────────   Rented
        (all transitions among the 4 core states allowed for
         Admin/Manager/Householder; direct, no approval)

Sales Agent request path:
     X  ──[request]──▶  Pending Y  ──[approve]──▶  Y
                              │
                        [reject] fallback
                              ▼
                              X   (old state, with reason)
```
Examples: Available → Pending deposit → Deposit taken; Rented → Pending about-to-vacate → About to vacate; Rented → Pending available → Available.

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Create | ✔ | ✔ | ✔ | ✔ | – |
| Edit own / region-scoped | ✔ (all) | ✔ (all) | ✔ (region) | ✔ (own) | – |
| Change status directly | ✔ | ✔ | ✔ (region) | ✔ (own rooms) | – |
| Request status change | – | – | – | – | ✔ (pending only, within assigned areas) |
| Approve / reject status change | ✔ | ✔ | ✔ (region) | ✔ (own room) | – |
| Delete | ✔ | ✔ | – | – | – |
| View | ✔ | ✔ | ✔ | ✔ | ✔ |

> When the parent property is **locked**, the "Change status directly" and "Approve / reject status change" capabilities are limited to the property's creator plus **Admin / Super Admin**.