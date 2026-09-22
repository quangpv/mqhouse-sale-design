# Authentication & Account Access

Looks after who can get into the system, how they recover access, and how accounts are protected.

_Source: Spec.md lines 3-8, 613-622, Role/security sections._

## Purpose
Only people with an account can enter the system. Access is recoverable, changeable, and revocable by an administrator.

## Rules

### Signing in
- A user signs in with a username and password.
- Only accounts with status **Active** can sign in.
- Locked accounts cannot sign in and any active session tokens for that account are immediately invalidated.
- Authentication uses a secure token that is checked for expiry on every request.
- *Recommended:* more than 5 failed login attempts temporarily locks the account for 15 minutes.

### Creating an account
- Accounts are created by an Administrator or Super Administrator.
- Anyone who does not yet have an account must contact an administrator to obtain one.

### Forgot password (recovery)
- A user who forgot their password can reset it using a One-Time Password (OTP).
- The OTP is delivered by email, SMS, or Zalo.
- The OTP is **4 digits** and valid for **5 minutes**; each OTP can be used **only once**.
- *Recommended:* an OTP may be re-sent at most 3 times per hour.
- A successful password reset invalidates all existing OTP tokens for that account.

### Changing password
- A signed-in user may change their own password at any time.
- A new password must not be the same as the current password.

### Account status and locking
- Statuses: **Active** or **Locked**.
- An Administrator or Super Administrator may lock or unlock an account.
- The Super Administrator account can never be locked by anyone, including another Super Administrator.
- A locked account cannot access the system at all, even with previously valid tokens.
- All locking / unlocking events are recorded.

## Permissions

| Action | Who may do it |
|---|---|
| Create accounts | Administrator, Super Administrator |
| Lock / unlock accounts | Administrator, Super Administrator |
| Change own password | Any signed-in user |
| Reset password via OTP | Any user, when forgotten |