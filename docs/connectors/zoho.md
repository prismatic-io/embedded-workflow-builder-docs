---
title: Zoho Connector
sidebar_label: Zoho
description: Manage records, contacts, and transactions in Zoho CRM and Books
---

![Zoho](./assets/zoho.png#connector-icon)
[Zoho](https://www.zoho.com/) is a business software suite that includes CRM, accounting, and business management applications. This component allows managing records, contacts, deals, invoices, and bills in Zoho CRM and Zoho Books.

## API Documentation

This component was built using the [Zoho CRM API Documentation](https://www.zoho.com/crm/developer/docs/) currently utilizing v8 and the [Zoho Books API Documentation](https://www.zoho.com/books/api/v3/introduction/) utilizing v3.

## Connections

### OAuth 2.0 {#zohotemplatedconnection}

Authenticate using OAuth 2.0.

To connect to Zoho CRM or Zoho Books, create a Client application in the [Zoho Developer Console](https://api-console.zoho.com/).

Zoho supports OAuth 2.0 authentication for both [Zoho CRM](https://www.zoho.com/crm/developer/docs/api/v3/oauth-overview.html) and [Zoho Books](https://www.zoho.com/books/api/v3/oauth/#overview) APIs. The same OAuth client can be configured to access multiple Zoho services by combining their scopes.

#### Prerequisites

- Access to the [Zoho Developer Console](https://api-console.zoho.com/)
- A Zoho account with appropriate permissions to create OAuth clients
- Knowledge of which Zoho region the account is hosted in (see [Zoho region information](https://accounts.zoho.com/oauth/serverinfo))

#### Setup Steps

1. Log in to the [Zoho Developer Console](https://api-console.zoho.com/)
2. Click **ADD CLIENT**
3. Select **Server-based Applications** as the client type
4. Configure the client application:
   - Enter a descriptive name in the **Client Name** field
   - Enter the application homepage URL in the **Homepage URL** field
   - Under **Authorized Redirect URIs**, add: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
5. Click **CREATE** to generate the client
6. Copy the **Client ID** and **Client Secret** values displayed on the confirmation page

For detailed information about creating OAuth clients, refer to the [Zoho OAuth client registration documentation](https://www.zoho.com/crm/developer/docs/api/v3/register-client.html).

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the Zoho Developer Console
- Select the appropriate **Region URL** for the Zoho account's data center location:

  - **United States**: `https://accounts.zoho.com`
  - **Europe**: `https://accounts.zoho.eu`
  - **India**: `https://accounts.zoho.in`
  - **Australia**: `https://accounts.zoho.com.au`
  - **Japan**: `https://accounts.zoho.jp`
  - **United Kingdom**: `https://accounts.zoho.uk`
  - **Canada**: `https://accounts.zohocloud.ca`
  - **United Arab Emirates**: `https://accounts.zoho.ae`
  - **Saudi Arabia**: `https://accounts.zoho.sa`

  Refer to [Zoho's server information page](https://accounts.zoho.com/oauth/serverinfo) to determine the correct region URL.

- Configure the **Scopes** field with the required permissions:
  - For Zoho CRM access, refer to the [Zoho CRM scopes documentation](https://www.zoho.com/crm/developer/docs/api/v8/scopes.html)
  - For Zoho Books access, refer to the [Zoho Books scopes documentation](https://www.zoho.com/books/api/v3/oauth/#overview)
  - Multiple scopes can be combined by separating them with spaces
  - Example for both CRM and Books access:
    ```
    ZohoCRM.modules.ALL ZohoCRM.settings.ALL ZohoBooks.fullaccess.all
    ```

:::note[Multi Region Deployments]
For integrations that will be deployed to users in multiple Zoho regions, configure the **Region URL** field to be visible to instance deployers. This allows end users to select their appropriate region during instance configuration.

To make the Region URL field visible to deployers, enable the field visibility in the connection configuration:

:::

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                                     | Default                                                                                                                                                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Region URL    | The base [URL](https://accounts.zoho.com/oauth/serverinfo) of the Zoho region to connect to.                                                                                                                                 |                                                                                                                                                                  |
| Scopes        | Space-separated OAuth 2.0 permission scopes for the Zoho API. Can combine [Zoho CRM](https://www.zoho.com/crm/developer/docs/api/v8/scopes.html) and [Zoho Books](https://www.zoho.com/books/api/v3/oauth/#overview) scopes. | ZohoCRM.coql.READ ZohoCRM.notifications.ALL ZohoCRM.users.ALL ZohoCRM.org.ALL ZohoCRM.settings.ALL ZohoCRM.modules.ALL ZohoCRM.bulk.ALL ZohoBooks.fullaccess.all |
| Client ID     | The Client ID for the Zoho API application. Generate this in the [Zoho API Console](https://api-console.zoho.com/).                                                                                                          |                                                                                                                                                                  |
| Client Secret | The Client Secret for the Zoho API application. Generate this in the [Zoho API Console](https://api-console.zoho.com/).                                                                                                      |                                                                                                                                                                  |

### OAuth 2.0 (Deprecated) {#oauth2}

Authenticate using OAuth 2.0. (Deprecated)

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input                    | Comments                                                                                                                                                                                                                     | Default                                                                                                                                                          |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authorize URL            | The OAuth 2.0 Authorization URL for the Zoho region.                                                                                                                                                                         |                                                                                                                                                                  |
| Token URL                | The OAuth 2.0 Token URL for the Zoho region.                                                                                                                                                                                 |                                                                                                                                                                  |
| Scopes                   | Space-separated OAuth 2.0 permission scopes for the Zoho API. Can combine [Zoho CRM](https://www.zoho.com/crm/developer/docs/api/v8/scopes.html) and [Zoho Books](https://www.zoho.com/books/api/v3/oauth/#overview) scopes. | ZohoCRM.coql.READ ZohoCRM.notifications.ALL ZohoCRM.users.ALL ZohoCRM.org.ALL ZohoCRM.settings.ALL ZohoCRM.modules.ALL ZohoCRM.bulk.ALL ZohoBooks.fullaccess.all |
| Refresh Token Revoke URL | The OAuth 2.0 Token Revocation URL for the Zoho region.                                                                                                                                                                      |                                                                                                                                                                  |
| Client ID                | The Client ID for the Zoho API application. Generate this in the [Zoho API Console](https://api-console.zoho.com/).                                                                                                          |                                                                                                                                                                  |
| Client Secret            | The Client Secret for the Zoho API application. Generate this in the [Zoho API Console](https://api-console.zoho.com/).                                                                                                      |                                                                                                                                                                  |

## Triggers

### CRM Notifications {#notificationstrigger}

Receive CRM event notifications from Zoho CRM. Automatically creates and manages a notification channel subscription for selected event types when the instance is deployed, and removes the subscription when the instance is deleted.

> **Creates webhook:** This trigger configures a webhook in Zoho when your %WORKFLOW% is enabled.

| Input                        | Comments                                                                                           | Default |
| ---------------------------- | -------------------------------------------------------------------------------------------------- | ------- |
| Connection                   | The Zoho connection to use.                                                                        |         |
| Channel ID                   | User-defined unique identifier for the notification channel. Leave empty and we will generate one. |         |
| Events                       | Subscribed operations in format "{module}.{operation}". Operations: create, edit, delete, all.     |         |
| Token                        | Verification token (max 50 chars) sent in callbacks to verify notifications are from Zoho CRM.     |         |
| Channel Expiry               | ISO datetime for expiry. Maximum 1 week from now. Default is 1 hour.                               |         |
| Return Affected Field Values | When true, includes updated field values in the notification callback.                             | false   |
| Notify On Related Action     | When true, triggers notifications when associated record actions occur.                            | true    |
| Notification Condition       | Filter notifications by specific field changes. Provide field API names to watch.                  |         |

### New and Updated Books Contacts {#bookcontactspollingtrigger}

Retrieves existing and ongoing contacts from Zoho Books. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                 | Default |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Zoho connection to use.                                                                                                                                                                                                              |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once. |         |

### New and Updated CRM Contacts {#contactspollingtrigger}

Retrieves existing and ongoing contacts from Zoho CRM. Load history once, check for changes on a schedule, or both.

| Input             | Comments                                                                                                                                                                                                                                 | Default         |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection        | The Zoho connection to use.                                                                                                                                                                                                              |                 |
| Look-back Date    | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once. |                 |
| Additional Fields | Additional CRM field names to include in the trigger results. `Created_Time`, `Modified_Time`, and `Full_Name` are always requested because the trigger uses them to detect new and updated records.                                     | <code>[]</code> |

### New and Updated CRM Leads {#leadspollingtrigger}

Retrieves existing and ongoing leads from Zoho CRM. Load history once, check for changes on a schedule, or both.

| Input             | Comments                                                                                                                                                                                                                                 | Default         |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection        | The Zoho connection to use.                                                                                                                                                                                                              |                 |
| Look-back Date    | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once. |                 |
| Additional Fields | Additional CRM field names to include in the trigger results. `Created_Time`, `Modified_Time`, and `Full_Name` are always requested because the trigger uses them to detect new and updated records.                                     | <code>[]</code> |

## Actions

### Books - Create Record {#bookscreaterecord}

Create a Zoho Books record.

| Input              | Comments                                                                                                      | Default         |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection         | The Zoho connection to use.                                                                                   |                 |
| Record Type        | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Parent Record Type | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Parent Record ID   | The unique identifier of the parent record under which other records are grouped.                             |                 |
| Dynamic Fields     | Dynamic input fields that can be configured at deploy time using key-value config variables.                  |                 |
| Values             | Key-value pairs representing field names and their values for creating or updating records.                   | <code>[]</code> |

### Books - Get Record {#booksgetrecord}

Get a single Zoho Books record.

| Input              | Comments                                                                                                      | Default |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Zoho connection to use.                                                                                   |         |
| Record Type        | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |         |
| Record ID          | The unique identifier of the record in Zoho.                                                                  |         |
| Parent Record Type | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |         |
| Parent Record ID   | The unique identifier of the parent record under which other records are grouped.                             |         |

### Books - Get Records {#booksgetrecords}

Get a collection of Zoho Books records.

| Input              | Comments                                                                                                      | Default         |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection         | The Zoho connection to use.                                                                                   |                 |
| Record Type        | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Parent Record Type | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Parent Record ID   | The unique identifier of the parent record under which other records are grouped.                             |                 |
| Search Fields      | Key-value pairs for filtering search results. Keys are field names, values are search criteria.               | <code>[]</code> |
| Page               | The page number to start at. First page is 1.                                                                 | 1               |
| Per Page           | The number of records to fetch per page. Maximum is 200.                                                      | 200             |
| Fetch All          | When true, automatically fetches all pages of results using pagination.                                       | false           |

### Books - Raw Request {#booksrawrequest}

Send a raw HTTP request to Zoho Books.

| Input                   | Comments                                                                                                                                                                                                                                                | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              | The Zoho connection to use.                                                                                                                                                                                                                             |                 |
| URL                     | Input the path only (/organizations). The base URL is already included (https://www.zohoapis.{api_domain}/books/v3). For example, to connect to https://www.zohoapis.{api_domain}/books/v3/organizations, only /organizations is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                 |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                               |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                    | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                        | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                  | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                     | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                             | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                     |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                     | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                        | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                     | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                           | false           |

### Books - Remove Record {#booksremoverecord}

Remove a Zoho Books record.

| Input              | Comments                                                                                                      | Default |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Zoho connection to use.                                                                                   |         |
| Record Type        | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |         |
| Record ID          | The unique identifier of the record in Zoho.                                                                  |         |
| Parent Record Type | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |         |
| Parent Record ID   | The unique identifier of the parent record under which other records are grouped.                             |         |

### Books - Update Record {#booksupdaterecord}

Update a Zoho Books record.

| Input              | Comments                                                                                                      | Default         |
| ------------------ | ------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection         | The Zoho connection to use.                                                                                   |                 |
| Record Type        | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Record ID          | The unique identifier of the record in Zoho.                                                                  |                 |
| Parent Record Type | The type of Books record to operate on. See [Zoho Books API](https://www.zoho.com/books/api/v3/) for details. |                 |
| Parent Record ID   | The unique identifier of the parent record under which other records are grouped.                             |                 |
| Dynamic Fields     | Dynamic input fields that can be configured at deploy time using key-value config variables.                  |                 |
| Values             | Key-value pairs representing field names and their values for creating or updating records.                   | <code>[]</code> |

### CRM - Add Attachment {#crmaddattachment}

Add an attachment to a Zoho CRM record.

| Input       | Comments                                                                              | Default |
| ----------- | ------------------------------------------------------------------------------------- | ------- |
| Connection  | The Zoho connection to use.                                                           |         |
| Record Type | The type of CRM record to attach the file to.                                         | Leads   |
| Record ID   | The unique identifier of the record in Zoho.                                          |         |
| File        | The file to upload. Accepts string contents or binary file data from a previous step. |         |
| File Name   | The name of the file to upload, including extension.                                  |         |

### CRM - COQL Query {#crmrunquery}

Run a COQL query for Zoho CRM.

| Input      | Comments                                                                                                                            | Default |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Zoho connection to use.                                                                                                         |         |
| Query      | COQL query to execute. See [Zoho COQL documentation](https://www.zoho.com/crm/developer/docs/api/v8/COQL-Overview.html) for syntax. |         |

### CRM - Create Record {#crmcreaterecord}

Create a Zoho CRM record.

| Input          | Comments                                                                                                                                   | Default         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection     | The Zoho connection to use.                                                                                                                |                 |
| Record Type    | The type of CRM record to operate on. See [Zoho CRM Modules](https://www.zoho.com/crm/developer/docs/api/v8/modules-api.html) for details. |                 |
| Dynamic Fields | Dynamic input fields that can be configured at deploy time using key-value config variables.                                               |                 |
| Values         | Key-value pairs representing field names and their values for creating or updating records.                                                | <code>[]</code> |

### CRM - Disable Notification {#crmdisablenotification}

Stop all instant notifications enabled for the specified channels.

| Input       | Comments                                                                                                        | Default |
| ----------- | --------------------------------------------------------------------------------------------------------------- | ------- |
| Connection  | The Zoho connection to use.                                                                                     |         |
| Channel IDs | Comma-separated channel IDs to disable. These are the IDs you provided when enabling the notification channels. |         |

### CRM - Disable Specific Notification {#crmdisablespecificnotification}

Disable notifications for specific events in a channel without disabling the entire channel.

| Input                    | Comments                                                                                                                                                                                            | Default |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection               | The Zoho connection to use.                                                                                                                                                                         |         |
| Channel ID               | User-defined unique numeric identifier for the notification channel. You create this ID when enabling notifications and use it to reference the channel in subsequent operations. Must be a number. |         |
| Events                   | Subscribed operations in format "{module}.{operation}". Operations: create, edit, delete, all.                                                                                                      |         |
| Notify On Related Action | When true, triggers notifications when associated record actions occur.                                                                                                                             | true    |

### CRM - Enable Notification {#crmenablenotification}

Enable instant notifications for actions on a Zoho CRM module.

| Input                        | Comments                                                                                                                                                                                            | Default |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                   | The Zoho connection to use.                                                                                                                                                                         |         |
| Channel ID                   | User-defined unique numeric identifier for the notification channel. You create this ID when enabling notifications and use it to reference the channel in subsequent operations. Must be a number. |         |
| Events                       | Subscribed operations in format "{module}.{operation}". Operations: create, edit, delete, all.                                                                                                      |         |
| Notify URL                   | The URL that will receive POST notifications about the actions.                                                                                                                                     |         |
| Token                        | Verification token (max 50 chars) sent in callbacks to verify notifications are from Zoho CRM.                                                                                                      |         |
| Channel Expiry               | ISO datetime for expiry. Maximum 1 week from now. Default is 1 hour.                                                                                                                                |         |
| Return Affected Field Values | When true, includes updated field values in the notification callback.                                                                                                                              | false   |
| Notify On Related Action     | When true, triggers notifications when associated record actions occur.                                                                                                                             | true    |
| Notification Condition       | Filter notifications by specific field changes. Provide field API names to watch.                                                                                                                   |         |

### CRM - Get Notification Details {#crmgetnotificationdetails}

Retrieve the details of notifications enabled for a specific channel.

| Input      | Comments                                                                                                                                                                                            | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Channel ID | User-defined unique numeric identifier for the notification channel. You create this ID when enabling notifications and use it to reference the channel in subsequent operations. Must be a number. |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination.                                                                                                                             | false   |
| Module     | API name of the module (e.g., Leads, Deals, Contacts). Leave empty to get all modules.                                                                                                              |         |
| Page       | The page number to start at. First page is 1.                                                                                                                                                       | 1       |
| Per Page   | The number of records to fetch per page. Maximum is 200.                                                                                                                                            | 200     |
| Connection | The Zoho connection to use.                                                                                                                                                                         |         |

### CRM - Get Record {#crmgetrecord}

Get a single Zoho CRM record.

| Input       | Comments                                                                                                                                   | Default         |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection  | The Zoho connection to use.                                                                                                                |                 |
| Record Type | The type of CRM record to operate on. See [Zoho CRM Modules](https://www.zoho.com/crm/developer/docs/api/v8/modules-api.html) for details. |                 |
| Record ID   | The unique identifier of the record in Zoho.                                                                                               |                 |
| Fields      | The field names to retrieve. Leave empty to retrieve all fields.                                                                           | <code>[]</code> |

### CRM - Get Records {#crmgetrecords}

Get a collection of Zoho CRM records.

| Input       | Comments                                                                                                                                   | Default         |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection  | The Zoho connection to use.                                                                                                                |                 |
| Record Type | The type of CRM record to operate on. See [Zoho CRM Modules](https://www.zoho.com/crm/developer/docs/api/v8/modules-api.html) for details. |                 |
| Fields      | The field names to retrieve. Leave empty to retrieve all fields.                                                                           | <code>[]</code> |
| Page        | The page number to start at. First page is 1.                                                                                              | 1               |
| Per Page    | The number of records to fetch per page. Maximum is 200.                                                                                   | 200             |
| Page Token  | Cursor token for pagination. Use the value from the previous response to retrieve the next page of results.                                |                 |
| Sort Order  | The direction to sort results (ascending or descending).                                                                                   |                 |
| Sort By     | The field to sort results by.                                                                                                              |                 |
| Fetch All   | When true, automatically fetches all pages of results using pagination.                                                                    | false           |

### CRM - Raw Request {#crmrawrequest}

Send a raw HTTP request to Zoho CRM.

| Input                   | Comments                                                                                                                                                                                                                                                                                                     | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The Zoho connection to use.                                                                                                                                                                                                                                                                                  |                 |
| URL                     | Input the path only (/Leads/1234567890/actions/convert). The base URL is already included (https://www.zohoapis.{api_domain}/crm/v8). For example, to connect to https://www.zohoapis.{api_domain}/crm/v8/Leads/1234567890/actions/convert, only /Leads/1234567890/actions/convert is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                                                                      |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                                                                    |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                                                         | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                                                             | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                                                                       | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                                                          | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                                                                  | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                                                                     | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                                                          |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                                                          | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                                                             | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                                                          | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                                                                | false           |

### CRM - Remove Record {#crmremoverecord}

Remove a Zoho CRM record.

| Input       | Comments                                                                                                                                   | Default |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection  | The Zoho connection to use.                                                                                                                |         |
| Record Type | The type of CRM record to operate on. See [Zoho CRM Modules](https://www.zoho.com/crm/developer/docs/api/v8/modules-api.html) for details. |         |
| Record ID   | The unique identifier of the record in Zoho.                                                                                               |         |

### CRM - Update Notification {#crmupdatenotification}

Update specific information of a notification enabled for a channel.

| Input                  | Comments                                                                                                                                                                                            | Default |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Zoho connection to use.                                                                                                                                                                         |         |
| Channel ID             | User-defined unique numeric identifier for the notification channel. You create this ID when enabling notifications and use it to reference the channel in subsequent operations. Must be a number. |         |
| Events                 | Subscribed operations in format "{module}.{operation}". Operations: create, edit, delete, all.                                                                                                      |         |
| Notify URL             | The URL that will receive POST notifications about the actions.                                                                                                                                     |         |
| Token                  | Verification token (max 50 chars) sent in callbacks to verify notifications are from Zoho CRM.                                                                                                      |         |
| Channel Expiry         | ISO datetime for expiry. Maximum 1 week from now. Default is 1 hour.                                                                                                                                |         |
| Notification Condition | Filter notifications by specific field changes. Provide field API names to watch.                                                                                                                   |         |

### CRM - Update Record {#crmupdaterecord}

Update a Zoho CRM record.

| Input          | Comments                                                                                                                                   | Default         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection     | The Zoho connection to use.                                                                                                                |                 |
| Record Type    | The type of CRM record to operate on. See [Zoho CRM Modules](https://www.zoho.com/crm/developer/docs/api/v8/modules-api.html) for details. |                 |
| Record ID      | The unique identifier of the record in Zoho.                                                                                               |                 |
| Dynamic Fields | Dynamic input fields that can be configured at deploy time using key-value config variables.                                               |                 |
| Values         | Key-value pairs representing field names and their values for creating or updating records.                                                | <code>[]</code> |
