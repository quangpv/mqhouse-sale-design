# Engagement: Favorites, View History & Sharing

How users keep track of what they like, what they saw, and how they share listings with others.

_Source: Spec.md lines 65-74, 509-520, favorites/history entities, notification type "giảm giá phòng"._

## Purpose
Signed-in users can bookmark properties and rooms, see a rolling history of what they viewed, and share listings through external apps. It is all personal and removable.

## Key concepts
- **Favorite Property** / **Favorite Room**: a personal bookmark.
- **View History**: auto-recorded list of the last 10 properties a user viewed.
- **Sharing**: distribute a property/room via Zalo, Facebook, link copy, or image send.

## Rules

### Favorites
- **Any signed-in user** may add or remove their own favorite properties and favorite rooms.
- Guests cannot use favorites.
- Removing a property or a room removes all its related favorites.
- Deleting a user deletes their favorites.

### View history
- **Any signed-in user** may remove their own history items.
- History is recorded **automatically** when a signed-in user opens a property detail page.
- History is capped at the **10 most recent** properties; the oldest item is removed when the cap is reached.
- Deleting a property removes its entries from every user's history.
- Deleting a user removes their history.

### Sharing
- Any user (and guest contextually) can share an approved property or room through:
  - **Zalo**
  - **Facebook**
  - Copy a **link** to send through any other app
  - Send the **property/room images** via chat apps
- Sharing is a system convenience and does not create records.

## Permissions summary

| Action | Guest | Signed-in users |
|---|---|---|
| Favorite a property/room | – | ✔ |
| Remove own favorite | – | ✔ |
| Auto-record view history | – | ✔ |
| Clear own history | – | ✔ |
| Share via Zalo/Facebook/link/images | ✔ (approved listings) | ✔ |