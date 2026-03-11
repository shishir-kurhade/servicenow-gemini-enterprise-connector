# ServiceNow Connector Setup Guide for Gemini Enterprise
**ServiceNow Version:** Zurich
**Google Product:** Gemini Enterprise (Vertex AI Search)

---

## Overview

This guide walks through configuring a ServiceNow (Zurich) instance to allow Google Gemini Enterprise to connect and index ServiceNow data via OAuth 2.0. It covers all required ServiceNow-side configuration, common failure modes, and how to verify the setup is working.

Gemini Enterprise uses the **OAuth 2.0 Authorization Code flow** to authenticate with ServiceNow. This means ServiceNow acts as the OAuth provider and GCP acts as the OAuth client. A user must approve the consent screen once; after that the connector syncs automatically.

---

## Prerequisites

| Requirement | Details |
|---|---|
| ServiceNow instance | Zurich release, accessible over the internet |
| ServiceNow access | Admin role on the instance |
| GCP access | Gemini Enterprise app already created in Vertex AI Search |
| Browser | Chrome recommended (DevTools needed for troubleshooting) |

---

## Part 1 — ServiceNow Configuration

All steps in this section are performed inside your ServiceNow instance.

### Step 1 — Create the OAuth Application Registry

This record tells ServiceNow that Gemini Enterprise is a trusted external OAuth client.

1. In ServiceNow, navigate to **System OAuth > Application Registry**
2. Click **New**
3. Select **"Create an OAuth API endpoint for external clients"**
4. Fill in the following fields:

| Field | Value | Notes |
|---|---|---|
| **Name** | `Google Gemini Enterprise` | Any descriptive name |
| **Type** | `client` | Set automatically when using the above option — do not change |
| **Active** | Checked | Must be active |
| **Redirect URL** | *(see below)* | All four URIs, comma-separated |
| **Default Grant Type** | `authorization_code` | See critical note below |
| **Access Token Lifespan** | `1800` | 30 minutes |
| **Refresh Token Lifespan** | `8640000` | 100 days |

**Redirect URL field — paste this exact string (all four URIs, comma-separated, no spaces):**
```
https://vertexaisearch.cloud.google.com/console/oauth/default_oauth.html,https://vertexaisearch.cloud.google.com/oauth-redirect,https://vertexaisearch.cloud.google.com/v1/connectors/oauth/callback,https://vertexaisearch.cloud.google.com/connectors/oauth/callback
```

> All four URIs are registered because different versions of the Gemini Enterprise UI use different callback URLs. Registering all four prevents a redirect URI mismatch error regardless of which one GCP sends.

5. Click **Submit**
6. Re-open the record — ServiceNow auto-generates a **Client ID** and **Client Secret**
7. Copy both values — you will need them in Part 2

> **Important — Default Grant Type:** In ServiceNow Zurich, newly created OAuth Application Registry records default to `password` grant type. This **must be changed to `authorization_code`** before the GCP connector will work. The password grant bypasses the browser consent screen and cannot complete GCP's authorization flow.

---

### Step 2 — Add OAuth Scopes

Scopes define what access is granted when a token is issued. Without at least one scope, token issuance fails.

1. Open the OAuth Application Registry record created in Step 1
2. Scroll to the **OAuth Entity Scopes** related list at the bottom
3. Click **New** and fill in:

| Field | Value |
|---|---|
| **Name** | `useraccount` |
| **Label** | `User Account` |
| **Description** | `Read access to user account information` |
| **Is Default** | Checked |

4. Click **Submit**

---

### Step 3 — Add an OAuth Entity Profile

The entity profile defines which grant types the OAuth app supports for external clients. Without an `authorization_code` profile, ServiceNow has no policy permitting GCP to use the Authorization Code flow.

1. Open the OAuth Application Registry record
2. Scroll to the **OAuth Entity Profiles** related list
3. Click **New** and fill in:

| Field | Value |
|---|---|
| **Name** | `authorization_code_profile` |
| **Grant Types** | `authorization_code` |
| **Redirect URL** | *(same four comma-separated URIs from Step 1)* |

4. Click **Submit**

---

### Step 4 — Verify Connector User Roles

The user who approves the OAuth consent screen must have read access to all tables the connector will index. Verify the user has the following roles:

| Role | Table access granted |
|---|---|
| `admin` | Full access — sufficient on its own |
| `itil` | `incident`, `problem`, `change_request` |
| `knowledge` | `kb_knowledge` (Knowledge Base) |
| `catalog` | `sc_cat_item` (Service Catalog) |

**To check:**
1. Navigate to **User Administration > Users**
2. Open the user that will approve the OAuth consent
3. Open the **Roles** tab and confirm the required roles are present

> If this is a dedicated integration user (recommended for production), assign the minimum required roles rather than `admin`.

---

### Step 5 — Confirm Table Accessibility

Verify the connector user can read the tables to be indexed:

1. Navigate to **System Definition > Tables**
2. For each target table (`kb_knowledge`, `incident`, `sc_cat_item`), confirm the user has read access via **Access Controls** or by opening the table directly and checking that records load

Alternatively, test via the ServiceNow REST API Explorer:
```
GET /api/now/table/kb_knowledge?sysparm_limit=1
GET /api/now/table/incident?sysparm_limit=1
GET /api/now/table/sc_cat_item?sysparm_limit=1
```
Each should return HTTP 200 with a result.

---

### Step 6 — Note the OAuth Endpoints

These are fixed for every ServiceNow instance — no configuration needed, just record the URLs to enter in GCP:

| Field | URL pattern | Example |
|---|---|---|
| **Auth URI** | `https://<your-instance>.service-now.com/oauth_auth.do` | `https://dev367490.service-now.com/oauth_auth.do` |
| **Token URI** | `https://<your-instance>.service-now.com/oauth_token.do` | `https://dev367490.service-now.com/oauth_token.do` |

> Both endpoints return HTTP 401 on unauthenticated GET requests — this is expected and correct. They only respond fully to properly structured OAuth requests.

---

## Part 2 — Gemini Enterprise Connector Setup

Steps in this section are performed in the **Google Cloud Console**.

### Step 7 — Configure the Connector in the GE UI

1. Go to **Google Cloud Console > Vertex AI Search > Apps**
2. Open your Gemini Enterprise app
3. Navigate to **Data > Add Data Source > Third-party > ServiceNow**
4. Enter the following values:

| Field | Value |
|---|---|
| **ServiceNow Instance URL** | `https://<your-instance>.service-now.com` |
| **Auth URI** | `https://<your-instance>.service-now.com/oauth_auth.do` |
| **Token URI** | `https://<your-instance>.service-now.com/oauth_token.do` |
| **Client ID** | *(from Step 1)* |
| **Client Secret** | *(from Step 1)* |
| **Entities** | `kb_knowledge`, `incident`, `sc_cat_item` (catalog) |

5. Click **Authorize**

---

### Step 8 — Complete the OAuth Consent

When you click Authorize, GCP opens a new browser tab or redirects to ServiceNow:

1. You will land on **`/oauth_login.do`** — ServiceNow's OAuth-specific login page
   > Note: This is different from the standard `/login.do` page. ServiceNow intentionally clears the regular session and forces a fresh login at this step.
2. Log in with the ServiceNow user from Step 4
3. A consent screen appears listing the scopes requested
4. Click **Allow**
5. You are redirected back to the GCP Console — the connector status should change to **Active**

---

## Part 3 — How the OAuth Flow Works

Understanding the flow helps diagnose failures:

```
GCP Console
    │  User clicks "Authorize"
    ▼
<instance>/oauth_auth.do?response_type=code&client_id=<id>&redirect_uri=<uri>&state=<state>
    │  ServiceNow clears session → redirects to OAuth login
    ▼
<instance>/oauth_login.do
    │  User logs in and clicks Allow
    ▼
<redirect_uri>?code=<authorization_code>&state=<state>
    │  GCP server exchanges code for token (server-to-server)
    ▼
POST <instance>/oauth_token.do
    grant_type=authorization_code&code=<code>&client_id=<id>&client_secret=<secret>&redirect_uri=<uri>
    │
    ▼
{ "access_token": "...", "token_type": "Bearer", "expires_in": 1800 }
    │
    ▼
Connector authorized — begins indexing selected entities
```

---

## Part 4 — Troubleshooting

### "Error during authorization" in the GE UI

Work through this checklist in order:

| Check | How to verify | Fix |
|---|---|---|
| `default_grant_type` is `authorization_code` | OAuth Application Registry > Default Grant Type field | Change from `password` to `authorization_code` |
| At least one OAuth scope exists | OAuth Application Registry > OAuth Entity Scopes tab | Add `useraccount` scope |
| An `authorization_code` entity profile exists | OAuth Application Registry > OAuth Entity Profiles tab | Add profile with grant type `authorization_code` |
| All four redirect URIs are registered | OAuth Application Registry > Redirect URL field | Paste all four comma-separated URIs |
| Auth URI and Token URI are entered in GCP | GCP connector settings | Enter `oauth_auth.do` and `oauth_token.do` URLs |
| The OAuth app is Active | OAuth Application Registry > Active checkbox | Check the Active box |
| The instance is awake (PDI only) | Visit the instance URL in a browser | Wait for the instance to wake, then retry |

### "unauthorized_client" error

This means ServiceNow rejected the client credentials. Most common causes:

- The redirect URI GCP sent does not exactly match any registered URI
- The OAuth app type is `oauth_provider` instead of `client`
- The Client ID or Client Secret was entered incorrectly in GCP

**To find the exact redirect URI GCP sends:**
1. Open Chrome DevTools (F12) > **Network** tab > check **Preserve log**
2. Click **Authorize** in the GCP Console
3. In the Network tab, find the request to your ServiceNow instance
4. Look for `redirect_uri=` in the request URL
5. URL-decode the value and add it to the Redirect URL field in ServiceNow if not already present

### Client Secret is unknown or lost

The ServiceNow UI shows the client secret when you open the OAuth Application Registry record. If it is masked:

1. Open the record in ServiceNow
2. Click the **lock icon** or **eye icon** next to the Client Secret field to reveal it
3. Copy the value

If you cannot retrieve it, reset it by patching the record via the ServiceNow REST API:
```bash
curl -X PATCH \
  "https://<instance>.service-now.com/api/now/table/oauth_entity/<sys_id>" \
  -u "admin:<password>" \
  -H "Content-Type: application/json" \
  -d '{"client_secret": "your-new-known-secret"}'
```
Then enter the new value in GCP.

### No results returned by the connector

- The initial index build takes 30–60 minutes after the connector is authorized
- For `kb_knowledge`, only articles with `workflow_state=published` are indexed by default
- Check the connector status in the GCP Console — it should show a document count once indexing completes

### PDI (Developer Instance) specific issues

ServiceNow developer instances (`dev####.service-now.com`) have additional constraints:

| Issue | Cause | Fix |
|---|---|---|
| Auth fails intermittently | Instance hibernates after inactivity | Visit the instance URL before authorizing to ensure it is awake |
| OAuth tokens expire mid-sync | Hibernation interrupts token refresh | Keep the instance active during initial indexing |
| Connector cannot be used in production | PDI terms of service | Use a sub-production or production instance for production workloads |

---

## Part 5 — Final Configuration Reference

### ServiceNow OAuth Application Registry — Complete Field List

| Field | Required Value |
|---|---|
| Name | Any descriptive name |
| Type | `client` |
| Active | `true` |
| Default Grant Type | `authorization_code` |
| Redirect URL | All four Google callback URIs, comma-separated |
| Access Token Lifespan | `1800` (30 minutes) |
| Refresh Token Lifespan | `8640000` (100 days minimum) |
| OAuth Entity Scope | `useraccount` (is_default = true) |
| OAuth Entity Profile | `authorization_code` grant type |

### GCP Connector — Complete Field List

| Field | Value |
|---|---|
| ServiceNow Instance URL | `https://<instance>.service-now.com` |
| Auth URI | `https://<instance>.service-now.com/oauth_auth.do` |
| Token URI | `https://<instance>.service-now.com/oauth_token.do` |
| Client ID | From OAuth Application Registry |
| Client Secret | From OAuth Application Registry |
| Entities | `kb_knowledge`, `incident`, `sc_cat_item` |

### All Four Redirect URIs

```
https://vertexaisearch.cloud.google.com/console/oauth/default_oauth.html
https://vertexaisearch.cloud.google.com/oauth-redirect
https://vertexaisearch.cloud.google.com/v1/connectors/oauth/callback
https://vertexaisearch.cloud.google.com/connectors/oauth/callback
```

---

## Part 6 — ServiceNow Tables Reference

| GE Entity Name | ServiceNow Table | Default Fields Indexed | Filter Applied |
|---|---|---|---|
| Knowledge Base | `kb_knowledge` | `short_description`, `text`, `category`, `topic`, `author`, `workflow_state` | `workflow_state=published` |
| Incidents | `incident` | `number`, `short_description`, `description`, `state`, `priority`, `category`, `opened_at` | None |
| Service Catalog | `sc_cat_item` | `name`, `short_description`, `description`, `category`, `active`, `price` | None |

---

*Guide based on: ServiceNow Zurich, Gemini Enterprise (Vertex AI Search), March 2026*
