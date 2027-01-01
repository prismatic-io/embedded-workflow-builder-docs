---
title: Monday Connector
sidebar_label: Monday
description: Manage monday.com boards and webhooks, find items by column value, send GraphQL requests, and react to new and updated items.
---

![Monday](./assets/monday.png#connector-icon)
[Monday](https://www.monday.com/) is a cloud-based platform that allows companies to create their own applications and work management software.
The **Monday** component allows managing boards and items within a Monday account.

## API Documentation

This component was built using the [Monday GraphQL API](https://developer.monday.com/api-reference/reference/about-the-api-reference), currently utilizing version 2026-07.

## Connections

### API Key {#apikey}

Authenticate requests using an API key.

For testing purposes, an **API Key** connection can be used to authenticate requests to the Monday GraphQL API.

#### Prerequisites

- A Monday account with access to personal API token settings
- For production integrations, OAuth 2.0 is recommended over API key authentication

#### Setup Steps

1. Log in to [Monday](https://monday.com/) and navigate to the user profile menu in the top-right corner
2. Select **Administration** or open the user profile and go to **Developers** > **My Access Tokens**
3. Copy the personal API token displayed on the page
4. For more information, refer to the [Monday authentication documentation](https://developer.monday.com/apps/docs/choosing-auth)

#### Configure the Connection

Create a connection of type **API Key** and enter:

- **API Key**: The personal API token copied from the Monday account settings

| Input   | Comments                                                                                           | Default |
| ------- | -------------------------------------------------------------------------------------------------- | ------- |
| API Key | The Monday.com API key used for authentication. Generate one from the Monday.com account settings. |         |

### OAuth 2.0 (Deprecated) {#oauth}

Authenticate using OAuth 2.0. For monday apps that do not use OAuth 2.1.

Use this connection if the app uses the legacy OAuth 2.0 flow. To check, open **OAuth & Permissions** in the Developer Center and go to the **Scopes** tab: if the **New OAuth flow** toggle is present and disabled, the app uses legacy OAuth 2.0. If the tab reads "New monday.com apps use OAuth 2.1" or the toggle is enabled, use the **OAuth 2.1** connection instead.

To use OAuth 2.0 authentication with monday, [register a monday app](https://developer.monday.com/apps/docs/oauth) in the monday developer portal.

#### Prerequisites

- A Monday account with developer access
- Access to the [Monday App Framework](https://developer.monday.com/)

#### Setup Steps

1. Navigate to the [Monday Developer Center](https://developer.monday.com/apps/) and create a new app
2. In the app settings, select **OAuth** and configure the OAuth settings:
   - Add `https://oauth2.%WHITE_LABEL_BASE_URL%/callback` as the **Redirect URL** in the app's OAuth configuration
3. Under **Permissions**, select the required OAuth scopes for the integration
4. Copy the **Client ID** and **Client Secret** from the app's **OAuth** section
5. For scope reference, see [Monday's OAuth 2.0 documentation](https://developer.monday.com/apps/docs/oauth#permission-scopes)

#### Configure the Connection

Create a connection of type **OAuth 2.0 (Deprecated)** and enter:

- **Client ID**: The Client ID from the Monday app
- **Client Secret**: The Client Secret from the Monday app
- **Scopes**: The OAuth permission scopes required for the integration (space-separated). Refer to [Monday's OAuth 2.0 documentation](https://developer.monday.com/apps/docs/oauth#permission-scopes) for available scopes

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                       | Default                                                                                                                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Scopes        | Space-separated list of OAuth 2.0 permission scopes for Monday. See [Monday.com OAuth scopes](https://developer.monday.com/apps/docs/oauth#permission-scopes). | account:read assets:read boards:read boards:write me:read notifications:write tags:read teams:read updates:read updates:write users:read users:write webhooks:read webhooks:write workspaces:read workspaces:write |
| Client ID     | The Client ID from the Monday.com OAuth application credentials.                                                                                               |                                                                                                                                                                                                                    |
| Client Secret | The Client Secret from the Monday.com OAuth application credentials.                                                                                           |                                                                                                                                                                                                                    |

### OAuth 2.1 {#oauth21}

Authenticate using OAuth 2.1 with PKCE. For monday apps that use OAuth 2.1.

Use this connection if the app uses OAuth 2.1. To check, open **OAuth & Permissions** in the Developer Center and go to the **Scopes** tab: if it reads "New monday.com apps use OAuth 2.1", or if the **New OAuth flow** toggle is enabled, the app uses OAuth 2.1. Otherwise, use the **OAuth 2.0 (Deprecated)** connection.

#### Prerequisites

- A monday account with developer access
- Access to the [monday Developer Center](https://developer.monday.com/)

#### Setup Steps

1. Navigate to the [monday Developer Center](https://developer.monday.com/apps/) and create a new app
2. In the app, open **OAuth & Permissions** and configure the OAuth settings:
   - Add `https://oauth2.%WHITE_LABEL_BASE_URL%/callback` as the **Redirect URL**
3. On the **Scopes** tab, select the OAuth scopes required for the integration
4. Open **General settings** and copy the **Client ID** and **Client Secret** from the **App credentials** tab
5. For scope reference, see [monday's OAuth documentation](https://developer.monday.com/apps/docs/oauth#permission-scopes)

#### Configure the Connection

Create a connection of type **OAuth 2.1** and enter:

- **Client ID**: The Client ID from the monday app
- **Client Secret**: The Client Secret from the monday app
- **Scopes**: The OAuth permission scopes required for the integration (space-separated). Refer to [monday's OAuth documentation](https://developer.monday.com/apps/docs/oauth#permission-scopes) for available scopes

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                       | Default                                                                                                                                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Scopes        | Space-separated list of OAuth 2.1 permission scopes for monday. See [monday.com OAuth scopes](https://developer.monday.com/apps/docs/oauth#permission-scopes). | account:read assets:read boards:read boards:write me:read notifications:write tags:read teams:read updates:read updates:write users:read users:write webhooks:read webhooks:write workspaces:read workspaces:write |
| Client ID     | The Client ID from the monday.com OAuth application credentials.                                                                                               |                                                                                                                                                                                                                    |
| Client Secret | The Client Secret from the monday.com OAuth application credentials.                                                                                           |                                                                                                                                                                                                                    |

## Triggers

### New and Updated Items {#pollchangestrigger}

Retrieves existing and ongoing items for a specified Monday.com board. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                | Default |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           | The Monday.com connection to use.                                                                                                                                                                                                                                       |         |
| Board ID             | The unique identifier for the Monday.com board.                                                                                                                                                                                                                         |         |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each item modified on or after this date once, ignoring the visibility filters. |         |
| Show New Records     | When true, newly created items are included in the trigger output.                                                                                                                                                                                                      | true    |
| Show Updated Records | When true, items updated since the last poll are included in the trigger output.                                                                                                                                                                                        | true    |

### Webhook {#webhook}

Receive webhook events from Monday. Automatically creates and manages webhook subscriptions on instance deploy and removes them on instance delete.

> **Creates webhook:** This trigger configures a webhook in Monday when your %WORKFLOW% is enabled.

| Input          | Comments                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Default |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Monday.com connection to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |         |
| Board ID       | The unique identifier for the Monday.com board.                                                                                                                                                                                                                                                                                                                                                                                                                                                          |         |
| Event          | The type of board event to subscribe to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |         |
| Config         | Optional event-specific configuration as a JSON object. For example, {"columnId": "status"} for change_specific_column_value events.                                                                                                                                                                                                                                                                                                                                                                     |         |
| Signing Secret | The Signing Secret from the Monday.com app whose OAuth token creates the webhook. When provided, the JWT in each delivery's Authorization header is verified against this secret, and unsigned or invalid deliveries are rejected. Monday.com signs board webhooks only when they are created with an integration app's OAuth token, so leave this empty otherwise. See [Monday.com JWT verification docs](https://developer.monday.com/apps/docs/integration-authorization#verify-the-jwt) for details. |         |

## Actions

### Archive Board {#archiveboard}

Archives a board by ID.

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Connection | The Monday.com connection to use.               |         |
| Board ID   | The unique identifier for the Monday.com board. |         |

### Create Board {#createboard}

Creates a new board in Monday.

| Input        | Comments                                                                                                                                                                        | Default |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Monday.com connection to use.                                                                                                                                               |         |
| Workspace ID | The unique identifier of the workspace where the board will be created.                                                                                                         |         |
| Board Name   | The display name of the Monday.com board to create.                                                                                                                             |         |
| Board Kind   | The visibility level of the board. Public boards are visible to all team members; private boards are restricted to invited members; shareable boards can be shared with guests. |         |
| Folder ID    | The unique identifier of the folder in which the board will be created.                                                                                                         |         |
| Template ID  | The unique identifier of the Monday.com template the board is based on.                                                                                                         |         |

### Create Webhook {#createwebhook}

Creates a webhook subscription for a board event.

| Input       | Comments                                                                                                                             | Default |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection  | The Monday.com connection to use.                                                                                                    |         |
| Board ID    | The unique identifier for the Monday.com board.                                                                                      |         |
| Webhook URL | The URL to receive webhook events. Must be a publicly accessible HTTPS endpoint (255 character limit).                               |         |
| Event       | The type of board event to subscribe to.                                                                                             |         |
| Config      | Optional event-specific configuration as a JSON object. For example, {"columnId": "status"} for change_specific_column_value events. |         |

### Delete Webhook {#deletewebhook}

Deletes an existing webhook subscription by ID.

| Input      | Comments                                         | Default |
| ---------- | ------------------------------------------------ | ------- |
| Connection | The Monday.com connection to use.                |         |
| Board ID   | The unique identifier for the Monday.com board.  |         |
| Webhook ID | The unique identifier of the Monday.com webhook. |         |

### Generic GraphQL Request {#genericrequest}

Issues any GraphQL query or mutation with variables.

| Input             | Comments                                                                                                     | Default                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Connection        | The Monday.com connection to use.                                                                            |                                                           |
| Query or Mutation | The GraphQL query or mutation to execute against the Monday.com API.                                         | <code>{<br />me {<br />id<br />email<br />}<br />}</code> |
| Variables         | Key-value pairs of variables to pass to the GraphQL query or mutation. Use this for simple variable input.   | <code>[]</code>                                           |
| Variables Object  | A JSON object of variables to pass to the GraphQL query or mutation. Use this for structured variable input. |                                                           |
| API Version       | The Monday.com API version to use. If not provided, the default 2026-07 version will be used.                |                                                           |

### Get Board {#getboard}

Gets the information and metadata of a board by ID.

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Connection | The Monday.com connection to use.               |         |
| Board ID   | The unique identifier for the Monday.com board. |         |

### Get Items By Column Value {#getitemsbycolumnvaluenew}

Fetches items that have a certain column value.

| Input        | Comments                                                                                                                                                                                           | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Monday.com connection to use.                                                                                                                                                                  |         |
| Board ID     | The unique identifier for the Monday.com board.                                                                                                                                                    |         |
| Column ID    | The ID of the column to filter by. For possible values see the [Monday.com column types reference](https://developer.monday.com/api-reference/reference/column-types-reference#supported-columns). |         |
| Column Value | The value to match against the specified column when searching for items.                                                                                                                          |         |
| Fetch All    | When true, automatically fetches all pages of items matching the column value. When false, a maximum of 500 items will be returned.                                                                | false   |

### List Boards {#listboards}

Lists all available boards in the Monday account.

| Input      | Comments                                                                                                   | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Monday.com connection to use.                                                                          |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Ignores the Limit and Page inputs. | false   |
| Pagination | Page and page-size controls.                                                                               |         |
| Page       | The page number to retrieve from paginated results. Uses 1-based indexing.                                 |         |
| Limit      | The maximum number of results to return. Accepts a value from 1 to 500.                                    |         |

### List Webhooks {#listwebhooks}

Lists all webhook subscriptions for a board.

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Connection | The Monday.com connection to use.               |         |
| Board ID   | The unique identifier for the Monday.com board. |         |
