# Administrative Regions & Quick Search Modes

The geographic tree used to organise and search properties: provinces, districts, and wards, including the legacy vs. modern quick-search configuration.

_Source: Spec.md lines 50, 272-277, 488-497, geography entity + self-reference line 144._

## Purpose
The system organises properties by administrative region. A three-level tree (Province → District → Ward) supports filtering and the home-page **quick search**, in either a modern (2-level) or legacy (3-level) mode.

## Key concepts
- Region levels: **Province/City**, **District**, **Ward**.
- The tree is: Province (`parent` = none) → District → Ward.
- Each region has a name, a slug, a code, a parent, a path, and a status (**Active** / **Locked**).
- Regions are public — everyone can view them.

## Rules

### Managing regions
- Only the **Super Administrator** may create, edit, or delete regions.
- A region **cannot be deleted if it still has child regions**.
- A region **cannot be deleted if it is referenced** by any Managed Region assignment or by a property.

### Quick-search mode configuration
- There are two quick-search display modes, set at the **system level** by Admin / Super Admin:
  - **Modern (default): 2 levels** — skipping the district level in the home-page quick search lists.
  - **Legacy: 3 levels** — Province → District → Ward all shown.
- Changing the mode only affects the **province / district / ward lists inside the home-page quick search**; it does not change stored data.

### Usage in search & filters
- Properties can be filtered by region (province / district / ward) in search pages and by Area Managers' managed regions.
- **Sales Agents** are assigned areas through the same region-assignment mechanism; those areas bound which approved listings they see and which rooms they may request status changes on.

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Create / edit / delete regions | ✔ | – | – | – | – |
| Set quick-search mode | ✔ | ✔ | – | – | – |
| View regions | ✔ | ✔ | ✔ | ✔ | ✔ (+ guests) |