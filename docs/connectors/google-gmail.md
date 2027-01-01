---
title: Gmail Connector
sidebar_label: Gmail
description: Manage messages and labels in Gmail.
---

![Gmail](./assets/google-gmail.png#connector-icon)
[Gmail](https://workspace.google.com/products/gmail/) is Google's email service for personal and business use.
This component sends, reads, filters, and manages messages and labels in Gmail accounts, and configures push notifications for real-time mailbox updates.

## API Documentation

This component was built using the [Gmail API Documentation](https://developers.google.com/workspace/gmail/api/guides).

## Connections

### OAuth 2.0 {#oauth2}

Authenticate using OAuth 2.0.

:::note[Build-Only Connection Available]
If **Components** > **Gmail** > **Connections** lists a **Build Only** connection, it can be used for development, testing and proofs of concept without creating an OAuth app. It cannot be used in production or by customers, so complete the steps below before deploying.
:::

The Gmail component authenticates requests through the Google Cloud Platform (GCP) OAuth 2.0 service.

To create a Gmail OAuth 2.0 app, a Google Developer account is required. Sign up at [console.cloud.google.com](https://console.cloud.google.com/).

#### Prerequisites

- Google Cloud Platform account with billing enabled
- Access to create and configure GCP projects

#### Setup Steps

1. Open the [Gmail API console](https://console.cloud.google.com/marketplace/product/google/gmail.googleapis.com)
2. Click **ENABLE** to enable the Gmail API for the project
3. From the sidebar, select **APIs & Services** → **Credentials**
4. Configure the OAuth consent screen:
   1. Click **CONFIGURE CONSENT SCREEN**
   2. Select **External** as the **User Type** (for customer-facing integrations)
   3. Fill in the required fields:
      - App name (company or product name)
      - Support email
      - App logo (optional but recommended)
      - Application domain
   4. Click **Save and Continue**
   5. On the Scopes page, add required scopes for the integration:
      - `https://mail.google.com/` for full Gmail access, or
      - Specific scopes like `https://www.googleapis.com/auth/gmail.readonly` and `https://www.googleapis.com/auth/gmail.send`
   6. Click **Save and Continue**
   7. Add test users for testing purposes (required before publishing)
   8. Review the summary and click **Back to Dashboard**
5. Create OAuth 2.0 credentials:
   1. Navigate to **Credentials** from the sidebar
   2. Click **+ CREATE CREDENTIALS** → **OAuth Client ID**
   3. Select **Web application** as the **Application type**
   4. Under **Authorized redirect URIs**, add the OAuth 2.0 callback URL: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
   5. Click **CREATE**
6. Copy the **Client ID** and **Client Secret** that are generated

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the GCP Console
- For **Scopes**, use one of the following configurations:
  - Full access (default):
    ```
    https://mail.google.com/ https://www.googleapis.com/auth/pubsub
    ```
  - Limited access (example):
    ```
    https://www.googleapis.com/auth/gmail.readonly https://www.googleapis.com/auth/gmail.send https://www.googleapis.com/auth/pubsub
    ```
  - The `https://www.googleapis.com/auth/pubsub` scope is required by the **Managed Push Notification Events** trigger, which creates and deletes the Pub/Sub topic and subscription
  - Refer to [Gmail API Scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) for additional scope options

#### App Verification

Google requires OAuth apps that request access to user data to pass a verification review before being deployed at scale. This process ensures the app complies with Google's API Services User Data Policy, accurately represents its functionality, and handles user data responsibly.

Google OAuth apps pass through three stages before they are ready for production use.

**Testing (unpublished):** The app is only accessible to users manually added as test users in the OAuth consent screen. Up to 100 test users are allowed. All other users receive an error. This is the expected state during initial development.

**Published, unverified:** After publishing the app, all Google users can authenticate. However, for restricted scopes, users see a **"This app isn't verified"** warning. Users can proceed by clicking **Advanced** → **Go to [app name] (unsafe)**, but this warning reduces trust and may be blocked by organizations with strict Google Workspace policies.

**Verified:** Google has reviewed and approved the app. No warning is shown. Verification is required before deploying to production users.

#### Publishing the App

Publishing is required before any users outside the test list can authenticate:

1. In the [Google Cloud Console](https://console.cloud.google.com/), navigate to **APIs & Services** → **OAuth consent screen**
2. Click **PUBLISH APP** and confirm

#### Requesting Verification

This component uses **restricted scopes** (`https://mail.google.com/`). Restricted scopes require a security assessment in addition to standard sensitive scope verification:

1. On the **OAuth consent screen**, click **Prepare for verification**
2. Provide a privacy policy URL, authorized domain, and app logo
3. Arrange a **security assessment** with a [Google-approved assessor](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification). This is required for restricted scopes
4. Submit for review. Restricted scope reviews can take longer than sensitive scope reviews

Refer to [Google's OAuth consent screen documentation](https://support.google.com/cloud/answer/13463073) for the full verification requirements.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                           | Default                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Scopes        | Space-separated list of OAuth permission scopes. See [Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) for available scopes.                                                       | https://mail.google.com/ https://www.googleapis.com/auth/pubsub |
| Client ID     | The Client ID from the Google Cloud Console. Navigate to APIs & Services > Credentials to find this value. See [Create access credentials](https://developers.google.com/workspace/guides/create-credentials).     |                                                                 |
| Client Secret | The Client Secret from the Google Cloud Console. Navigate to APIs & Services > Credentials to find this value. See [Create access credentials](https://developers.google.com/workspace/guides/create-credentials). |                                                                 |

### Service Account {#gmailserviceaccount}

Authenticate using a Google service account with domain-wide delegation.

The **Service Account** authentication method allows Gmail actions to run on behalf of Google Workspace users without requiring individual user authorization. This method is ideal for server-to-server integrations within a Google Workspace organization, automated workflows that need to access multiple users' Gmail accounts, and scenarios where individual user OAuth consent is not feasible. For customer facing integrations where each end user needs to authorize access, the OAuth 2.0 connection is recommended.

#### Prerequisites

- Google Cloud Platform (GCP) project with billing enabled
- Google Workspace administrator access
- Gmail API enabled in the GCP project

#### Setup Steps

**1. Create a Service Account**

1. Navigate to the [Google Cloud Platform Console](https://console.cloud.google.com/)
2. Go to **IAM & Admin** > **Service Accounts**
3. Click **Create Service Account**
4. Enter a name and description for the service account
5. Click **Create and Continue**
6. Click **Done** (no roles are required for Gmail API access)

**2. Generate a Service Account Key**

1. Click on the newly created service account
2. Navigate to the **Keys** tab
3. Click **Add Key** > **Create new key**
4. Select **JSON** as the key type
5. Click **Create**
6. A JSON file will be downloaded. This key **contains sensitive data** and should be stored securely
7. Take note of the **Client ID** from the JSON file (required for domain wide delegation)

**3. Enable Domain Wide Delegation**

Service accounts require domain wide delegation to access Gmail data. Without this configuration, authentication will fail.

1. Login to the [Google Workspace](https://workspace.google.com/) domain's Admin console and navigate to **Main menu** > **Security** > **Access and data control** > **API Controls**
2. In the **Domain wide delegation** pane, select **Manage Domain Wide Delegation**
3. Click **Add new**
4. In the **Client ID** field, enter the service account's Client ID (found in the JSON key file)
5. In the **OAuth scopes (comma delimited)** field, enter the scopes the application needs:
   - For full Gmail access (the connection's default scopes): `https://mail.google.com/,https://www.googleapis.com/auth/pubsub`
   - For read only access: `https://www.googleapis.com/auth/gmail.readonly`
   - For multiple scopes: `https://www.googleapis.com/auth/gmail.readonly,https://www.googleapis.com/auth/gmail.send`
6. Click **Authorize**

For more information on Gmail API scopes, refer to the [Gmail API documentation](https://developers.google.com/workspace/gmail/api/auth/scopes).

#### Configure the Connection

1. Add a Gmail action to the integration that uses the **Service Account** connection
2. In the **Service Account Key File** field, paste the entire contents of the JSON file downloaded in the setup steps
3. In the **User** field, enter the email address of the Google Workspace user to impersonate (e.g., `support@company.com`)
4. (Optional) In the **Scopes** field, specify custom scopes if needed. The default is `https://mail.google.com/ https://www.googleapis.com/auth/pubsub`, which provides full Gmail API access and the Pub/Sub access used by the push notification triggers

| Input                    | Comments                                                                                                                                                                                                     | Default                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| Service Account Key File | The JSON key file for the Google Service Account. Paste the entire contents of the downloaded JSON file. See [Create access credentials](https://developers.google.com/workspace/guides/create-credentials). |                                                                 |
| User                     | The Google Workspace user email address to impersonate. This must be a valid user in the Workspace domain.                                                                                                   |                                                                 |
| Scopes                   | Space-separated list of OAuth permission scopes. See [Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) for available scopes.                                                 | https://mail.google.com/ https://www.googleapis.com/auth/pubsub |

## Triggers

### Managed Push Notification Events {#managedpushnotificationevents}

Receive mailbox event notifications from Gmail. Automatically creates and manages a Push Notifications subscription for mailbox events when the instance is deployed, and removes the subscription when the instance is deleted.

> **Creates webhook:** This trigger configures a webhook in Gmail when your %WORKFLOW% is enabled.

| Input           | Comments                                                                                                                                                                                                                                                     | Default         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection      | The connection to use for Gmail authorization.                                                                                                                                                                                                               |                 |
| Gmail User ID   | The user ID or email address to query. Use 'me' for the currently authenticated user (default).                                                                                                                                                              | me              |
| Project ID      | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                                                                |                 |
| Topic ID        | The ID of the Pub/Sub topic to be created. Must be between 3 and 15 characters long, start with a letter, and contain only letters, numbers, dashes (-), periods (.), underscores (_), tildes (~), percents (%) or plus signs (+). Cannot start with 'goog'. |                 |
| Subscription ID | The ID of the subscription to be created. Must be between 3 and 15 characters long, start with a letter, and contain only letters, numbers, dashes (-), periods (.), underscores (_), tildes (~), percents (%) or plus signs (+). Cannot start with 'goog'.  |                 |
| Label ID        | Gmail labels to filter notifications. System labels (INBOX, SENT, DRAFT, etc.) correspond to pre-defined elements in the Gmail interface. Leave empty to watch every label.                                                                                  | <code>[]</code> |

### Manual Push Notifications {#pushnotificationwebhook}

Receive and validate webhook requests from Gmail for manually configured Push Notification subscriptions.

### New and Updated Emails {#pollchangestrigger}

Retrieves existing and ongoing email messages for a specified Gmail mailbox. Load history once, check for changes on a schedule, or both.

| Input               | Comments                                                                                                                                                                                                                                  | Default |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection          | The connection to use for Gmail authorization.                                                                                                                                                                                            |         |
| Look-back Date      | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each message received on or after this date once. |         |
| Gmail User ID       | The user ID or email address to query. Use 'me' for the currently authenticated user (default).                                                                                                                                           | me      |
| Label ID            | The label ID to filter history messages by.                                                                                                                                                                                               |         |
| Get Message Details | When true, includes the message details in the response. This will increase response time.                                                                                                                                                | false   |

## Actions

### Create Push Notification (Watch Request) {#createpushnotification}

Enables the ability to send update notifications like new messages received.

| Input         | Comments                                                                                                                                                                    | Default         |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection    | The connection to use for Gmail authorization.                                                                                                                              |                 |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default).                                                                             | me              |
| Topic Name    | The full Pub/Sub topic name in the format: projects/{project-id}/topics/{topic-id}                                                                                          |                 |
| Label ID      | Gmail labels to filter notifications. System labels (INBOX, SENT, DRAFT, etc.) correspond to pre-defined elements in the Gmail interface. Leave empty to watch every label. | <code>[]</code> |

### Delete Push Notification (Stop Mailbox Updates) {#deletepushnotification}

Stop push notifications for the mailbox.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |

### Get Current User {#getcurrentuser}

Get metadata about the authenticated user.

| Input      | Comments                                       | Default |
| ---------- | ---------------------------------------------- | ------- |
| Connection | The connection to use for Gmail authorization. |         |

### Get Event History {#geteventhistory}

Fetch events that have occurred in the mailbox since the specified startHistoryId.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |
| History ID    | The history ID to start retrieving history records from.                                        |         |
| Page Token    | Page token from the previous response when looping through paginated history results.           |         |
| Fetch All     | When true, automatically fetches all pages of results using pagination.                         | false   |
| Max Results   | The maximum number of results to return per page.                                               |         |

### Get Label by Name {#getlabelbyname}

Get a label (including ID) by its name.

| Input         | Comments                                                                                          | Default |
| ------------- | ------------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                    |         |
| Label Name    | The exact display name of the label to look up, case-sensitive. Nested labels use slash notation. |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default).   | me      |

### Get Message {#getmessagebyid}

Get a message by ID.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |
| Message ID    | The unique identifier of the Gmail message.                                                     |         |

### List Labels {#listlabels}

List all labels within this account.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |

### List Messages {#listmessages}

Get a list of messages.

| Input         | Comments                                                                                                 | Default         |
| ------------- | -------------------------------------------------------------------------------------------------------- | --------------- |
| Connection    | The connection to use for Gmail authorization.                                                           |                 |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default).          | me              |
| Page Token    | Page token from the previous response when looping through paginated results.                            |                 |
| Fetch All     | When true, automatically fetches all pages of results using pagination.                                  | false           |
| Query String  | Filter messages using Gmail search syntax. Supports the same query format as the Gmail search box.       |                 |
| Max Results   | The maximum number of results to return per page.                                                        |                 |
| Labels        | The IDs of the labels a message must have to be returned. Leave empty to return messages with any label. | <code>[]</code> |
| Add Metadata  | When true, includes additional metadata for each message. This will increase response time.              | false           |

### Raw Request {#rawrequest}

Send raw HTTP request to Google Gmail.

| Input                   | Comments                                                                                                                                                                                                                                                                       | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The connection to use for Gmail authorization.                                                                                                                                                                                                                                 |                 |
| URL                     | Input the path only (/v1/users/{userId}/messages). The base URL is already included (https://gmail.googleapis.com/gmail). For example, to connect to https://gmail.googleapis.com/gmail/v1/users/{userId}/messages, only /v1/users/{userId}/messages is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                                        |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                                      |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                           | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                               | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                                         | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                            | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                                    | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                                       | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                            |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                            | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                               | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                            | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                                  | false           |

### Send Message {#sendmessage}

Send a new message.

| Input               | Comments                                                                                                                                                                                                                                                                                                             | Default         |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection          | The connection to use for Gmail authorization.                                                                                                                                                                                                                                                                       |                 |
| To                  | Recipient email addresses.                                                                                                                                                                                                                                                                                           | <code>[]</code> |
| From                | The sender email address or alias. This is the email address that will appear in the From field.                                                                                                                                                                                                                     |                 |
| CC                  | Email addresses to copy on the message. Leave empty to copy no one.                                                                                                                                                                                                                                                  | <code>[]</code> |
| BCC                 | Email addresses to blind copy on the message. Leave empty to blind copy no one.                                                                                                                                                                                                                                      | <code>[]</code> |
| Subject             | The subject line of the email.                                                                                                                                                                                                                                                                                       |                 |
| Plain Text Body     | Plain text version of the email body. Used as fallback for email clients that do not support HTML.                                                                                                                                                                                                                   |                 |
| HTML Body           | HTML version of the email body. For email clients that support HTML.                                                                                                                                                                                                                                                 |                 |
| Attachments         | Email attachments as key-value pairs. The key is the file name (e.g., 'document.pdf') and the value is the file data.                                                                                                                                                                                                | <code>[]</code> |
| Dynamic Attachments | An array of objects with 'key' and 'value' properties, where 'key' is the file name and 'value' is the binary file data. Typically used as a reference from a previous step. Ex. [{key: "my-attachment.pdf", value: <BINARY FILE DATA TO ATTACH>},{key: "another-attachment.xlsx", value: <BINARY EXCEL FILE DATA>}] |                 |
| Gmail User ID       | The user ID or email address to query. Use 'me' for the currently authenticated user (default).                                                                                                                                                                                                                      | me              |

### Trash Message {#trashmessagebyid}

Send a message to the trash.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |
| Message ID    | The unique identifier of the Gmail message.                                                     |         |

### Untrash Message {#untrashmessagebyid}

Remove a message from the trash.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The connection to use for Gmail authorization.                                                  |         |
| Gmail User ID | The user ID or email address to query. Use 'me' for the currently authenticated user (default). | me      |
| Message ID    | The unique identifier of the Gmail message.                                                     |         |

### Update Message Labels {#updatelabels}

Add or remove labels from a message.

| Input            | Comments                                                                                                   | Default         |
| ---------------- | ---------------------------------------------------------------------------------------------------------- | --------------- |
| Connection       | The connection to use for Gmail authorization.                                                             |                 |
| Gmail User ID    | The user ID or email address to query. Use 'me' for the currently authenticated user (default).            | me              |
| Message ID       | The unique identifier of the Gmail message.                                                                |                 |
| Labels to Add    | The IDs of the labels to add to the message, such as INBOX or Label_123. Leave empty to add none.          | <code>[]</code> |
| Labels to Remove | The IDs of the labels to remove from the message, such as UNREAD or Label_123. Leave empty to remove none. | <code>[]</code> |
