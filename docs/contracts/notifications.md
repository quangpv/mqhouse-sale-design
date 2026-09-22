# Notifications

How the system keeps users informed: manual announcements from administrators, automated event notifications, and how notifications are read, seen, and deleted.

_Source: Spec.md lines 59-63, 291-297, 522-543, notification entity, trigger map in README R5._

## Purpose
Users receive notices about approvals, expiring properties, room-status decisions, and system announcements. Unread items appear as a badge on the notifications tab.

## Key concepts
- Types: **Admin approved**, **System update**, **News**, **Room price discount**, **Authentication successful**.
- Statuses: **Unread** / **Read**.
- Fields: title, content, sender, receiver, related item (property or room), sent time.
- Badge: a red badge on the notifications tab shows how many are unread.

## Rules

### Creating notifications (manual)
- Only **Admin or Super Admin** may create a system notification (announcement/newspost).
- They may target: **all users**, **a specific role**, or **specific users**.
- Delivery can be **immediate** or **scheduled**.

### Creating notifications (automatic)
The system automatically sends when:
- A property is **approved** → notify the property's creator.
- A property is **rejected** → notify the creator, **including the rejection reason**.
- A property is **deleted** → notify the property owner.
- A **room status-change request is approved or rejected** → notify the Sales Agent who requested it.
- A property is **about to expire (within 7 days)** → remind Admin / Super Admin.
- A property has **expired** → notify Admin / Super Admin.
- A new account is **created** → notify the new user.
- **Authentication successful** → a type is available for this notice (per spec types list).

### Receiving
- Sales Agents receive notifications when their room status-change requests are approved/rejected.
- All users receive system notifications from Admin/Super Admin.

### Reading / badge
- A notification is **Read** once the user opens it; otherwise **Unread**.
- The badge on the notifications tab shows the count of unread items.

### Deleting
- A **receiver** may delete their own notification.
- An **Admin** may delete notifications.
- Deleting a user removes notifications they received; notifications they sent become unlinked (sender becomes blank).

## Permissions summary

| Action | Admin | Super Admin | Receiving user |
|---|---|---|---|
| Create & send system notification | ✔ | ✔ | – |
| Schedule delivery | ✔ | ✔ | – |
| Read/mark own notifications | ✔ | ✔ | ✔ |
| Delete own received notifications | ✔ | ✔ | ✔ |
| See unread badge | ✔ | ✔ | ✔ |