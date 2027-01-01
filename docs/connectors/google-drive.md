---
title: Google Drive Connector
sidebar_label: Google Drive
description: Manage files, folders, and drives, and monitor activity in Google Drive.
---

![Google Drive](./assets/google-drive.png#connector-icon)
[Google Drive](https://workspace.google.com/products/drive/) is Google's cloud storage for work and home.
This component allows creating, copying, downloading, updating, listing, and deleting files stored in a Google Drive account.

## API Documentation

This component was built using the following API References:

- [Google Drive API v3](https://developers.google.com/workspace/drive/api/reference/rest/v3)
- [Google Drive Activity API](https://developers.google.com/workspace/drive/activity/v2)

## Connections

### OAuth2 {#oauth2}

Authenticate using OAuth 2.0.

:::note[Build-Only Connection Available]
If **Components** > **Google Drive** > **Connections** lists a **Build Only** connection, it can be used for development, testing and proofs of concept without creating an OAuth app. It cannot be used in production or by customers, so complete the steps below before deploying.
:::

The Google Drive component authenticates requests through the Google Cloud Platform (GCP) OAuth 2.0 service.
A GCP OAuth 2.0 app is required for the integration to authenticate and perform Google Drive tasks on behalf of users.

#### Prerequisites

- A Google Developer account (sign up at [https://console.cloud.google.com/](https://console.cloud.google.com/))

#### Setup Steps

To create a Google Drive OAuth 2.0 app:

1. Open the Google Drive API console at [https://console.cloud.google.com/apis/api/drive.googleapis.com](https://console.cloud.google.com/apis/api/drive.googleapis.com)
1. Click **CREATE PROJECT** to create a new GCP project, or select an existing project.
1. Enable the **Google Drive API** for the project by clicking **ENABLE**.
1. On the sidebar, select **Credentials**.
1. Configure the OAuth 2.0 Consent Screen (the page that asks "Do you want to allow (Your Company) to access Google Drive on your behalf?"). Click **CONFIGURE CONSENT SCREEN**.
   1. Choose a **User Type** of **External** so the app will be available to customers.
   1. Fill out the OAuth consent screen with an app name (company or product name), support email, app logo, domain, etc.
   1. Domains can be ignored for now.
   1. On the next page, add the scope `https://www.googleapis.com/auth/drive`.
   1. Enter some **test users** for testing purposes.
      The app will only work for those testing users until it is "verified" by Google.
      When ready for verification (Google verifies privacy policy statement, etc), click **PUBLISH APP** on the **OAuth consent screen**.
      This will allow customers to authorize the integration to access their Google Drive.
1. Once the "Consent Screen" is configured, open the **Credentials** page from the sidebar again.
1. Click **+CREATE CREDENTIALS** and select **OAuth client ID**.
   1. Under **Application type** select **Web application**.
   1. Under **Authorized redirect URIs** enter the OAuth 2.0 callback URL: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
   1. Click **CREATE**.
1. Copy the **Client ID** and **Client Secret** that are generated.

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the OAuth app credentials.
- For **Scopes**, use the default [Google Drive scopes](https://developers.google.com/identity/protocols/oauth2/scopes#drive):
  ```
  https://www.googleapis.com/auth/drive https://www.googleapis.com/auth/drive.activity.readonly
  ```
  - Refer to [Google's OAuth 2.0 Scopes for Google APIs](https://developers.google.com/identity/protocols/oauth2/scopes#drive) for additional scope information.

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

This component uses **restricted scopes** (`https://www.googleapis.com/auth/drive`). Restricted scopes require a security assessment in addition to standard sensitive scope verification:

1. On the **OAuth consent screen**, click **Prepare for verification**
2. Provide a privacy policy URL, authorized domain, and app logo
3. Arrange a **security assessment** with a [Google-approved assessor](https://support.google.com/cloud/answer/13465431). This is required for restricted scopes.
4. Submit for review. Restricted scope reviews can take longer than sensitive scope reviews.

Refer to [Google's app verification documentation](https://support.google.com/cloud/answer/13461325) for the full verification requirements.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                       | Default                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Scopes        | Space delimited listing of scopes. See the [OAuth 2.0 scopes for Google APIs](https://developers.google.com/identity/protocols/oauth2/scopes#drive) for available scopes.                                      | https://www.googleapis.com/auth/drive https://www.googleapis.com/auth/drive.activity.readonly |
| Client ID     | The Client ID from the Google Cloud Console. Navigate to APIs & Services > Credentials to find this value. See [Create access credentials](https://developers.google.com/workspace/guides/create-credentials). |                                                                                               |
| Client Secret | The Client Secret from the Google Cloud Console. This value is shown when creating OAuth 2.0 credentials. See [Create access credentials](https://developers.google.com/workspace/guides/create-credentials).  |                                                                                               |

## Triggers

### Drive Activity {#driveactivitypollingtrigger}

Retrieves existing and ongoing Google Drive activity. Load history once, check for activity on a schedule, or both. By default yields activity on personal 'My Drive'. For activity on a shared drive, specify a shared drive's folder's 'Folder ID'.

| Input                  | Comments                                                                                                                                                                                                                                                                      | Default         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection             | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                         |                 |
| Look-back Date         | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each file modified on or after this date once, then hands off to incremental polling. |                 |
| Trigger Events         | The event types the trigger will poll.                                                                                                                                                                                                                                        | <code>[]</code> |
| File ID                | Return activities for this Drive item.                                                                                                                                                                                                                                        |                 |
| Folder or Drive ID     | Return activities for this Drive or folder, plus all children and descendants. Accepts a single ID or a list of drive or folder IDs.                                                                                                                                          |                 |
| Consolidation Strategy | Details on how to consolidate related actions that make up the activity. If not set, then related actions aren't consolidated.                                                                                                                                                |                 |

### New and Updated Files {#pollchangestrigger}

Retrieves existing and ongoing files for a specified Google Drive, or all drives if omitted. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                                                      | Default |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each file modified on or after this date once, then hands off to incremental polling. |         |
| Connection     | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                         |         |
| Drive ID       | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive".                                                                                                              |         |

### Push Notification Webhook {#pushnotificationwebhook}

Receive and validate webhook requests from Google Drive for webhooks you configure.

## Actions

### Copy File {#copyfile}

Copy a file by file id

| Input                         | Comments                                                                                                                                                                                 | Default |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                    |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                             |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                              | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                  | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs. |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                    |         |
| File Name                     | The name of the file.                                                                                                                                                                    |         |
| Folder ID                     | A unique opaque ID for each folder.                                                                                                                                                      |         |

### Create File {#createfile}

Create a new file with content and metadata

| Input            | Comments                                                                                                                                                                                                                                                                         | Default |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection       | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| File Content     | The binary or text body of the file. Images, videos, text, and PDF files can be stored in Google Drive.                                                                                                                                                                          |         |
| File Name        | The name of the file.                                                                                                                                                                                                                                                            |         |
| Parent Folder ID | A unique opaque ID for each folder.                                                                                                                                                                                                                                              |         |
| Fields           | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |

### Create Folder {#createfolder}

Create a directory file

| Input            | Comments                                              | Default |
| ---------------- | ----------------------------------------------------- | ------- |
| Connection       | The Connection to use for Google Drive authorization. |         |
| Folder Name      | The name of the folder.                               |         |
| Parent Folder ID | A unique opaque ID for each folder.                   |         |

### Create Webhook for Drive {#createdrivewebhook}

Create a webhook to receive notifications of changes to a Google Drive

| Input           | Comments                                                                                                                                                   | Default |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection      | The Connection to use for Google Drive authorization.                                                                                                      |         |
| Endpoint        | The URL where webhook notifications will be sent.                                                                                                          |         |
| Drive ID        | The ID of the shared drive to watch for changes. Leave empty, or enter 'my-drive', to watch the user's own changes instead.                                |         |
| Expiration Time | The time at which the webhook will expire as a UNIX timestamp in milliseconds. Defaults to 1 hour from now, and can be set to a maximum of 1 day from now. |         |

### Create Webhook for File or Folder {#createfilewebhook}

Create a webhook to receive notifications of changes for a file or folder

| Input             | Comments                                                                                                                                                   | Default |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Connection to use for Google Drive authorization.                                                                                                      |         |
| File or Folder ID | The unique identifier of the file or folder to watch for changes.                                                                                          |         |
| Endpoint          | The URL where webhook notifications will be sent.                                                                                                          |         |
| Expiration Time   | The time at which the webhook will expire as a UNIX timestamp in milliseconds. Defaults to 1 hour from now, and can be set to a maximum of 1 day from now. |         |

### Delete File {#deletefile}

Delete a file by file id

| Input                         | Comments                                                                                                                                                                                                                                                                         | Default |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                                                                                                                     |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                                                                                                                      | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                                                                                                          | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs.                                                                                         |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                                                                                                            |         |
| Fields                        | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |

### Delete Webhook {#deletewebhook}

Stop a webhook channel from sending notifications

| Input       | Comments                                               | Default |
| ----------- | ------------------------------------------------------ | ------- |
| Connection  | The Connection to use for Google Drive authorization.  |         |
| Webhook ID  | The channel ID returned when the webhook was created.  |         |
| Resource ID | The resource ID returned when the webhook was created. |         |

### Empty Trash {#emptytrash}

Empty the trash of deleted files

| Input      | Comments                                              | Default |
| ---------- | ----------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization. |         |

### Get About {#getabout}

Gets information about the user's Drive and system capabilities

| Input      | Comments                                                                                                                                                                                                                                                                         | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| Fields     | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |

### Get Current User {#getcurrentuser}

Get the information and metadata of the user that is currently logged in

| Input      | Comments                                              | Default |
| ---------- | ----------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization. |         |

### Get File {#getfile}

Gets a file's metadata and content by ID.

| Input                         | Comments                                                                                                                                                                                                                                               | Default |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                                                                                  |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                                                                                           |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                                                                                            | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                                                                                | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs.                                                               |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                                                                                  |         |
| Preferred Export Type         | The MIME type to export the file as. Required for Google Workspace files (Docs, Sheets, Slides), which can only be downloaded by export, and must be one of the file's available export types (see List File's Export Types). Ignored for other files. |         |

### Get File Metadata {#getfilemetadata}

Gets a file's metadata by ID.

| Input                         | Comments                                                                                                                                                                                 | Default |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                    |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                             |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                              | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                  | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs. |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                    |         |
| Fields                        | A comma separated list of fields to return in the response.                                                                                                                              |         |

### List Changes {#listchanges}

List changes made to files in Google Drive since the last time this step ran (up to 1000)

| Input      | Comments                                                                                                                                                         | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization.                                                                                                            |         |
| Drive ID   | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive". |         |

### List Drives {#listdrives}

List all drives

| Input      | Comments                                              | Default |
| ---------- | ----------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization. |         |

### List Files {#listfiles}

Lists all available files and directories

| Input      | Comments                                                                                                                                                                                                                                                                         | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| Drive ID   | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive".                                                                                                                 |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination.                                                                                                                                                                                                          | false   |
| Pagination | Page-size and page-token controls for paging through results.                                                                                                                                                                                                                    |         |
| Page Size  | The maximum number of results to return. Must be between 1 and 1000.                                                                                                                                                                                                             | 20      |
| Page Token | Specify the pagination token that's returned by a previous request to retrieve the next page of results                                                                                                                                                                          |         |
| Fields     | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |
| Query      | A query string to filter results. See [Google's documentation](https://developers.google.com/workspace/drive/api/guides/search-files) for query syntax.                                                                                                                          |         |

### List File's Export Types {#listexporttypes}

List the available export types of a file by ID.

| Input                         | Comments                                                                                                                                                                                 | Default |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                    |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                             |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                              | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                  | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs. |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                    |         |

### List Folders {#listfolders}

Lists all available directories

| Input      | Comments                                                                                                                                                                                                                                                                         | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| Drive ID   | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive".                                                                                                                 |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination.                                                                                                                                                                                                          | false   |
| Pagination | Page-size and page-token controls for paging through results.                                                                                                                                                                                                                    |         |
| Page Size  | The maximum number of results to return. Must be between 1 and 1000.                                                                                                                                                                                                             | 20      |
| Page Token | Specify the pagination token that's returned by a previous request to retrieve the next page of results                                                                                                                                                                          |         |
| Fields     | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |
| Folder ID  | A unique opaque ID for each folder.                                                                                                                                                                                                                                              |         |

### Move File {#movefile}

Move a file by file ID

| Input                         | Comments                                                                                                                                                                                 | Default |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                    |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                             |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                              | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                  | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs. |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                    |         |
| Folder ID                     | A unique opaque ID for each folder.                                                                                                                                                      |         |

### Query Drive Activity {#querydriveactivity}

Query past activity in Google Drive.

| Input                  | Comments                                                                                                                       | Default |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection             | The Connection to use for Google Drive authorization.                                                                          |         |
| File ID                | Return activities for this Drive item.                                                                                         |         |
| Folder or Drive ID     | Return activities for this Drive or folder, plus all children and descendants.                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination.                                                        | false   |
| Page Token             | Specify the pagination token that's returned by a previous request to retrieve the next page of results                        |         |
| Filter                 | The filtering for items returned from this query request.                                                                      |         |
| Consolidation Strategy | Details on how to consolidate related actions that make up the activity. If not set, then related actions aren't consolidated. |         |

### Raw Request {#rawrequest}

Send raw HTTP request to Google Drive

| Input                   | Comments                                                                                                                                                                                                          | Default         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              | The Connection to use for Google Drive authorization.                                                                                                                                                             |                 |
| URL                     | Input the path only (/files). The base URL is already included (https://www.googleapis.com/drive/v3). For example, to connect to https://www.googleapis.com/drive/v3/files, only /files is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                           |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                         |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                              | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                  | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                            | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                               | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                       | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                          | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                               |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                               | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                  | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                               | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                     | false           |

### Search Files {#searchfiles}

Search for an existing file by Name

| Input                         | Comments                                                                                                                                                                                                                                                                         | Default |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| Drive ID                      | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive".                                                                                                                 |         |
| Fetch All                     | When true, automatically fetches all pages of results using pagination.                                                                                                                                                                                                          | false   |
| Pagination                    | Page-size and page-token controls for paging through results.                                                                                                                                                                                                                    |         |
| Page Size                     | The maximum number of results to return. Must be between 1 and 1000.                                                                                                                                                                                                             | 20      |
| Page Token                    | Specify the pagination token that's returned by a previous request to retrieve the next page of results                                                                                                                                                                          |         |
| Parent Folder ID              | A unique opaque ID for each folder.                                                                                                                                                                                                                                              |         |
| Filters                       | Optional query controls to sort and refine the results.                                                                                                                                                                                                                          |         |
| Search                        | Search terms to filter results.                                                                                                                                                                                                                                                  |         |
| Files Containing Search Query | When true, searches for files that contain the provided search query in their name.                                                                                                                                                                                              | false   |
| Query                         | A query string to filter results. See [Google's documentation](https://developers.google.com/workspace/drive/api/guides/search-files) for query syntax.                                                                                                                          |         |
| Fields                        | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |

### Search Folders {#searchfolders}

Search for an existing directory by Name

| Input            | Comments                                                                                                                                                                                                                                                                         | Default |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection       | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| Drive ID         | The ID of a shared drive to search for the file in. If not provided, the search will be performed across all drives. Enter 'my-drive' to search only "My Drive".                                                                                                                 |         |
| Fetch All        | When true, automatically fetches all pages of results using pagination.                                                                                                                                                                                                          | false   |
| Pagination       | Page-size and page-token controls for paging through results.                                                                                                                                                                                                                    |         |
| Page Size        | The maximum number of results to return. Must be between 1 and 1000.                                                                                                                                                                                                             | 20      |
| Page Token       | Specify the pagination token that's returned by a previous request to retrieve the next page of results                                                                                                                                                                          |         |
| Parent Folder ID | A unique opaque ID for each folder.                                                                                                                                                                                                                                              |         |
| Search           | Search terms to filter results.                                                                                                                                                                                                                                                  |         |
| Fields           | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |

### Update File {#updatefile}

Updates a file's name, content, or both by ID.

| Input                         | Comments                                                                                                                                                                                                                                                                         | Default |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                    | The Connection to use for Google Drive authorization.                                                                                                                                                                                                                            |         |
| File List Folder ID           | Lists only the files in this folder in the File ID dropdown. Narrows the File ID dropdown only; not used when the step runs.                                                                                                                                                     |         |
| File List Includes Subfolders | When true, the File ID dropdown also lists files in every folder below File List Folder ID. Narrows the File ID dropdown only; not used when the step runs.                                                                                                                      | false   |
| File List Newest Files Only   | When true, the File ID dropdown loads only the most recently modified files, up to File List Page Size. Narrows the File ID dropdown only; not used when the step runs.                                                                                                          | false   |
| File List Page Size           | With File List Newest Files Only, how many of the newest files the File ID dropdown loads, from 1 to 1000 (default 100). Narrows the File ID dropdown only; not used when the step runs.                                                                                         |         |
| File ID                       | A unique opaque ID for each file. File IDs are stable throughout the life of the file, even if the file name changes.                                                                                                                                                            |         |
| File Content                  | The new binary or text body of the file. Leave empty to keep the current content and update only the file's metadata.                                                                                                                                                            |         |
| File Name                     | The new name of the file, including its extension. Leave empty to keep the current name.                                                                                                                                                                                         |         |
| Fields                        | Fields to return in the response. For list operations, wrap field names in files(), e.g., files(id,name,mimeType). If unspecified, returns all fields. See [Google's fields parameter documentation](https://developers.google.com/workspace/drive/api/guides/fields-parameter). | \*      |
