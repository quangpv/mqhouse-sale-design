# Files (Uploads & Attachments)

The rules around files: images, documents, and their technical limits, visibility, and ownership.

_Source: Spec.md lines 265-270, 476-486, file entity/cascades._

## Purpose
Files back photos and documents across the system: property/room photos, user avatars, tenant photos, and lease-contract PDFs. Rules standardise formats, sizes, who may upload/delete, and what happens on deletion of the owning record.

## Key concepts
- File kinds: **Image**, **Text**, **Document**.
- Files attach to one of: **Property**, **Room**, **User**, **Tenant**.
- Logical groups:
  - **Images** — photos of properties (max 5), rooms (max 20), avatars, tenant photos. Formats jpg / png / webp.
  - **Documents** — lease-contract PDFs. Format PDF.

## Rules

### Uploading
- Uploading is allowed for **Manager, Householder, Admin, Super Admin**.
- Image formats: jpg, png, webp. Document formats: PDF.
- *Recommended size limit:* **10 MB per file**.
- Property watermark logo: 1 png/webp file, **not counted** in the property's 5-image quota (see `properties.md`).

### Managing (edit/delete)
- Owners may manage their files per the ownership rules of their domain (see `properties.md`, `rooms.md`, `catalog.md`).
- Admin can manage most files; Super Admin can manage all.

### Viewing
- Files are **public** — anyone, including guests, can view images.
- Lease-contract PDFs are restricted to those allowed to view contracts (Admin / Super Admin; Area Manager for their region; Householder for their own property's rooms) — see `lease-contracts.md`.

### Quotas & template rules
- Property: max **5 images** + cover chosen from them + optional watermark.
- Room: max **20 images** + cover chosen from them.
- User: avatar (1). Tenant: profile photo (1).
- Cover rules: default = first image; removing the cover shifts to the next image.

### On deletion of related records
- Deleting a property removes its images; deleting a room removes its images.
- Deleting a file that is a user's avatar → the user's avatar becomes empty.
- Deleting a file that is a tenant's photo → the tenant's photo becomes empty.
- Deleting a contract's PDF unlinks the file from the contract (file becomes null), contract remains.
- Deleting a user unlinks files they uploaded (files remain, owner becomes blank).

## Quick reference (quota matrix)

| Attachment target | Count | Default cover | Formats |
|---|---|---|---|
| Property | ≤ 5 | first image | jpg/png/webp |
| Room | ≤ 20 | first image | jpg/png/webp |
| Watermark (property) | 1 extra, not counted | – | png/webp |
| Contract PDF | 1 | – | PDF |
| Avatar / tenant photo | 1 | the file | jpg/png/webp |