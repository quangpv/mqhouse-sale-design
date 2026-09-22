# Properties (Real-Estate Listings)

The complete lifecycle of a rentable property listing: creation, review, editing, expiry, featuring, and deletion.

_Source: Spec.md lines 26-33, 301-343, state machine lines 580-587, property entity._

## Purpose
Users publish rentable properties. Every property must be approved before it is visible to the public, and it has a finite expiry after which it is automatically hidden.

## Key concepts
- Each property belongs to **one owner** (the user who created it) and **one property type**.
- Statuses: **Draft**, **Pending Review**, **Approved**, **Rejected**, **Expired**.
- Only **Approved** properties are visible to the public (including guests).
- An **Approved** property may be **locked** (hidden from public search) without losing its Approved status.

## Rules

### Creating a property
- A **Householder, Area Manager, Admin, or Super Admin** may create a property.
- The creator provides: name, address, price, area, number of rooms, furniture, amenities, up to 5 photos, a cover/avatar photo, and map coordinates.
- A property created by **Householder or Manager** goes to **Pending Review** until approved.
- A property created by **Admin or Super Admin** is immediately **Approved** (no further review needed).
- A property may be saved as **Draft** if not yet complete.

### Editing a property
- A **Householder or Manager** edits only properties within their scope (own properties; Managers additionally within their managed region).
- An **Admin or Super Admin** edits any property.
- **Edit effect on status:**
  - Householder/Manager editing an **Approved** property moves it back to **Pending Review** (must be re-approved).
  - Admin/Super Admin editing does **not** change the current status.
  - Editing a **Rejected** property and resubmitting sends it back to **Pending Review**.
  - Editing an **Expired** property and resubmitting sends it back to **Pending Review** *(resolved decision R3 — a Householder/Manager may resubmit an expired property for re-approval)*.

### Reviewing a property (approve / reject)
- Only **Admin or Super Admin** may approve or reject.
- **Approve** → status becomes **Approved** (visible to the public).
- **Reject** → a reason is required, status becomes **Rejected**.
- Approving or rejecting **many properties at once (bulk)** is supported.
- The creator is **automatically notified** of the approval or rejection (rejection includes the reason).

### Expiry & renewal
- Every property has an **expiry date**.
- When the date passes, the property **automatically becomes Expired** and is hidden from public search.
- A property **within 7 days of expiry** triggers a warning/notification to Admin and Super Admin.
- Only **Admin or Super Admin** may **renew** a property (sets a new expiry date, restoring public visibility).

### Locking / unlocking a property (publish visibility)
- Only **Admin or Super Admin** may lock or unlock a property.
- **Lock** (active = false) hides the property from public search results (search, autocomplete, map markers, and recommendations) even though it remains **Approved**.
- **Unlock** (active = true) restores public visibility. There is no re-approval step: the property keeps its **Approved** status and remaining expiry.
- While a property is **locked**, only its **creator** may change its rooms' status (approve a room status change, put a room up for rent, update room occupancy); **Admin and Super Admin** keep escalation rights.
- Locking/unlocking is a publish-flag change, recorded in the property's history; no notification is sent to the owner.

### Featured
- Only **Admin or Super Admin** may mark a property as Featured.
- Featured properties: appear first and are included in suggestions, and show a badge/icon on the card.
- This is a **separate privilege** from general editing (resolved decision).

### Deleting a property (soft delete)
- Only **Admin or Super Admin** may delete.
- Deletion is **soft** (the record is marked deleted, not physically removed).
- **Blocked while the property still has an active lease contract.** *(Required business rule — the backend currently does not enforce this and must be updated.)*
- Deleting a property removes its rooms, images, favorites, and view history.
- A **notification is sent to the property owner** when their property is deleted.
- The UI shows a **confirmation dialog** before deletion.

### Viewing a property
- Everyone can view properties, including guests.
- Only **Approved** properties are shown to the public.
- A **Sales Agent** views only **approved** properties within their assigned areas.
- A signed-in user can see their own Draft / Pending / Rejected / Expired properties in "My Properties" and filter by status.
- A **locked** property is still visible to its owner (and to Admin/Super Admin) in the internal UI.

### Technical limits
- Maximum **5 images**, formats jpg / png / webp.
- Cover/avatar photo: chosen from uploaded photos, default = the first one; removing the cover switches to the next photo.
- Logo watermark (optional): 1 png/webp file, **not counted** in the 5-image quota; applied over property photos; **inherited by rooms**; has an on/off toggle (default on).
- Property name: max **255 characters**, **cannot be empty**.
- Area must be **> 0 m²**; rent price must be **> 0 VND/month**.
- Coordinates: latitude **-90..90**, longitude **-180..180**.

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Create | ✔ | ✔ | ✔ | ✔ | – |
| Edit own / region-scoped | ✔ (all) | ✔ (all) | ✔ (region) | ✔ (own) | – |
| Approve / reject | ✔ | ✔ | – | – | – |
| Renew | ✔ | ✔ | – | – | – |
| Mark featured | ✔ | ✔ | – | – | – |
| Lock / unlock (publish flag) | ✔ | ✔ | – | – | – |
| Delete | ✔ | ✔ | – | – | – |
| View public (approved only) | ✔ | ✔ | ✔ | ✔ | ✔ |
| View own drafts/pending | ✔ | ✔ | ✔ (region) | ✔ (own) | – |