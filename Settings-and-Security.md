# Settings and Security

Monize provides comprehensive security features and configurable user preferences.

---

## Table of Contents

- [User Settings](#user-settings)
  - [Language](#language)
  - [Preferred Exchanges](#preferred-exchanges)
- [Remember Me](#remember-me)
- [Two-Factor Authentication (2FA)](#two-factor-authentication-2fa)
- [Trusted Devices](#trusted-devices)
- [Password Management](#password-management)
- [Account Lockout](#account-lockout)
- [Single Sign-On (OIDC)](#single-sign-on-oidc)
- [Personal Access Tokens (PATs)](#personal-access-tokens-pats)
- [Backend Connectivity](#backend-connectivity)
- [Security Architecture](#security-architecture)
- [Shared Access (Delegated Users)](#shared-access-delegated-users)
- [Emergency Access](#emergency-access)
- [Backup and Restore](#backup-and-restore)
- [Danger Zone](#danger-zone)
  - [Delete Data](#delete-data)
  - [Delete Account](#delete-account)
- [Admin Features](#admin-features)
  - [Adding Users](#adding-users)

---

## User Settings

Navigate to **Settings** (gear icon in the top-right corner) to configure your preferences. The Settings page uses a sidebar navigation on desktop (or tabs on mobile) to organize sections, making it easy to jump directly to the area you need.

![Settings Page](images/settings-overview.png)
<!-- Screenshot: The settings page showing sidebar navigation, display preferences, home currency, and security options -->

### Display Preferences

| Setting | Description |
|---------|-------------|
| **Language** | The display language for the Monize interface (see [Language](#language)) |
| **Home Currency** | Primary currency for reporting and dashboard totals |
| **Preferred Exchanges** | Up to 3 stock exchanges in priority order for security lookups (see [below](#preferred-exchanges)) |
| **Date Format** | How dates are displayed throughout the application |
| **Number Format** | Decimal and thousands separator preferences |
| **Timezone** | Preferred timezone used for backups |
| **Week Starts On** | First day of the week for calendars and weekly views (Sunday or Monday) |
| **Show Create Date** | Display the created date field on transaction forms |
| **Theme** | Light or dark mode |
| **Email Notifications** | Toggle email notifications for bills and reminders |
| **Recent transactions in quick-fill** | Number of entries shown in the history button popover next to the Payee field on transaction forms (3, 5, 10, 15, or 20; default 5). See [Quick Fill from Recent Transactions](Transactions#quick-fill-from-recent-transactions). |

### Language

Monize is built for multiple languages. Choose your preferred display language from the **Language** picker in Display Preferences, and the interface -- menus, labels, buttons, messages, and email notifications -- is shown in that language.

#### How It Works

- **Pick once, applied everywhere** -- Your language is saved to your account preferences, so it follows you across devices and browser sessions when you sign in.
- **Automatic detection** -- Before you set a preference, Monize detects a suitable language from your browser's settings. If your browser's language is not available, it falls back to the default language.
- **Locale-aware formatting** -- Your language drives how dates, numbers, currency amounts, and percentages are formatted throughout the app, so they read naturally for your region. (Date and number formats can also be overridden independently -- see **Date Format** and **Number Format** above.)
- **Right-to-left support** -- The layout adapts automatically for right-to-left languages.
- **Email notifications** -- All transactional emails -- password reset, email verification, delegation invites, admin notifications, and bill reminders -- are sent in the recipient's stored language.

#### Notes

- AI assistant responses, insights, and forecasts are written in your chosen language; data values (account/category/payee names, currencies, numbers) are left as-is.
- The set of available languages grows over time. Whichever languages are installed appear in the **Language** picker; if a particular language is not yet listed, the interface falls back to the default language.

### Preferred Exchanges

When you look up a security by name or symbol, Yahoo Finance may return results from multiple exchanges around the world. The **Preferred Exchanges** setting lets you specify up to 3 exchanges in priority order so that results from your preferred exchanges are ranked first.

For example, if you primarily invest on the London Stock Exchange and the Toronto Stock Exchange, setting your preferred exchanges to **LSE** and **TSX** ensures that when you search for a security, matches from those exchanges appear before results from NYSE or other exchanges.

#### How It Works

- Select up to 3 exchanges using the **Priority 1**, **Priority 2**, and **Priority 3** dropdowns
- Priority 1 has the highest preference, followed by Priority 2 and Priority 3
- Results from preferred exchanges are boosted above all other results
- An exact symbol match on a preferred exchange always wins
- If no preferred exchanges are set, Monize uses its default exchange ranking (major US exchanges first)

#### Where It Applies

Preferred exchanges are used whenever Monize looks up a security from Yahoo Finance:

- **Securities page** -- When adding or editing a security and using the Lookup button
- **Import wizard** -- When mapping securities during a QIF, OFX, or CSV import (both individual lookups and the "Lookup All" bulk operation)
- **Security creation** -- When creating a new security from the import mapping screen

#### Example

Without preferred exchanges, searching for "Barclays" might return `BCS` (NYSE) as the top result. With **LSE** set as Priority 1, the search returns `BARC.L` (London Stock Exchange) instead.

---

## Remember Me

The login page includes a "Remember Me" checkbox that extends your session duration from the default 1 day to a configurable period (default 30 days).

### How It Works

| Setting | Without Remember Me | With Remember Me |
|---------|--------------------|--------------------|
| **Access token** | 15 minutes | 15 minutes |
| **Refresh token** | 1 day | 30 days (configurable) |

- When "Remember Me" is checked, the refresh token cookie is set with a longer expiry
- The access token still expires every 15 minutes and is silently refreshed using the refresh token
- Both tokens rotate on refresh (old tokens are revoked)
- Tokens are stored as httpOnly cookies and are never accessible to JavaScript

### Configuration

The duration can be configured via the `REMEMBER_ME_DAYS` environment variable:

```bash
REMEMBER_ME_DAYS=14  # 14-day sessions instead of the default 30
```

If not set or set to an invalid value, the default is 30 days.

### 2FA Integration

When two-factor authentication is enabled, the "Remember Me" preference is preserved through the 2FA verification step. After entering your TOTP code, the extended session duration is applied as expected.

---

## Two-Factor Authentication (2FA)

Monize supports Time-based One-Time Password (TOTP) authentication for an additional layer of security.

### Setting Up 2FA

1. Navigate to **Settings**
2. Click **Enable Two-Factor Authentication**
3. Scan the QR code with your authenticator app (Google Authenticator, Authy, 1Password, etc.)
4. Enter the 6-digit verification code to confirm setup
5. **Save your backup codes** in a secure location (see [Backup Codes](#backup-codes) below)

![2FA Setup](images/2fa-setup.png)
<!-- Screenshot: The 2FA setup page showing the QR code and verification input -->

### Logging in with 2FA

After enabling 2FA:

1. Enter your email and password as normal
2. You will be prompted for a 6-digit TOTP code
3. Enter the code from your authenticator app
4. Optionally check "Trust this device" to skip 2FA on this device for future logins

### Backup Codes

When you enable 2FA, Monize generates **12 single-use backup codes**. These are your fallback if you lose access to your authenticator app.

- Each code is an 8-character hexadecimal string (e.g., `a1b2c3d4`)
- Codes are displayed **only once** at generation time -- save them in a secure location
- Each code can only be used once; after use, it is permanently removed
- During 2FA verification, you can enter a backup code instead of a TOTP code
- To regenerate backup codes, navigate to **Settings** and click **Generate Backup Codes**

> **Security Note:** Backup codes are hashed with bcrypt before being stored in the database. The plain-text codes are never stored on the server.

### Disabling 2FA

1. Navigate to **Settings**
2. Click **Disable Two-Factor Authentication**
3. Enter your current TOTP code to confirm

---

## Trusted Devices

When logging in with 2FA, you can mark a device as "trusted" to skip the TOTP prompt on future logins from that device.

### Managing Trusted Devices

1. Navigate to **Settings**
2. Scroll to the **Trusted Devices** section
3. View all currently trusted devices
4. Click **Remove** to revoke trust for any device

![Trusted Devices](images/trusted-devices.png)

> **Security Note:** Trusted device tokens are stored as SHA-256 hashes in the database. The actual token is stored only in the browser cookie.

---

## Password Management

### Changing Your Password

1. Navigate to **Settings** or **Change Password**
2. Enter your current password
3. Enter and confirm your new password
4. Click **Save**

Password changes immediately revoke all existing refresh tokens, logging you out of all other sessions.

### Password Breach Checking

Monize checks new passwords against the [Have I Been Pwned](https://haveibeenpwned.com/) database to prevent you from using passwords that have appeared in known data breaches.

- Checked during **registration** and **password reset**
- Uses the HIBP k-anonymity API -- only the first 5 characters of the password hash are sent, so your full password is never transmitted
- If the password has been found in a breach, you will see: *"This password has been found in a data breach. Please choose a different password."*
- If the HIBP service is unavailable, the password is allowed (availability over security)

### Forgot Password

1. On the login page, click **Forgot Password**
2. Enter your email address
3. Check your email for a reset link
4. Click the link and set a new password

> **Security Note:** Password reset tokens are hashed with SHA-256 before being stored in the database. The token expires after a set time period.

---

## Account Lockout

Monize protects against brute-force login attacks with automatic account lockout.

| Setting | Value |
|---------|-------|
| **Max failed attempts** | 5 consecutive failures |
| **Base lockout duration** | 30 minutes |
| **Escalation** | Exponential backoff (30 min, 60 min, 120 min, etc.) |

### How It Works

1. After **5 consecutive failed login attempts**, the account is locked
2. The lockout duration doubles with each subsequent lockout cycle:
   - 1st lockout (5 failures): 30 minutes
   - 2nd lockout (10 failures): 60 minutes
   - 3rd lockout (15 failures): 120 minutes
3. If email is configured, a lockout notification is sent to the account owner
4. A successful login resets the failure counter and clears any lockout

> **Note:** Login attempts for non-existent accounts return a generic "Invalid credentials" message and do not reveal whether the account exists.

---

## Single Sign-On (OIDC)

Monize supports OpenID Connect (OIDC) for single sign-on integration with identity providers.

### Supported Providers

- Authentik
- Authelia
- Pocket-ID
- Any OpenID Connect-compatible provider

### Configuration

OIDC is configured via environment variables:

```bash
OIDC_ISSUER=https://your-identity-provider.com
OIDC_CLIENT_ID=monize
OIDC_CLIENT_SECRET=your-client-secret
OIDC_REDIRECT_URI=http://localhost:3001/auth/callback
```

When OIDC is configured, a "Sign in with SSO" button appears on the login page.

![OIDC Login](images/oidc-login.png)
<!-- Screenshot: The login page showing the "Sign in with SSO" button below the standard login form -->

---

## Personal Access Tokens (PATs)

Personal Access Tokens provide API access for external integrations such as MCP clients. Tokens are managed in **Settings > AI** under the **MCP / Personal Access Tokens** section.

### Token Scopes

Each token is created with one or more scopes that control what operations it can perform:

| Scope | Description |
|-------|-------------|
| **read** | Read access to accounts, transactions, categories, payees, and other resources |
| **write** | Create, update, and delete resources |
| **reports** | Access to report generation endpoints |

Scopes are enforced server-side via a scope guard. Endpoints decorated with required scopes will reject tokens that lack the necessary permissions.

### Token Lifecycle

- Tokens are prefixed with `pat_` for easy identification
- The full token is displayed **only once** at creation time
- Tokens are stored as SHA-256 hashes in the database
- Tokens can have an optional expiration date
- Revoke a token at any time from the settings page
- Tokens are rejected if the owning user account is locked or disabled

For MCP integration details, see [AI > MCP Server](AI#mcp-server).

---

## Backend Connectivity

If the Monize backend becomes unavailable (e.g., during a server restart or network issue), the frontend automatically detects the outage and displays a notification banner.

### How It Works

1. When any API call receives a **502 status** or **no response** (network error), the frontend enters "backend down" mode
2. A red banner appears at the top of the page: *"Connection Lost -- Unable to reach the server. Retrying automatically..."*
3. The frontend polls the backend health endpoint (`/health/live`) every **5 seconds**
4. When the backend responds successfully, the page reloads automatically to restore normal operation

This prevents false logouts during temporary backend outages -- instead of being redirected to the login page, you see a clear status message and automatic recovery.

---

## Security Architecture

Monize implements comprehensive security measures:

### Authentication

| Feature | Implementation |
|---------|---------------|
| **Password Hashing** | bcrypt with salt rounds |
| **Password Breach Check** | HaveIBeenPwned k-anonymity API on registration and password reset |
| **Account Lockout** | 5 failed attempts triggers lockout with exponential backoff |
| **Access Tokens** | JWT with 15-minute expiry |
| **Refresh Tokens** | 7-day rotating tokens with family-based replay detection |
| **TOTP Encryption** | Per-user unique salt (not shared secret) |
| **2FA Backup Codes** | 12 single-use codes, bcrypt-hashed, generated on 2FA setup |
| **Personal Access Tokens** | Scoped (read/write/reports), SHA-256 hashed, revocable |
| **Rate Limiting** | 100 req/min global, 3-5 per 15 min on auth endpoints |

### Data Protection

| Feature | Implementation |
|---------|---------------|
| **User Isolation** | All database queries filter by userId |
| **Input Validation** | DTO validation with whitelist mode (rejects unknown fields) |
| **SQL Injection** | Parameterized queries via TypeORM |
| **XSS Protection** | No dangerouslySetInnerHTML, HTML escaping in emails |
| **CSRF** | Token validation with httpOnly cookies |

### HTTP Security Headers

| Header | Value |
|--------|-------|
| **Content-Security-Policy** | Restrictive CSP with style-src and script-src whitelist |
| **Strict-Transport-Security** | max-age=31536000; includeSubDomains |
| **X-Content-Type-Options** | nosniff |
| **X-Frame-Options** | DENY |
| **Referrer-Policy** | strict-origin-when-cross-origin |
| **Cross-Origin-Opener-Policy** | same-origin |
| **Cross-Origin-Resource-Policy** | same-origin |
| **Permissions-Policy** | Restrictive policy |

#### Plain HTTP Deployments

If you are running Monize over plain HTTP without a reverse proxy such as Traefik, set the `DISABLE_HTTPS_HEADERS` environment variable to `true`:

```bash
DISABLE_HTTPS_HEADERS=true
```

This disables two headers that require HTTPS to function correctly:
- **Strict-Transport-Security (HSTS)** -- Forces browsers to use HTTPS; invalid over HTTP
- **Cross-Origin-Opener-Policy (COOP)** -- Can cause issues with HTTP-only deployments

It also disables the `Secure` flag on authentication cookies so they work over plain HTTP.

> **Do not use in production with HTTPS.** Only set this when HTTPS is not available at the application level.

---

## Shared Access (Delegated Users)

Monize lets you grant another person scoped access to your accounts without sharing your password. Delegates have their own login and see only the accounts, sections, and shared data you have explicitly granted. While viewing your data, a delegate sees an always-visible "Viewing: [Your Name]" banner with a context switcher.

Navigate to **Settings > Shared Access** to invite a delegate, configure per-account and section permissions, reset a delegate's password, or remove access.

For complete documentation -- including the invitation flow, permission tabs, the delegate's view, and how Shared Access interacts with two-factor authentication -- see the dedicated [Shared Access](Shared-Access) page.

---

## Emergency Access

Emergency Access is a "dead-man's switch" that automatically grants designated trusted contacts the ability to take over your account if you do not sign in for an extended period (default: 14 days). It is intended for incapacitation or worst-case scenarios where a partner, family member, or executor needs access to your financial records on your behalf. You receive daily reminder emails before access is granted, and contacts receive single-use magic links by email when the grant fires.

Navigate to **Settings > Emergency Access** to enable the feature, add contacts, set the inactivity thresholds, and write an optional encrypted message that contacts will see when they claim access.

For complete documentation -- including how grants work, the claim flow for contacts, the encrypted message and step-up authentication, and how to clear an accidental grant -- see the dedicated [Emergency Access](Emergency-Access) page.

---

## Backup and Restore

Monize includes a full backup and restore system with manual exports, scheduled automatic backups, optional password-based encryption (AES-256-GCM), and a three-tier retention policy. For complete documentation, see the dedicated [Backup and Restore](Backup-and-Restore) page.

---

## Danger Zone

The Danger Zone section at the bottom of **Settings** provides options to delete your financial data or your entire user account. These actions are irreversible.

### Delete Data

**Delete Data** removes your financial data while keeping your user account intact. This is particularly useful when migrating from [Quicken](Importing-from-Quicken) or [Microsoft Money](Importing-from-Microsoft-Money) -- if an import did not go as expected, you can wipe the data and start over without recreating your user account or reconfiguring your settings.

Navigate to **Settings**, scroll to **Danger Zone**, and click **"Delete Data..."**.

#### What Is Always Deleted

The following data is always removed when you delete data:

- All transactions and transaction splits
- All scheduled/recurring transactions
- All securities, security prices, holdings, and investment transactions
- All budgets, budget periods, budget categories, and budget alerts
- Monthly account balance summaries (net worth snapshots)
- Custom reports
- Tags
- Import column mapping presets
- AI insights and usage logs

#### Optional Deletions

You can optionally choose to also delete:

| Option | What It Does |
|--------|-------------|
| **Accounts** | Deletes all financial accounts. If unchecked, accounts are kept but their balances are reset to the opening balance. |
| **Categories** | Deletes all categories. References to categories on payees and accounts are cleared first. |
| **Payees** | Deletes all payees and payee aliases. |
| **Currency preferences** | Deletes saved exchange rate preferences. |

> **Migration Tip:** If you are re-doing an import from Quicken or Microsoft Money, check all four optional boxes to get a completely clean slate. If you only want to re-import transactions but keep your account structure, leave "Accounts" unchecked -- account balances will be reset to their opening balance automatically.

#### Confirmation

- **Password users:** You must enter your password to confirm the deletion
- **SSO (OIDC) users:** You must re-authenticate with your identity provider

The operation runs inside a database transaction -- if an error occurs, no data is deleted.

### Delete Account

**Delete Account** permanently deletes your entire user account and all associated data. After deletion, you are logged out and redirected to the login page.

Navigate to **Settings**, scroll to **Danger Zone**, and click **"Delete Account"**.

To confirm:
1. Type **DELETE** in the confirmation field
2. Enter your password (or re-authenticate via SSO)
3. Click **"Confirm Delete"**

> **Note:** You cannot delete your account if you are the last admin user. Assign the admin role to another user first.

---

## Admin Features

Users with the **admin** role have access to additional features.

### User Management

Navigate to **Admin > User Management** to manage application users.

![User Management](images/admin-user-management.png)
<!-- Screenshot: The admin user management page showing a list of users with roles and actions -->

Admin capabilities:

- View all registered users
- Add new user accounts
- Change user roles (user/admin)
- Disable or enable user accounts
- Reset user passwords

### Adding Users

Admins can create new user accounts directly from the User Management page. Click the **"Add User"** button to open the creation form.

![Add User Modal](images/admin-add-user.png)
<!-- Screenshot: The Add User modal showing email, name, role, and credential method fields -->

#### Required Fields

| Field | Description |
|-------|-------------|
| **Email** | The new user's email address (must be unique) |

#### Optional Fields

| Field | Description |
|-------|-------------|
| **First name** | The user's first name |
| **Last name** | The user's last name |
| **Role** | **User** (default) or **Admin** |

#### Credential Methods

Choose one of three methods for setting the new user's initial credentials:

| Method | Description |
|--------|-------------|
| **Send an email invite** | Sends the user an invite link to set their own password. The link expires after 24 hours and can only be used once. Requires SMTP to be configured. |
| **Set a password now** | You provide a password at creation time. The password must be at least 12 characters and include an uppercase letter, a lowercase letter, a number, and a special character. |
| **Generate a temporary password** | A temporary password is generated and displayed to you once after creation. Share it with the user out-of-band (e.g., in person or via a secure message). The user will be required to change it on first login. |

> **Note:** The email invite option is only available when SMTP is configured on the server. If SMTP is not configured, it will be greyed out and the default will be "Set a password now".

#### Upgrading Delegate-Only Users

If a user already exists as a [delegate](Shared-Access) (someone who was granted shared access but never created a full account), creating an account with the same email address will upgrade them to a full user while preserving all existing delegations.

> **Note:** The admin section only appears in the navigation if your user account has the admin role.
