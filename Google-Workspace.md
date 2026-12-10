# Google Workspace

This guide walks you through connecting your scout group's Google Workspace to ScoutID, so that members can sign in to Google with their Scoutnet credentials.

The setup has two parts:
1. **Request the connection** — send ScoutID the information needed to configure the login
2. **Configure Google Admin Console** — set up SSO and point Google to ScoutID

You will also want to set up automatic user synchronisation so that Google accounts are created and kept in sync with your Scoutnet membership list.

---

## Step 1 — Request the connection

Send an email to **scoutid@scouterna.se** with the following information:

- Your **scout group name** and **group ID number** (visible in Scoutnet under your profile → Primary group → ID)
- Your **Google Workspace domain** (e.g. `malarscouterna.se`)
- A **contact person** (name and email)

ScoutID will configure the connection and send you back:
- A **Client ID**
- A **Client Secret**

---

## Step 2 — Configure Google Admin Console

1. Go to [admin.google.com](https://admin.google.com) and sign in as a Google Workspace administrator
2. Navigate to **Security** → **Authentication** → **SSO with third-party IdP**
3. Click **Add OIDC profile** and fill in the following:

| Field | Value |
|---|---|
| SSO profile name | ScoutID (or any name you prefer) |
| Client ID | *(from ScoutID, see Step 1)* |
| Client secret | *(from ScoutID, see Step 1)* |
| Issuer URL | `https://id.scouterna.se/realms/scoutid/` |
| Change password URL | `https://scoutnet.se/f/request_password` |

4. Save the profile. Google will display a **Redirect URI** — copy it.
5. Send the Redirect URI back to **scoutid@scouterna.se** so it can be registered on the ScoutID side.

Once ScoutID confirms the redirect URI has been added, the SSO connection is active and ready to be activated given that you have a user synchronisation, see step 4.

---

## Step 3 — Activate your SSO profile

After the setup is complete, you need to activate the newly created SSO profile. You do this under **Security** → **Authentication** → **SSO with third-party IdP** under **Manage SSO** on your Google Workspace admin page. You this via the prompted **SSO profile assignment** setup, choose you OIDC profile, leave the settings on the next step untouched and then hit save.

### For legacy ScoutID users: Swap the old SSO SAML profile

If you already have a SSO SAML setup using legacy ScoutID, you need to make sure that you disable the existing profile, and choose the newly created OIDC profile instead. You do this under **Security** → **Authentication** → **SSO with third-party IdP** under **Manage SSO** on your Google Workspace admin page. 
How exactly this is done differ slighly depending on the method used for your old SAML setup, but should be pretty straight forward.

---

## Step 4 — Set up user synchronisation

SSO lets existing Google accounts sign in via ScoutID, but it does not automatically create accounts for your members. For that, use [Google-Scoutnet-synk](https://github.com/Scouterna/Google-Scoutnet-synk) — a tool maintained by Scouterna that syncs members from Scoutnet to Google Workspace.

The sync tool:
- Creates Google accounts for members in the form `fornamn.efternamn@yourdomän.se`
- Keeps accounts up to date as members join or leave
- Disables accounts that no longer match your membership criteria
- Requires no manual password management when ScoutID SSO is in use

See the [Google-Scoutnet-synk repository](https://github.com/Scouterna/Google-Scoutnet-synk) for setup instructions.

---

## Signing in

Once everything is configured, members can sign in to Google services using their Scoutnet credentials (personal identity number and Scoutnet password). They will be redirected to the ScoutID login page and back to Google upon success.
