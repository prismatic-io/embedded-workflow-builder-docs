---
title: Ramp Connector
sidebar_label: Ramp
description: Manage Ramp transactions, bills, reimbursements, vendors, departments, locations, and accounting fields, and react to new and updated records with a polling trigger.
---

![Ramp](./assets/ramp.png#connector-icon)
[Ramp](https://ramp.com/) is a spend management platform focused on automating accounts payable and procurement processes.

Use the Ramp component to manage transactions related to vendors, bills, reimbursements and more.

## API Documentation:

This component was built using the [Ramp REST API V1](https://docs.ramp.com/developer-api/v1/overview/getting-started) Reference.

## Connections

### OAuth 2.0 {#ramp-oauth2}

Authenticate with Ramp using OAuth 2.0 authorization code flow.

#### Prerequisites

A Ramp account with developer or admin access is required to register an application.

#### Setup Steps

Registering an application in the Ramp developer dashboard is the first step of building an integration based on Ramp API:

1. From the [Ramp developer](https://app.ramp.com/settings/ramp-developer) settings page, click on **Create new app** to register a new application.
2. Once the application is registered, click into it and configure the following parameters:
   1. Client ID and client secret: Credentials for the application; store securely.
   2. App name and description
   3. Grant types: A list of grant types that the application may use to get access token. See [authorization guide](https://docs.ramp.com/developer-api/v1/authorization) for more information.
   4. Scopes: Defines [scopes](https://docs.ramp.com/developer-api/v1/authorization/scopes) that may be granted to access token.
   5. Redirect URIs: Enter `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`.

#### Configure the Connection

Supply the following values to the **OAuth 2.0** connection:

- **Authorize URL**: Select the target environment, **Production** or **Sandbox**, for the OAuth 2.0 authorization endpoint
- **Token URL**: Select the target environment, **Production** or **Sandbox**, for the OAuth 2.0 token endpoint. This must match the environment selected for **Authorize URL**
- **Client ID**
- **Client Secret**
- **Scopes**
  - Recommended Scopes (space delimited): `bills:read bills:write accounting:read accounting:write transactions:read reimbursements:read departments:read departments:write entities:read locations:read locations:write`

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                 | Default                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authorize URL | The OAuth 2.0 Authorization URL for Ramp                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Token URL     | The OAuth 2.0 Token URL for Ramp                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Scopes        | A space-delimited set of one or more scopes to get the user's permission to access. Refer to https://docs.ramp.com/developer-api/v1/authorization/scopes | accounting:read accounting:write bills:read business:read cards:read cards:write cashbacks:read departments:read departments:write entities:read leads:read leads:write limits:read limits:write locations:read locations:write memos:read merchants:read receipt_integrations:read receipt_integrations:write receipts:read reimbursements:read spend_programs:read spend_programs:write statements:read transactions:read transfers:read users:read users:write |
| Client ID     |                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Client Secret |                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

## Triggers

### New and Updated Records {#pollchangestrigger}

Retrieves existing and ongoing records for a selected Ramp resource type. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                                                                                                                                                                           | Default |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           |                                                                                                                                                                                                                                                                                                                                                                                                                                    |         |
| Resource Type        | The type of resource to poll for new and updated records.                                                                                                                                                                                                                                                                                                                                                                          |         |
| Show New Records     | Include newly created records in trigger results.                                                                                                                                                                                                                                                                                                                                                                                  | true    |
| Show Updated Records | Include updated records in trigger results.                                                                                                                                                                                                                                                                                                                                                                                        | true    |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the visibility filters. On resources without timestamps (Departments, Locations, Business Entities), the first poll always emits all current records regardless of this setting. |         |

## Actions

### Create Custom Accounting Field {#createcustomaccountingfield}

Create a custom accounting field

| Input                      | Comments                                                                      | Default |
| -------------------------- | ----------------------------------------------------------------------------- | ------- |
| Custom Accounting Field ID | The ID of the custom accounting field to create                               |         |
| Name                       | The name of the custom accounting field to create                             |         |
| Input Type                 | The input type could be SINGLE_CHOICE, BOOLEAN or FREE_FORM_TEXT              |         |
| Is Splittable              | If set to True, the accounting field can be used to annotate split line items |         |
| Connection                 |                                                                               |         |

### Create Department {#createdepartment}

Create a new department

| Input      | Comments                   | Default |
| ---------- | -------------------------- | ------- |
| Name       | The name of the department |         |
| Connection |                            |         |

### Create Location {#createlocation}

Create a new location

| Input      | Comments                                                     | Default |
| ---------- | ------------------------------------------------------------ | ------- |
| Name       | The name of the location                                     |         |
| Entity ID  | The ID of the business entity to associate with the location |         |
| Connection |                                                              |         |

### Delete Custom Accounting Field {#deletecustomaccountingfield}

Delete a custom accounting field

| Input                      | Comments                                        | Default |
| -------------------------- | ----------------------------------------------- | ------- |
| Custom Accounting Field ID | The ID of the custom accounting field to delete |         |
| Connection                 |                                                 |         |

### Delete Custom Accounting Field Option {#deletecustomaccountingfieldoption}

Delete a custom accounting field option

| Input                             | Comments                                               | Default |
| --------------------------------- | ------------------------------------------------------ | ------- |
| Custom Accounting Field Option ID | The ID of the custom accounting field option to delete |         |
| Connection                        |                                                        |         |

### Delete General Ledger Account {#deletegeneralledgeraccount}

Delete a general ledger account

| Input                     | Comments                                       | Default |
| ------------------------- | ---------------------------------------------- | ------- |
| General Ledger Account ID | The ID of the general ledger account to delete |         |
| Connection                |                                                |         |

### Delete Vendor {#deletevendor}

Delete a vendor

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Vendor ID  | The ID of the vendor to delete |         |
| Connection |                                |         |

### Get Bill {#getbill}

Retrieve a bill by ID

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Bill ID    | The ID of the bill to retrieve |         |
| Connection |                                |         |

### Get Business Entity {#getbusinessentity}

Retrieve a business entity by ID

| Input              | Comments                                  | Default |
| ------------------ | ----------------------------------------- | ------- |
| Business Entity ID | The ID of the business entity to retrieve |         |
| Connection         |                                           |         |

### Get Custom Accounting Field {#getcustomaccountingfield}

Retrieve a custom accounting field by ID

| Input                      | Comments                                          | Default |
| -------------------------- | ------------------------------------------------- | ------- |
| Custom Accounting Field ID | The ID of the custom accounting field to retrieve |         |
| Connection                 |                                                   |         |

### Get Custom Accounting Field Option {#getcustomaccountingfieldoption}

Retrieve a custom accounting field option by ID

| Input                             | Comments                                      | Default |
| --------------------------------- | --------------------------------------------- | ------- |
| Custom Accounting Field Option ID | The ID of the custom field option to retrieve |         |
| Connection                        |                                               |         |

### Get Department {#getdepartment}

Retrieve a department by ID

| Input         | Comments                             | Default |
| ------------- | ------------------------------------ | ------- |
| Department ID | The ID of the department to retrieve |         |
| Connection    |                                      |         |

### Get General Ledger Account {#getgeneralledgeraccount}

Retrieve a general ledger account by ID

| Input                     | Comments                                         | Default |
| ------------------------- | ------------------------------------------------ | ------- |
| General Ledger Account ID | The ID of the general ledger account to retrieve |         |
| Connection                |                                                  |         |

### Get Location {#getlocation}

Retrieve a location by ID

| Input       | Comments                           | Default |
| ----------- | ---------------------------------- | ------- |
| Location ID | The ID of the location to retrieve |         |
| Connection  |                                    |         |

### Get Reimbursement {#getreimbursement}

Retrieve a reimbursement by ID

| Input            | Comments                                | Default |
| ---------------- | --------------------------------------- | ------- |
| Reimbursement ID | The ID of the reimbursement to retrieve |         |
| Connection       |                                         |         |

### Get Transaction {#gettransaction}

Retrieve a transaction by ID

| Input          | Comments                              | Default |
| -------------- | ------------------------------------- | ------- |
| Transaction ID | The ID of the transaction to retrieve |         |
| Connection     |                                       |         |

### Get Vendor {#getvendor}

Retrieve a vendor by ID

| Input      | Comments                         | Default |
| ---------- | -------------------------------- | ------- |
| Vendor ID  | The ID of the vendor to retrieve |         |
| Connection |                                  |         |

### List Bills {#listbills}

Retrieve a list of all bills

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Business Entities {#listbusinessentities}

Retrieve a list of all business entities

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Custom Accounting Field Options {#listcustomaccountingfieldoptions}

List options for a given custom accounting field

| Input                      | Comments                                                                                         | Default         |
| -------------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Custom Accounting Field ID | The ID of the custom accounting field to list options for                                        |                 |
| Connection                 |                                                                                                  |                 |
| Fetch All                  | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination                 | Page size and starting point for paginated results.                                              |                 |
| Start                      | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size                  | Number of results to retrieve per page                                                           |                 |
| Custom Query Params        | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Custom Accounting Fields {#listcustomaccountingfield}

List custom accounting fields

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Departments {#listdepartments}

Retrieve a list of all Departments

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List General Ledger Accounts {#listgeneralledgeraccounts}

Retrieve a list of all general ledger accounts

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Locations {#listlocations}

Retrieve a list of all locations

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Reimbursements {#listreimbursements}

Retrieve a list of all reimbursements

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Transactions {#listtransactions}

Retrieve a list of all transactions

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### List Vendors {#listvendors}

Retrieve a list of all vendors

| Input               | Comments                                                                                         | Default         |
| ------------------- | ------------------------------------------------------------------------------------------------ | --------------- |
| Connection          |                                                                                                  |                 |
| Fetch All           | When true, automatically fetches all pages of results using pagination.                          | false           |
| Pagination          | Page size and starting point for paginated results.                                              |                 |
| Start               | The starting point for the list of results. If Fetch All is enabled, this option will be ignored |                 |
| Page Size           | Number of results to retrieve per page                                                           |                 |
| Custom Query Params | Custom query parameters to be included in the request                                            | <code>[]</code> |

### Post Sync Status {#postsyncstatus}

Notify Ramp of a list of accounting sync results

| Input            | Comments                                                                                                                                                                                                          | Default |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Idempotency Key  | An idempotency key is a unique value generated by the client which the server uses to recognize subsequent retries of the same request. To avoid collisions, we encourage clients to use randomly generated UUIDs |         |
| Sync Type        | The type of object to sync                                                                                                                                                                                        |         |
| Failed Syncs     | A list of objects that failed to be synced                                                                                                                                                                        |         |
| Successful Syncs | A list of objects that were successfully synced                                                                                                                                                                   |         |
| Connection       |                                                                                                                                                                                                                   |         |

### Raw Request {#rawrequest}

Send raw HTTP request to Ramp API

| Input                   | Comments                                                                                                                                                                                                                                           | Default         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              |                                                                                                                                                                                                                                                    |                 |
| URL                     | Input the path only (/departments). The base URL is already included (https://api.ramp.com/developer/v1/). For example, to connect to https://api.ramp.com/developer/v1/departments, only /departments is entered in this field. e.g. /departments |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                            |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                          |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                               | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                   | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                             | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                        | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                           | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                   | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                      | false           |

### Update Custom Accounting Field {#updatecustomaccountingfield}

Update an existing custom accounting field

| Input                      | Comments                                                                      | Default |
| -------------------------- | ----------------------------------------------------------------------------- | ------- |
| Custom Accounting Field ID | The ID of the custom accounting field to update                               |         |
| Name                       | The name of the custom accounting field                                       |         |
| Is Splittable              | If set to True, the accounting field can be used to annotate split line items |         |
| Connection                 |                                                                               |         |

### Update Custom Accounting Field Option {#updatecustomaccountingfieldoption}

Update an existing custom accounting field option

| Input                             | Comments                                               | Default |
| --------------------------------- | ------------------------------------------------------ | ------- |
| Custom Accounting Field Option ID | The ID of the custom accounting field option to update |         |
| Reactivate                        | Reactivate a deleted custom field option               |         |
| Value                             | The value of the custom accounting field option        |         |
| Connection                        |                                                        |         |

### Update Department {#updatedepartment}

Update a department by ID

| Input         | Comments                           | Default |
| ------------- | ---------------------------------- | ------- |
| Department ID | The ID of the department to update |         |
| Name          | The updated name of the department |         |
| Connection    |                                    |         |

### Update General Ledger Account {#updategeneralledgeraccount}

Update an existing general ledger account

| Input                     | Comments                                                                                                                                                                                                        | Default |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| General Ledger Account ID | The ID of the general ledger account to update                                                                                                                                                                  |         |
| Code                      | The code of the general ledger account; provide an empty string to reset the remote code.                                                                                                                       |         |
| Name                      | Name of the general ledger account                                                                                                                                                                              |         |
| Reactivate                | Reactivate a deleted general ledger account                                                                                                                                                                     |         |
| Subsidiaries              | IDs of a list of subsidiaries which a general ledger account can be used with. The Ramp-assigned IDs should be used here. Provide an empty list to reset the subsidiaries list for this general ledger account. |         |
| Connection                |                                                                                                                                                                                                                 |         |

### Update Location {#updatelocation}

Update an existing location

| Input       | Comments                                    | Default |
| ----------- | ------------------------------------------- | ------- |
| Location ID | The ID of the location to update            |         |
| Name        | The updated name of the location            |         |
| Entity ID   | The ID of the entity to update the location |         |
| Connection  |                                             |         |

### Update Vendor {#updatevendor}

Update an existing vendor

| Input        | Comments                                                                                                                                                   | Default |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Vendor ID    | The ID of the vendor to update                                                                                                                             |         |
| Code         | Code of the vendor; provide an empty string to reset the remote code.                                                                                      |         |
| Name         | Name of a vendor                                                                                                                                           |         |
| Reactivate   | Reactivate a deleted vendor                                                                                                                                |         |
| Subsidiaries | IDs of a list of subsidiaries associated with the vendor. The Ramp-assigned IDs should be used here. Provide an empty list to reset the subsidiaries list. |         |
| Connection   |                                                                                                                                                            |         |

### Upload Custom Accounting Field Option {#uploadcustomaccountingfieldoption}

Upload a new custom accounting field option

| Input                             | Comments                                                                 | Default |
| --------------------------------- | ------------------------------------------------------------------------ | ------- |
| Custom Accounting Field Option ID | The ID of the custom accounting field option for which to upload options |         |
| Options                           | A list of field options for a given custom accounting field              |         |
| Connection                        |                                                                          |         |
