# Lease Contracts

The rental agreement between the business and a tenant for a specific room, including its PDF record, renewal, cancellation, and expiry.

_Source: Spec.md lines 386-403, contract entity, state machine lines 589-593, contract deletion rules._

## Purpose
A lease contract formalises who rents which room, at what price, for how long, and attaches the signed PDF. Only privileged roles manage contracts.

## Key concepts
- Statuses: **Active (in effect)**, **Expired**, **Cancelled**.
- Statuses map to colors in the UI (e.g., active = green, expired = grey, cancelled = red).
- Each contract is linked to a **room** and a **tenant**.

## Rules

### Creating a contract
- Only **Admin or Super Admin** may create, edit, or delete contracts.
- Fields: choose the room, the tenant, the start date, and the end date; upload the contract PDF; record rental price, deposit, and payment cycle.
- The end date **must be later than** the start date.
- The contract file upload is **PDF format**.

### Expiry
- A contract whose end date has passed is **automatically Expired**.

### Renewal
- An **Expired** contract may be renewed (back to **Active**), or a **new contract** may be created instead.
- Renewal changes the end date.

### Cancellation
- Cancelling a contract moves it to **Cancelled**.
- Only a signed-in privileged user (Admin / Super Admin) cancels a contract.

### Deleting a contract
- Only **Admin or Super Admin** may delete a contract.
- Deleting the attached PDF unlinks the file from the contract (contract remains, file becomes null).
- Deleting a contract does not force deletion of the room.

### Viewing
- **Admin and Super Admin** may view all contracts.
- An **Area Manager** may view contracts for rooms within their managed region.
- A **Householder** may view contracts for the rooms of their own properties.

## State machine

```
   Active ──[end date reached]──▶ Expired
   Active ──[cancel]────────────▶ Cancelled
   Expired ──[renew]────────────▶ Active   (or create a new contract)
```

## Permissions summary

| Action | Super Admin | Admin | Manager | Householder | Sale |
|---|---|---|---|---|---|
| Create / edit / delete / cancel / renew | ✔ | ✔ | – | – | – |
| View all | ✔ | ✔ | – | – | – |
| View own property's room contracts | – | – | ✔ (region) | ✔ (own property rooms) | – |