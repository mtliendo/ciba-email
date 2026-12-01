# Getting started with the Simple CIBA Example

This is the customer-zero path for the Simple CIBA Example. Follow it in order and you will prove the important part of the demo: the app never writes to Google Calendar when the event is drafted. It writes only after the signed-in user approves the exact request from their email.

You have two ways to start:

- **Use the hosted demo** when you only need to validate the user experience.
- **Run it locally** when you want to test the setup the way a customer would.

Do not write real passwords, client secrets, access tokens, or refresh tokens in issues, pull requests, screenshots, or notes. Use the credential store your team already approved.

## What success looks like

| Check | Expected result |
| --- | --- |
| Open the app while signed out | **Sign in to start** is visible |
| Sign in with a verified email address | The calendar connection step and event form are visible |
| Connect Google Calendar | **Google Calendar connected** appears after consent |
| Request approval for a future event | Auth0 sends an email to the signed-in user's verified address |
| Compare the app and email | The event title, UTC start, duration, and request code match before approval |
| Approve the email request | The app reaches **Approved · Event created** and the event appears on the user's primary Google Calendar |
| Decline the email request | The app shows **Approval declined** ("No event was created."), and nothing appears in Google Calendar |
| Let the request expire | The app shows **Approval expired**, and nothing appears in Google Calendar |

The approval email is the security boundary. Do not approve a request whose event details or request code do not match the app.

## Part 1: Validate the hosted demo

Use this path for a quick QA pass. Use a private browser window if you want a clean session. Open the deployment under test: production, or the Vercel preview URL supplied with the pull request.

1. Open the app and confirm that **Sign in to start** is visible.
2. Sign in with the designated test user. The user must have a verified email address that you can read.
3. If the app says offline access is missing, stop. Sign out and sign in again after the application configuration is fixed; approving cannot work without a refresh token.
4. Select **Connect Google Calendar**. Complete the Google consent flow with the test Google account and return to the app. Confirm **Google Calendar connected**.
5. Enter an event title, a future start time in the browser's local time zone, and a duration. Select **Review event**.
6. Check the local and UTC start times. Select **Request email approval**.
7. Open the approval email. Compare the event details and request code with the pending request in the app.
8. Approve the request. Auth0's default hosted review screen only shows **Accept** and **Decline**. It does not show the event details or request code, so verify both in the email before clicking through. Return to the app and wait for **Approved · Event created**.
9. Select **Open in Google Calendar** directly under **Approved · Event created**. Confirm the title, start time, and duration. Google Calendar displays the event in the Calendar account's own time zone, which may differ from the browser's time zone while representing the same instant. The demo uses `sendUpdates=none`, so attendees are not notified.
10. Request another approval and decline it. Confirm that the app shows **Approval declined** ("No event was created.") and Google Calendar does not gain an event.
11. If time allows, request another approval and let it expire. Confirm that the app shows **Approval expired** and Google Calendar does not gain an event.

If approval succeeds but the app says Calendar access is missing, reconnect Google Calendar and request a new approval. Do not treat the old approved request as retried automatically; check Calendar before making another request.

## Part 2: Configure Auth0 and Google from scratch

Use a tenant that supports CIBA email notifications and Token Vault. Auth0 documents CIBA as an Enterprise plan or add-on feature. Use a dedicated Google connection for this demo; do not add Calendar write scope to a shared demo connection.

### 1. Register the web application

1. In the Auth0 Dashboard, go to **Applications → Applications → Create Application**.
2. Set **Name** to `Simple CIBA Example`.
3. Choose **Regular Web Application**.
4. Create it.

![Create a Regular Web Application named Simple CIBA Example](getting-started/01-create-app-modal.png)

This is a confidential Next.js application. It is not a single-page application. The client secret stays on the Next.js server and never uses a `NEXT_PUBLIC_` environment variable.

Official reference: [Register Regular Web Applications](https://auth0.com/docs/get-started/auth0-overview/create-applications/regular-web-apps).

### 2. Configure application URLs

Open the application's **URLs** tab. For local development, configure:

| Setting | Local value |
| --- | --- |
| Allowed Callback URLs | `http://localhost:3000/auth/callback` |
| Allowed Logout URLs | `http://localhost:3000` |
| Allowed Web Origins | `http://localhost:3000` |

For a hosted deployment, add the same shapes with the deployment origin. If you use Vercel preview deployments, add the preview URL shape your team uses. The reference tenant uses these hosted entries:

| Setting | Hosted values |
| --- | --- |
| Allowed Callback URLs | `https://ciba-email.vercel.app/auth/callback`, `https://ciba-email-*.vercel.app/auth/callback` |
| Allowed Logout URLs | `https://ciba-email.vercel.app`, `https://ciba-email-*.vercel.app` |
| Allowed Web Origins | `https://ciba-email.vercel.app`, `https://ciba-email-*.vercel.app` |

![Configured callback, logout, and web origin URLs](getting-started/02-app-urls-configured.png)

Save the changes. Auth0 says application changes can take a short time to take effect, so retry once after a brief wait before debugging a brand-new configuration.

### 3. Enable the required grant types

Open **Advanced Settings → Grant Types**. The demo requires:

- **Authorization Code**
- **Refresh Token**
- **Client Initiated Backchannel Authentication (CIBA)**
- **Token Vault**

![Grant types enabled for the Simple CIBA Example](getting-started/03-app-grant-types.png)

The CIBA grant is `urn:openid:params:grant-type:ciba`. The Token Vault exchange grant is `urn:auth0:params:oauth:grant-type:token-exchange:federated-connection-access-token`.

Official reference: [Configure Client-Initiated Backchannel Authentication](https://auth0.com/docs/get-started/applications/configure-client-initiated-backchannel-authentication).

### 4. Enable email as the CIBA notification channel

In the application's **Settings → Client-Initiated Backchannel Authentication (CIBA) → Notification Channels** section, enable **Email**. Disable **Guardian Push** when Guardian is not configured on the tenant. The demo requests a 600 second approval expiry. Auth0 uses email for CIBA requests with `requested_expiry` values from 301 through 259200 seconds when that channel is enabled.

![Email enabled as the CIBA notification channel](getting-started/04-app-ciba-email-channel.png)

Auth0's built-in email provider is acceptable for testing. Production needs a configured email provider and an Asynchronous Approval template that your team has reviewed.

### 5. Authorize the My Account API for Connected Accounts

1. Go to **Applications → APIs** and activate the **Auth0 My Account API** if it is not already active.
2. Open the application's **API Access** tab.
3. Under **User-delegated Access**, authorize the **Auth0 My Account API**.
4. Grant `create:me:connected_accounts`.
5. Save.

![My Account API user-delegated access with the connected-account create permission](getting-started/05-app-my-account-api.png)

Auth0's Connected Accounts documentation describes the broader Connected Accounts scopes. This demo only needs the create permission because it starts the connection flow and does not manage existing connected accounts.

Official reference: [Connected Accounts for Token Vault](https://auth0.com/docs/secure/call-apis-on-users-behalf/token-vault/connected-accounts-for-token-vault).

### 6. Configure refresh tokens and MRRT

The app needs a refresh token so the server can exchange through Token Vault after approval.

1. In the application settings, use a non-rotating, time-limited refresh token policy suitable for a demo tenant.
2. Under **Multi-Resource Refresh Token**, select **Edit Configuration**.
3. Enable the **Auth0 My Account API** for MRRT.
4. In the My Account API settings, allow skipping user consent if your tenant asks for it as part of the MRRT setup.

![Multi-Resource Refresh Token enabled for the Auth0 My Account API](getting-started/06-app-mrrt-policy.png)

Sign out and sign in again after changing refresh token or API access settings. Existing sessions do not pick up every change.

Official references: [Configure Refresh Token Expiration](https://auth0.com/docs/secure/tokens/refresh-tokens/configure-refresh-token-expiration) and [Multi-Resource Refresh Token](https://auth0.com/docs/secure/tokens/refresh-tokens/multi-resource-refresh-token).

### 7. Create the Google OAuth client

1. In Google Cloud, create or choose the project for this demo.
2. Enable the **Google Calendar API**.
3. Configure the OAuth consent screen for testing and add the Google test user.
4. Create an OAuth **Web application** client.
5. Add the Auth0 callback shown for your tenant, normally `https://YOUR_AUTH0_DOMAIN/login/callback`.
6. Copy the Google client ID and secret into the Auth0 social connection you create in the next step.

Keep this Google client dedicated to the demo. Do not widen scopes on a shared demo client.

Official references: [Google Calendar API](https://developers.google.com/calendar/api) and [Google OAuth scopes](https://developers.google.com/workspace/calendar/api/auth).

### 8. Configure the Google connection for Token Vault

1. In Auth0, create or open the dedicated Google social connection. The reference tenant uses `ciba-calendar-qa`.
2. Enter the Google client ID and secret.
3. Set **Purpose** to **Authentication and Connected Accounts for Token Vault**.
4. Enable offline access when Auth0 prompts for it.
5. Allow only the Calendar scope the app needs: `https://www.googleapis.com/auth/calendar.events.owned`.
6. Save.

![Google connection configured for authentication and Connected Accounts for Token Vault](getting-started/08-google-connection-token-vault.png)

`calendar.events.owned` lets the app see, create, change, and delete events on calendars the user owns. It is narrower than access to every calendar the user can access. The app only inserts into the signed-in user's primary calendar.

Official reference: [Configure Token Vault](https://auth0.com/docs/secure/call-apis-on-users-behalf/token-vault/configure-token-vault).

### 9. Enable only the intended connections

Open the application's **Connections** tab.

- Enable the login connection testers should use, such as `Username-Password-Authentication`.
- Enable the dedicated Google connection, such as `ciba-calendar-qa`.
- Disable unrelated Google or demo connections for this application.

![Application connections limited to the test database and dedicated Google connection](getting-started/07-app-connections.png)

Review this even if you did not change any connection settings. New applications can inherit tenant connections you did not intend to expose.

### 10. Collect the application configuration

From the application, copy:

- Auth0 domain, as a hostname only. Example: `your-tenant.us.auth0.com`.
- Client ID.
- Client secret.

Generate a separate `AUTH0_SECRET` for each deployed environment:

```bash
openssl rand -hex 32
```

Never reuse the client secret as `AUTH0_SECRET`. They protect different things.

## Part 3: Run locally

### Prerequisites

- Node **24**.
- pnpm through Corepack.
- The Auth0 and Google configuration from Part 2.
- A verified email address and Google Calendar account for the same tester.

### Install and configure

```bash
git clone https://github.com/mtliendo/ciba-email.git
cd ciba-email
corepack pnpm install --frozen-lockfile
cp .env.example .env.local
openssl rand -hex 32
```

Edit `.env.local` so it matches this block. Use the generated value as `AUTH0_SECRET`, and use your dedicated Google connection name as `AUTH0_GOOGLE_CONNECTION`:

```dotenv
AUTH0_DOMAIN=your-tenant.us.auth0.com
AUTH0_CLIENT_ID=your-client-id
AUTH0_CLIENT_SECRET=your-client-secret
AUTH0_SECRET=your-random-64-character-hex-secret
APP_BASE_URL=http://localhost:3000
AUTH0_GOOGLE_CONNECTION=ciba-calendar-qa
```

`AUTH0_DOMAIN` is only the hostname. Do not include `https://` or a trailing slash.

Leave `AUTH0_CIBA_REVIEW_AUDIENCE` unset for the customer-zero path. The app and email still show the event binding without the optional hosted review customization.

### Start the app

```bash
corepack pnpm dev
```

Open <http://localhost:3000> and repeat the acceptance checks from Part 1.

## Part 4: Deploy when local QA passes

The short path is:

1. Add the production callback, logout, and web origin URLs in Auth0.
2. Configure the same Auth0 environment variables in Vercel. Set `APP_BASE_URL` to the production origin.
3. Generate a new `AUTH0_SECRET` for production.
4. Deploy the app.
5. Sign in again on the hosted app.
6. Repeat the hosted acceptance checks.

For preview deployments, `APP_BASE_URL` must match the exact preview origin, and that exact callback shape must be allowed in Auth0. If wildcard preview URLs are used, verify Auth0 accepts the wildcard before QA starts.

## Optional: show the event on Auth0's hosted review screen

This is not required for QA sign-off. Auth0's default review screen only shows Accept and Decline. The app already shows the pending event, and the email carries the binding details.

Use the hosted review only when all of these are true:

- The tenant uses a verified custom domain.
- The Universal Login page template supports prompt partials.
- A dedicated Rich Authorization Requests API accepts the `ciba_email_calendar_event` authorization details type.
- `AUTH0_CIBA_REVIEW_AUDIENCE` is set to that API identifier.

The repository has the reference Liquid snippet at [docs/auth0-calendar-review.liquid](auth0-calendar-review.liquid). Read the README's hosted-review section before enabling it, and verify that unrelated consent screens are unchanged.

Official reference: [Configure Rich Authorization Requests](https://auth0.com/docs/get-started/apis/configure-rich-authorization-requests).

## Troubleshooting

| Symptom | First thing to check |
| --- | --- |
| Auth0 rejects the callback or logout | The URLs must match exactly, including scheme, port, path, and no trailing slash. |
| The tester cannot choose the expected sign-in method | Open the application's **Connections** tab and disable unintended connections. |
| The app says the email is not verified | Verify the user's email in Auth0, then sign out and back in. |
| The app says offline access is missing | Confirm the Refresh Token grant is enabled and the sign-in request can use `offline_access`. Then sign out and back in. |
| No approval email arrives | Confirm the Email CIBA channel is enabled, the tenant email provider works, and the user email is verified. The app requests 600 seconds, which is in Auth0's email-channel range. |
| The app says it cannot request email approval | Check the CIBA grant, client authentication method, client ID, client secret, and tenant CIBA support. |
| Approval succeeds but Calendar access is missing | Reconnect Google Calendar. Confirm the connection purpose includes Connected Accounts for Token Vault and the Calendar scope is exactly `https://www.googleapis.com/auth/calendar.events.owned`. |
| Google consent does not offer Calendar access | Check the Google OAuth client, Calendar API enablement, consent-screen test user, connection scopes, and `AUTH0_GOOGLE_CONNECTION`. |
| The user connects Google but no refresh token is available server-side | Check MRRT, the My Account API grant, refresh token settings, and whether the user signed in after the latest configuration change. |
| The event is created once but a repeated approval does nothing new | CIBA responses are single-use and the Calendar event ID is stable. Check Calendar before requesting another approval. |
| The hosted review screen does not show the event | Leave `AUTH0_CIBA_REVIEW_AUDIENCE` unset. That customization is optional and requires a verified custom domain plus a RAR API. |

## QA sign-off

A passing customer-zero run means you can answer yes to all of these:

- The hosted or local app signs in a user with a verified email address.
- Google Calendar connects through the dedicated connection.
- The app shows the exact event before the approval request is sent.
- The approval email goes to the signed-in user's verified address.
- The app and email details match before approval.
- Approval creates exactly one matching primary-calendar event.
- Decline does not create an event.
- Expiration does not create an event.
- The app does not display access tokens or refresh tokens.
- No secret or token was pasted into the repo, an issue, or a pull request.
