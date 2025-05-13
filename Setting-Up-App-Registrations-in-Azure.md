This guide explains how to set up the required app registrations in Azure for the **Self-Service Ticket Submission** system. The system consists of two app registrations:

1. **Self-Service Ticket Submission API**: Represents the server that needs to be authenticated.
2. **Self-Service Ticket Submission Authenticator**: Represents the app that the Windows client uses to access the API in Entra.

---

## Step 1: Create the API App Registration

1. Navigate to the **Azure Portal** and go to **Azure Active Directory** > **App registrations**.
2. Click **New registration** and configure the following:
   - **Name**: `Self-Service Ticket Submission API`
   - **Supported account types**: `Accounts in this organizational directory only (AzureADMyOrg)`
   - **Redirect URI**: Leave this blank for now.
3. Click **Register**.

### Configure the API App Registration

1. Go to the **Expose an API** section.
2. Click **Edit** next to **Application ID URI** and set it to:
   ```
   api://<application-id>
   ```
   Replace `<application-id>` with the **Application (client) ID** of the app registration.
3. Add a new scope:
   - **Scope name**: `Tickets.Create`
   - **Admin consent display name**: `Create Tickets`
   - **Admin consent description**: `Allows the app to create a ticket and verify the creation of that ticket`
   - **Who can consent**: `Admins and users`
   - **State**: Enabled
4. Save the scope.

---

## Step 2: Create the Authenticator App Registration

1. Go back to **Azure Active Directory** > **App registrations** and click **New registration**.
2. Configure the following:
   - **Name**: `Self-Service Ticket Submission Authenticator`
   - **Supported account types**: `Accounts in this organizational directory only (AzureADMyOrg)`
   - **Redirect URI**: Set to:
     ```
     ms-appx-web://microsoft.aad.brokerplugin/<application-id>
     ```
     Replace `<application-id>` with the **Application (client) ID** of the app registration.
3. Click **Register**.

### Configure the Authenticator App Registration

1. Go to the **API permissions** section.
2. Click **Add a permission** and select **Microsoft Graph**:
   - Add the following delegated permissions:
     - `openid`
     - `profile`
3. Add another permission for the **Self-Service Ticket Submission API**:
   - Select **APIs my organization uses**.
   - Search for the **API App Registration** created earlier.
   - Add the `Tickets.Create` scope.
4. **(Recommended)** Click **Grant admin consent** for the permissions. Without this, the user will likely be required to log in interactively to the tool, instead of using their Windows credentials in the background.

5. Go to the **Authentication** section:
   - Ensure **Default client type** is set to `Yes` for public client flows. This app qualifies as needing **SSO for domain-joined Windows (Windows Integrated Auth Flow)**

---

## Step 3: Link the Authenticator to the API

1. Go to the **API App Registration** > **Expose an API**.
2. Under **Authorized client applications**, add the **Application (client) ID** of the Authenticator app registration.
3. Save the changes.

---

## Step 4: Test the Configuration

1. Use the **Authenticator App Registration** credentials in the Windows client application.
2. Ensure the client can successfully authenticate and access the `Tickets.Create` scope in the **API App Registration**.

---

## Example JSON Representations

### API App Registration

```json
{
  "id": "<api-app-registration-id>",
  "appId": "<api-application-id>",
  "displayName": "Self-Service Ticket Submission API",
  "identifierUris": [
    "api://<api-application-id>"
  ],
  "api": {
    "oauth2PermissionScopes": [
      {
        "id": "<scope-id>",
        "value": "Tickets.Create",
        "adminConsentDisplayName": "Create Tickets",
        "adminConsentDescription": "Allows the app to create a ticket and verify the creation of that ticket",
        "isEnabled": true
      }
    ]
  }
}
```

### Authenticator App Registration

```json
{
  "id": "<authenticator-app-registration-id>",
  "appId": "<authenticator-application-id>",
  "displayName": "Self-Service Ticket Submission Authenticator",
  "publicClient": {
    "redirectUris": [
      "ms-appx-web://microsoft.aad.brokerplugin/<authenticator-application-id>"
    ]
  },
  "requiredResourceAccess": [
    {
      "resourceAppId": "<api-application-id>",
      "resourceAccess": [
        {
          "id": "<scope-id>",
          "type": "Scope"
        }
      ]
    }
  ]
}
```

Replace `<api-app-registration-id>`, `<api-application-id>`, `<authenticator-app-registration-id>`, `<authenticator-application-id>`, and `<scope-id>` with the actual values from your Azure setup.

---

This setup ensures secure communication between the Windows client and the API using Azure AD authentication.