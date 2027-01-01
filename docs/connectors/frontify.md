---
title: Frontify Connector
sidebar_label: Frontify
description: Manage Frontify brands, libraries, assets, collections, folders, and attachments, and react to new and updated assets.
---

![Frontify](./assets/frontify.png#connector-icon)
[Frontify](https://www.frontify.com/) is a comprehensive brand management platform that enables organizations to create, manage, and distribute brand assets, guidelines, and digital content across teams and channels, streamlining brand consistency and collaboration.

Use the Frontify Component to create, manage, and distribute brand assets, guidelines, and digital content across teams and channels, streamlining brand consistency and collaboration.

## API Documentation

This component was built using the [Frontify GraphQL API Reference](https://frontify.github.io/graphql-reference/).

## Connections

### OAuth 2.0 {#frontifyoauth2}

Authenticate using OAuth 2.0 with PKCE

[Documentation](https://help.frontify.com/en/articles/5402357-what-is-the-frontify-graphql-api) - search for **OAuth 2.0**

#### Setup Steps

1. Go to Frontify and open the applications setting.
2. Add a new application with the following configuration options:
   - Set **Redirect URIs** to `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                                  | Default |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Base URL      | The base URL of the Frontify API. This URL should be provided by the service provider.                                                                                                                                    |         |
| Authorize URL | The Authorization URL for Frontify.                                                                                                                                                                                       |         |
| Token URL     | The Token URL for Frontify.                                                                                                                                                                                               |         |
| Scopes        | A list of scopes, combined by a space. At least `basic:read` must be specified within scopes. A full list of scopes can be found here: https://help.frontify.com/en/articles/5402354-overview-of-frontify-developer-tools |         |
| Client ID     |                                                                                                                                                                                                                           |         |
| Client Secret |                                                                                                                                                                                                                           |         |
| State         | The state is a parameter controlled by you and used to preserve some state objects set by the client in the Authorization request and make it available to the client in the response.                                    |         |

### Personal Developer Token {#personaldevelopertoken}

Authenticate using a personal developer token, for private applications or during development.

[Documentation](https://developer.frontify.com/) - search for **Personal Developer Token**

1. To generate a Personal Developer token, navigate to `https://company-domain/api/developer/token` in a browser.
   1. Replace `company-domain` in the URL with the domain name of the company's site.
2. Once generated, a developer can use the token until it is manually revoked.
3. When creating a new token, give it a meaningful name. This is helpful when a token must be revoked later and for tracking where a given token is used.

| Input    | Comments                                                                                                                           | Default |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Base URL | The base URL of the Frontify API. This URL should be provided by the service provider.                                             |         |
| Token    | The personal developer token is used to authenticate with the Frontify API. This token should be provided by the service provider. |         |

## Triggers

### New and Updated Assets {#pollchangestrigger}

Retrieves existing and ongoing Assets from Frontify. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                            | Default |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection  |                                                                                                                                                                                                                                                                                     |         |
| Library ID           | The unique identifier for the Library.                                                                                                                                                                                                                                              |         |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the field and visibility filters. |         |
| Show New Records     | When true, assets created since the last poll are included in the trigger output.                                                                                                                                                                                                   | true    |
| Show Updated Records | When true, assets modified since the last poll are included in the trigger output.                                                                                                                                                                                                  | true    |

## Actions

### Create Asset {#createasset}

Create an Asset.

| Input               | Comments                                                                                                                                                                                            | Default         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Frontify Connection |                                                                                                                                                                                                     |                 |
| File ID             | A file's Signed ID, returned by the Upload File action.                                                                                                                                             |                 |
| Title               | The display name shown for the asset in Frontify.                                                                                                                                                   |                 |
| Parent ID           | The parent Id, where the Asset should be located in. Should either be a Library, WorkspaceProject or Folder Id. Important: Cannot be used in conjunction with directory if the Id is from a Folder. |                 |
| External ID         | An identifier from an external system, used to match the asset to a record there.                                                                                                                   |                 |
| Tags                | List of tags to create with the Asset.                                                                                                                                                              | <code>[]</code> |
| Directory           | An array of strings representing the directory. If a folder does not exist, it is created. Important: Cannot be used in conjunction with parentId that is from a Folder.                            | <code>[]</code> |
| Additional Fields   | Additional optional fields: includes Description, Copyright Status, Copyright Notice, Skip File Metadata, Expires At, and Author.                                                                   |                 |
| Description         | Asset description.                                                                                                                                                                                  |                 |
| Copyright Status    | The copyright status of the asset: Unknown, Copyrighted, or Public.                                                                                                                                 |                 |
| Copyright Notice    | Asset copyright notice. Supports medium text length.                                                                                                                                                |                 |
| Skip File Metadata  | Skip file's EXIF metadata. When true, it will ignore all file metadata contents.                                                                                                                    | false           |
| Expires At          | The date and time the asset expires, as an ISO 8601 datetime with UTC offset. The asset is no longer available after this date.                                                                     |                 |
| Author              | Represents the Author of the Asset.                                                                                                                                                                 |                 |

### Create Attachment {#createattachment}

Create a new Attachment.

| Input               | Comments                                                                               | Default |
| ------------------- | -------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                        |         |
| Parent ID           | The parent ID of the attachment. For parents of Asset type only.                       |         |
| File ID             | The signed ID returned by the Upload File action.                                      |         |
| Name                | Attachment name or display name.                                                       |         |
| External ID         | An identifier from an external system, used to match the attachment to a record there. |         |

### Create Collection {#createcollection}

Create a new Collection. Currently supported for Library type parent entities only.

| Input               | Comments                            | Default |
| ------------------- | ----------------------------------- | ------- |
| Frontify Connection |                                     |         |
| Parent ID           | ID of the parent Library entity.    |         |
| Name                | The display name of the collection. |         |

### Create Folder {#createfolder}

Create a new Folder.

| Input               | Comments                                                                     | Default |
| ------------------- | ---------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                              |         |
| Parent ID           | The ID of the Library, Workspace Project, or Folder to create the folder in. |         |
| Name                | The new display name of the folder.                                          |         |
| Description         | A summary of what the folder contains.                                       |         |

### Delete Asset {#deleteasset}

Delete an Asset.

| Input               | Comments                   | Default |
| ------------------- | -------------------------- | ------- |
| Frontify Connection |                            |         |
| Asset ID            | ID of the Asset to delete. |         |

### Delete Attachment {#deleteattachment}

Delete an existing Attachment.

| Input               | Comments                        | Default |
| ------------------- | ------------------------------- | ------- |
| Frontify Connection |                                 |         |
| Attachment ID       | ID of the Attachment to delete. |         |

### Delete Collection {#deletecollection}

Delete an existing Collection.

| Input               | Comments                               | Default |
| ------------------- | -------------------------------------- | ------- |
| Frontify Connection |                                        |         |
| Brand ID            | The unique identifier for the Brand.   |         |
| Library ID          | The unique identifier for the Library. |         |
| Collection ID       | ID of the Collection to delete.        |         |

### Delete Folders {#deletefolders}

Delete existing Folders.

| Input               | Comments                               | Default         |
| ------------------- | -------------------------------------- | --------------- |
| Frontify Connection |                                        |                 |
| Brand ID            | The unique identifier for the Brand.   |                 |
| Library ID          | The unique identifier for the Library. |                 |
| Folder IDs          | ID of the Folder to delete.            | <code>[]</code> |

### Get Account ID {#getaccountid}

Retrieve current Account ID.

| Input               | Comments | Default |
| ------------------- | -------- | ------- |
| Frontify Connection |          |         |

### Get Asset {#getasset}

Retrieve an Asset by ID.

| Input               | Comments                     | Default |
| ------------------- | ---------------------------- | ------- |
| Frontify Connection |                              |         |
| Asset ID            | ID of the Asset to retrieve. |         |

### Get Assets by IDs {#getassetsbyids}

Retrieve a list of Assets by IDs.

| Input               | Comments                       | Default         |
| ------------------- | ------------------------------ | --------------- |
| Frontify Connection |                                |                 |
| Asset IDs           | List of Asset IDs to retrieve. | <code>[]</code> |

### Get Brand {#getbrand}

Retrieve a Brand by its ID.

| Input               | Comments                     | Default |
| ------------------- | ---------------------------- | ------- |
| Frontify Connection |                              |         |
| Brand ID            | ID of the Brand to retrieve. |         |

### Get Current User {#getcurrentuser}

Get the current User.

| Input               | Comments | Default |
| ------------------- | -------- | ------- |
| Frontify Connection |          |         |

### Get Library {#getlibrary}

Retrieve a Library by its ID.

| Input               | Comments                               | Default |
| ------------------- | -------------------------------------- | ------- |
| Frontify Connection |                                        |         |
| Brand ID            | The unique identifier for the Brand.   |         |
| Library ID          | The unique identifier for the Library. |         |

### Get Workspace Project {#getworkspaceproject}

Retrieve a Workspace Project by its ID.

| Input                | Comments                                         | Default |
| -------------------- | ------------------------------------------------ | ------- |
| Frontify Connection  |                                                  |         |
| Workspace Project ID | The unique identifier for the Workspace Project. |         |

### Install Webhook {#installwebhook}

Install a Webhook onto a Workspace Project or Library.

| Input                              | Comments                                                             | Default |
| ---------------------------------- | -------------------------------------------------------------------- | ------- |
| Frontify Connection                |                                                                      |         |
| Workspace Project ID or Library ID | The ID of the Workspace Project or Library to attach the Webhook to. |         |
| Webhook Name                       | A descriptive label to identify the Webhook in Frontify.             |         |
| Notification URL                   | The URL that the Webhook will send notifications to when triggered.  |         |

### List Asset Comments {#listassetcomments}

Retrieve a list of Comments relating to a given Asset.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Asset ID            | ID of the Asset to retrieve comments for.                                                               |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |
| Reply Limit         | The limit of how many replies to show per comment.                                                      | 50      |

### List Brand Libraries {#listbrandlibraries}

Retrieve list of Libraries belonging to a Brand. For full Library details, please use the 'Get Library' action.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Brand ID            | ID of the Brand to retrieve Libraries for.                                                              |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Brands {#listbrands}

Retrieve Brand list for current Account.

| Input               | Comments | Default |
| ------------------- | -------- | ------- |
| Frontify Connection |          |         |

### List Brand Workspace Projects {#listbrandworkspaceprojects}

Retrieve list of Workspace Projects belonging to a Brand. For full details, please use the 'Get Workspace Project' action.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Brand ID            | ID of the Brand to retrieve Workspace Projects for.                                                     |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Library Assets {#listlibraryassets}

Retrieve a list of Assets belonging to a Library.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Library ID          | The unique identifier for the Library.                                                                  |         |
| Brand ID            | The unique identifier for the Brand.                                                                    |         |
| Search Query        | Limit the result set by the search term.                                                                |         |
| External ID         | Limit the result set by the external ID of an Asset.                                                    |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Library Collaborators {#listlibrarycollaborators}

Retrieve a list of Collaborators belonging to a Library.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Library ID          | The unique identifier for the Library.                                                                  |         |
| Brand ID            | The unique identifier for the Brand.                                                                    |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Library Collections {#listlibrarycollections}

Retrieve a list of Collections belonging to a Library.

| Input               | Comments                                                                                                                                                                         | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                                                                                                  |         |
| Library ID          | The unique identifier for the Library.                                                                                                                                           |         |
| Brand ID            | The unique identifier for the Brand.                                                                                                                                             |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. This toggle does not affect the Asset pagination within each Collection. | false   |
| Pagination          | Page navigation controls.                                                                                                                                                        |         |
| Page                | The page number to retrieve (starts at 1).                                                                                                                                       | 1       |
| Page Size           | How many items to show per page.                                                                                                                                                 | 25      |
| Page (Assets)       | The page of Assets to retrieve within each Collection (starts at 1).                                                                                                             | 1       |
| Page Size (Assets)  | The number of Assets to return per page within each Collection.                                                                                                                  | 50      |

### List Library Folders {#listlibraryfolders}

Retrieve a list of the top-level folders in a Library. To browse further, use the Raw GraphQL Request action.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Library ID          | The unique identifier for the Library.                                                                  |         |
| Brand ID            | The unique identifier for the Brand.                                                                    |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Related Assets {#listrelatedassets}

Retrieve a list of assets that relate to a specific Asset.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Asset ID            | ID of the Asset to retrieve related assets for.                                                         |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List User Groups {#listusergroups}

Retrieve UserGroups list for the current Account.

| Input               | Comments                                                                                                                                                                        | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                                                                                                 |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. This toggle does not affect the User pagination within each User Group. | false   |
| Pagination          | Page navigation controls.                                                                                                                                                       |         |
| Page                | The page number to retrieve (starts at 1).                                                                                                                                      | 1       |
| Page Size           | How many items to show per page.                                                                                                                                                | 25      |
| Page (users)        | The page of users to retrieve within each User Group (starts at 1).                                                                                                             | 1       |
| Limit (user pages)  | How many records to show per page of users.                                                                                                                                     | 25      |

### List Users {#listusers}

Retrieve Users list for the current Account.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Webhooks {#listwebhooks}

Retrieve WebhookItems related to current Account.

| Input               | Comments                                                                                                | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                         |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination          | Page navigation controls.                                                                               |         |
| Page                | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size           | How many items to show per page.                                                                        | 25      |

### List Workspace Project Assets {#listworkspaceprojectassets}

Retrieve a list of Assets belonging to a Workspace Project.

| Input                | Comments                                                                                                | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection  |                                                                                                         |         |
| Workspace Project ID | The unique identifier for the Workspace Project.                                                        |         |
| Search Query         | Limit the result set by the search term.                                                                |         |
| External ID          | Limit the result set by the external ID of an Asset.                                                    |         |
| Fetch All            | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination           | Page navigation controls.                                                                               |         |
| Page                 | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size            | How many items to show per page.                                                                        | 25      |

### List Workspace Project Folders {#listworkspaceprojectfolders}

Retrieve a list of the top-level folders in a Workspace Project. To browse further, use the Raw GraphQL Request action.

| Input                | Comments                                                                                                | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection  |                                                                                                         |         |
| Workspace Project ID | The unique identifier for the Workspace Project.                                                        |         |
| Fetch All            | When true, automatically fetches all pages of results using pagination. Page and Page Size are ignored. | false   |
| Pagination           | Page navigation controls.                                                                               |         |
| Page                 | The page number to retrieve (starts at 1).                                                              | 1       |
| Page Size            | How many items to show per page.                                                                        | 25      |

### Move Assets {#moveassets}

Move existing Asset item(s) to the given Library, Workspace or Folder destination. Only moves within the same Library/Workspace are supported by this operation.

| Input               | Comments                                       | Default         |
| ------------------- | ---------------------------------------------- | --------------- |
| Frontify Connection |                                                |                 |
| Asset IDs           | IDs of the Assets to move.                     | <code>[]</code> |
| Destination ID      | Only allows Library, Workspace, or Folder IDs. |                 |

### Move Folders {#movefolders}

Move existing Folder item(s) to the given Library, Workspace or Folder destination. Only moves within the same Library/Workspace are supported by this operation.

| Input               | Comments                                       | Default         |
| ------------------- | ---------------------------------------------- | --------------- |
| Frontify Connection |                                                |                 |
| Brand ID            | The unique identifier for the Brand.           |                 |
| Library ID          | The unique identifier for the Library.         |                 |
| Folder IDs          | ID of the Folder items to move.                | <code>[]</code> |
| Destination ID      | Only allows Library, Workspace, or Folder IDs. |                 |

### Raw GraphQL Request {#rawrequest}

Send a raw GraphQL request to Frontify.

| Input               | Comments                                                               | Default         |
| ------------------- | ---------------------------------------------------------------------- | --------------- |
| Frontify Connection |                                                                        |                 |
| Query or Mutation   | Provide a query or mutation for the GraphQL request.                   |                 |
| GraphQL Variables   | The variables referenced by the query or mutation, as key-value pairs. | <code>[]</code> |

### Uninstall Webhook {#uninstallwebhook}

Uninstall a Webhook.

| Input               | Comments                            | Default |
| ------------------- | ----------------------------------- | ------- |
| Frontify Connection |                                     |         |
| Webhook ID          | The ID of the Webhook to uninstall. |         |

### Update Asset {#updateasset}

Update an existing Asset.

| Input               | Comments                                                                                                                        | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                                                 |         |
| Asset ID            | ID of the Asset to update.                                                                                                      |         |
| File Name           | Asset filename, including extension.                                                                                            |         |
| Title               | The display name shown for the asset in Frontify.                                                                               |         |
| Additional Fields   | Additional optional fields: includes Description, Copyright Status, Copyright Notice, Expires At, and Author.                   |         |
| Description         | Asset description.                                                                                                              |         |
| Copyright Status    | The copyright status of the asset: Unknown, Copyrighted, or Public.                                                             |         |
| Copyright Notice    | Asset copyright notice. Supports medium text length.                                                                            |         |
| Expires At          | The date and time the asset expires, as an ISO 8601 datetime with UTC offset. The asset is no longer available after this date. |         |
| Author              | Represents the Author of the Asset.                                                                                             |         |

### Update Collection {#updatecollection}

Update an existing Collection.

| Input               | Comments                               | Default |
| ------------------- | -------------------------------------- | ------- |
| Frontify Connection |                                        |         |
| Brand ID            | The unique identifier for the Brand.   |         |
| Library ID          | The unique identifier for the Library. |         |
| Collection ID       | ID of the Collection to update.        |         |
| Name                | The display name of the collection.    |         |

### Update Folder {#updatefolder}

Update an existing Folder.

| Input               | Comments                               | Default |
| ------------------- | -------------------------------------- | ------- |
| Frontify Connection |                                        |         |
| Brand ID            | The unique identifier for the Brand.   |         |
| Library ID          | The unique identifier for the Library. |         |
| Folder ID           | ID of the Folder to update.            |         |
| Name                | The new display name of the folder.    |         |
| Description         | A summary of what the folder contains. |         |

### Upload File {#uploadfile}

Upload a new file.

| Input               | Comments                                                                                                                                                                                                      | Default |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Frontify Connection |                                                                                                                                                                                                               |         |
| File Name           | File name.                                                                                                                                                                                                    |         |
| Size                | File size in bytes.                                                                                                                                                                                           |         |
| Chunk Size          | File chunk size in bytes. Value must be integer between 5MB and 1GB. See the [Frontify uploadFile mutation](https://frontify.github.io/graphql-reference/mutations/uploadFile) for full upload documentation. |         |
