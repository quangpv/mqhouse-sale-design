# Discovery: Search, Filters & Map

How buyers and the public find properties and rooms: text search, filters, saved searches, suggestions, and the interactive map.

_Source: Spec.md lines 15-24, sections 13 (navigation), map behaviour lines 21-24._

## Purpose
Everyone — including guests — can discover approved properties by name, address, filters, and on a map. The map also offers radius search and a bottom-sheet list of what is in view.

## Key concepts
- **Text search** across property name and address.
- **Filters**: property type, room type, price range, area, region (province/district/ward), furniture, amenities, room availability (vacant / about to vacate).
- **Saved searches**: a signed-in user can save a favourite filter set and reuse it later.
- **Suggestions**: featured properties, newly-posted properties, and most-viewed properties.
- **Map**: Google Maps with markers per approved property; radius slider draws a circle; drag-up bottom sheet lists properties currently in view.

## Rules

### Search & filter
- Only **approved** properties appear in public search results (guests included).
- Filters combine with search text (AND semantics for the business intent: match name/address AND selected filters).
- Room-level filtering by status is available (vacant / about to vacate), reflecting approved room statuses.

### Saved searches
- **Any signed-in user** can save/remove their own saved search filters (create and delete).
- Reusing a saved search re-applies the stored filters.
- Assumes personal scope: a user manages only their own saved searches.

### Suggestions
- Featured, most-viewed, and newest approved listings are suggested to all users (including guests).
- Featured items appear first (see `properties.md`).

### Map
- Markers show **approved** properties.
- Clicking a marker opens the property's info.
- The **radius slider** draws a circle on the map and filters markers to the chosen radius.
- The **bottom sheet** lists the properties within the currently visible map area; dragging it up reveals more details.

## Permissions summary

| Action | Guest | Signed-in users | Admin / Super Admin |
|---|---|---|---|
| Search & filter public approved listings | ✔ | ✔ | ✔ (plus their own/pending with My Properties) |
| Save searches | – | ✔ | ✔ |
| Use map / radius / bottom sheet | ✔ | ✔ | ✔ |