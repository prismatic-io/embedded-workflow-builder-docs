---
title: Intercom Connector
sidebar_label: Intercom
description: Manage Intercom contacts, companies, tags, and tickets, and react to new and updated records.
---

![Intercom](./assets/intercom.png#connector-icon)
[Intercom](https://www.intercom.com/) is a tool purpose-built for sales, marketing, and support to use together.
This component allows managing contacts, companies, tags, and tickets in Intercom.

## API Documentation

This component was built using the [Intercom REST API](https://developers.intercom.com/docs/references/rest-api/api.intercom.io).

## Connections

### Access Token {#intercomaccessstoken}

Authenticate requests to Intercom using an access token.

Use the Access Token connection when:

- The integration works with the workspace that owns the Intercom app
- Scripts push or extract data from that workspace
- Actions in that workspace are automated programmatically
- The data accessed is the workspace's own customer data

#### How to Get the Access Token

Intercom provides an Access Token as soon as an app is [created](https://app.intercom.com/a/developer-signup) in the workspace. Find it under **Configure > Authentication** for the app in the [Developer Hub](https://app.intercom.com/a/apps/_/developer-hub/app-packages).

It also appears on the app's **Test & Publish > Your Workspaces** page, which lists every workspace that has the app installed. Refer to Intercom's [Installing & Uninstalling Apps guide](https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/installing-uninstalling-apps) for details.

#### Configure the Connection

- Enter the token into the **Access Token** field.
- Optionally, enter an **API Version** such as `2.15` to send that version with every request. Leave it blank to use the version selected for the app under **API Version** in the Developer Hub. Refer to the [Intercom API changelog](https://developers.intercom.com/docs/build-an-integration/learn-more/rest-apis/api-changelog) for the available versions and what changed in each.
- Select the **Region** where the Intercom workspace is hosted. Leave it as **United States** unless the workspace is hosted in Europe or Australia. Refer to the [Intercom API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io) for the regional servers.

#### Never Share the Access Token with a Third Party

The Access Token grants access to private Intercom data and must be treated like a password. Never give it to an app provider that asks for it: apps are required to use OAuth rather than requesting Access Tokens.

| Input        | Comments                                                                                                                                                                                                                                                                                                | Default |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Access Token | The access token for the Intercom app, found under **Configure > Authentication** in the Developer Hub. See [Authentication](https://developers.intercom.com/docs/build-an-integration/learn-more/authentication).                                                                                      |         |
| API Version  | The Intercom API version to send with every request, such as 2.15. Leave blank to use the version selected for the app in the Intercom Developer Hub. See the [API changelog](https://developers.intercom.com/docs/build-an-integration/learn-more/rest-apis/api-changelog) for the available versions. |         |
| Region       | The region where the Intercom workspace is hosted. Leave as United States unless the workspace is hosted in Europe or Australia. See the [API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io) for the regional servers.                                            | us      |

### OAuth 2.0 {#intercom}

Authenticate using OAuth 2.0.

To connect to Intercom, create a new app in the [Developer Hub](https://developers.intercom.com/).

Click **New App** and select **Public app** (select **Internal integration** instead when the integration does not connect to customer Intercom workspaces).

To enable OAuth, navigate to **Authentication**, click **Edit**, and check **Use OAuth**. Click **Add redirect URL** and enter the callback URL: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`

Optionally, reduce the selected **Permissions** (scopes). Once complete, click **Save**.

Next, collect the **Client ID** and **Client secret** from the **Basic information** page.

Create the OAuth 2.0 connection to Intercom:

- Enter the **Client ID** and **Client secret** values into the same named fields.
- Optionally, enter an **API Version** such as `2.15` to send that version with every request. Leave it blank to use the version selected for the app under **API Version** in the Developer Hub. Refer to the [Intercom API changelog](https://developers.intercom.com/docs/build-an-integration/learn-more/rest-apis/api-changelog) for the available versions and what changed in each.
- Select the **Region** where the Intercom workspace is hosted. Leave it as **United States** unless the workspace is hosted in Europe or Australia. Refer to the [Intercom API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io) for the regional servers.

The authorization page is served from Intercom's United States host. According to Intercom's [OAuth guide](https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/setting-up-oauth), a user who signs in with Google on a host that does not match the workspace's region cannot complete authorization. For a workspace hosted in Europe or Australia, sign in with an email and password, or use the Access Token connection.

Save the integration to authenticate to Intercom.

#### App Review

Intercom requires public apps to pass an app review before they can be used outside the development workspace. This process verifies the app's functionality and confirms it complies with Intercom's developer policies before it can serve external customers.

Intercom apps pass through two states before they are ready for deployment.

**Pre-review:** Only users within the development workspace can authenticate. Users from any other Intercom workspace who attempt to authorize receive an error. Authorization cannot be completed outside the development workspace. This is the expected state during development and testing.

**Approved:** Any Intercom user can authenticate with the integration. No restriction is shown.

**Submit for app review before deploying to end users.** Without approval, users outside the development workspace cannot authenticate. Only members of the development workspace can connect to the integration.

Both listed apps (published in the [Intercom App Store](https://www.intercom.com/app-store)) and unlisted public apps require review. Review typically takes up to 7 business days.

To submit the app for review:

1. In the [Developer Hub](https://developers.intercom.com/), navigate to the app
2. Under **Publishing**, select **Submit for review**
3. Complete the submission form, which includes:
   - A description of the integration's functionality
   - A screen recording or video demo demonstrating the OAuth flow and key features
4. Submit. Intercom will notify you when review is complete

For detailed submission requirements, refer to the [Intercom app review documentation](https://developers.intercom.com/docs/publish-to-the-app-store/review-publish-your-app).

:::note[Internal Integrations]
If the integration is only used within a single Intercom workspace (created as **Internal integration** rather than **Public app**), app review is not required. Internal integrations cannot be used across multiple customer workspaces.
:::

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                                                                                                                                                                                                                           | Default |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Client ID     | The Client ID of the Intercom app, found on the **Basic Information** page for the app in the Developer Hub. See [Setting up OAuth](https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/setting-up-oauth).                                                                                                                                                                         |         |
| Client Secret | The Client Secret of the Intercom app, found on the **Basic Information** page for the app in the Developer Hub. See [Setting up OAuth](https://developers.intercom.com/docs/build-an-integration/learn-more/authentication/setting-up-oauth).                                                                                                                                                                     |         |
| API Version   | The Intercom API version to send with every request, such as 2.15. Leave blank to use the version selected for the app in the Intercom Developer Hub. See the [API changelog](https://developers.intercom.com/docs/build-an-integration/learn-more/rest-apis/api-changelog) for the available versions.                                                                                                            |         |
| Region        | The region where the Intercom workspace is hosted. Leave as United States unless the workspace is hosted in Europe or Australia. See the [API reference](https://developers.intercom.com/docs/references/rest-api/api.intercom.io) for the regional servers. The authorization page uses the United States host, so for a workspace in Europe or Australia, sign in with an email and password rather than Google. | us      |

## Triggers

### New and Updated Records {#pollchangestrigger}

Retrieves existing and ongoing records for a specified Intercom resource type. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                            | Default |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           |                                                                                                                                                                                                                                                                                     |         |
| Resource Type        | The type of resource to poll for new and updated records.                                                                                                                                                                                                                           |         |
| Show New Records     | Include newly created records in trigger results.                                                                                                                                                                                                                                   | true    |
| Show Updated Records | Include updated records in trigger results.                                                                                                                                                                                                                                         | true    |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the trigger's visibility filters. |         |

## Actions

### Archive Contact {#archivecontact}

Archive an existing Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |

### Attach Company to Contact {#attachcompany}

Attach Company to Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |
| Company ID | The unique identifier for the company.             |         |

### Attach Tag to Contact {#attachtag}

Attach a Tag to a Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |
| Tag ID     | The unique identifier for the tag.                 |         |

### Create Company {#createcompany}

Create a new Company.

| Input             | Comments                                                                                    | Default |
| ----------------- | ------------------------------------------------------------------------------------------- | ------- |
| Connection        |                                                                                             |         |
| Company ID        | The unique identifier for the company.                                                      |         |
| Remote Created At | The time the company was created in the external system. Format: Unix timestamp in seconds. |         |
| Name              | The company's display name in Intercom.                                                     |         |
| Company Details   | Monthly spend, plan, size, website, and industry.                                           |         |
| Monthly Spend     | The monthly revenue the company generates, as a whole number.                               |         |
| Plan              | Name of the plan associated with the company                                                |         |
| Size              | Number of employees in this company                                                         |         |
| Website           | The company's website, such as its homepage URL.                                            |         |
| Industry          | The industry the company operates in, such as Manufacturing.                                |         |

### Create Contact {#createcontact}

Create a new Contact.

| Input                    | Comments                                                                                                   | Default |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------- |
| Connection               |                                                                                                            |         |
| Role                     | Whether the contact is a user (has signed up) or a lead.                                                   |         |
| Email                    | The email address of the contact.                                                                          |         |
| External ID              | Unique identifier for the entity from external systems                                                     |         |
| Phone                    | The contact's phone number, including the country code.                                                    |         |
| Name                     | Name of the contact                                                                                        |         |
| Additional Fields        | Additional optional fields: includes Avatar URL, Signed Up At, Last Seen At, and Unsubscribed From Emails. |         |
| Avatar URL               | An image URL containing the avatar of a contact                                                            |         |
| Signed Up At             | The time the contact signed up. Format: Unix timestamp in seconds.                                         |         |
| Last Seen At             | The time the contact was last seen. Format: Unix timestamp in seconds.                                     |         |
| Unsubscribed From Emails | When true, the contact is unsubscribed from emails.                                                        | false   |

### Create Tag {#createtag}

Create a new Tag.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection |                                              |         |
| Name       | The tag name shown in Intercom, such as VIP. |         |

### Create Ticket {#createticket}

Create a new Ticket.

| Input             | Comments                                                                                                                                                                          | Default |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        |                                                                                                                                                                                   |         |
| Ticket Type ID    | The unique identifier for the ticket type to create.                                                                                                                              |         |
| Contact ID        | The unique identifier for the contact the ticket is created for.                                                                                                                  |         |
| Company ID        | The unique identifier for the company, as set when the company was created.                                                                                                       |         |
| Ticket Attributes | The attributes set on the ticket. When setting the default title and description attributes, the attribute keys that should be used are _default_title_ and _default_description_ |         |

### Delete Company {#deletecompany}

Delete an existing Company.

| Input      | Comments                               | Default |
| ---------- | -------------------------------------- | ------- |
| Connection |                                        |         |
| Company ID | The unique identifier for the company. |         |

### Delete Contact {#deletecontact}

Delete an existing Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |

### Delete Tag {#deletetag}

Delete an existing Tag.

| Input      | Comments                           | Default |
| ---------- | ---------------------------------- | ------- |
| Connection |                                    |         |
| Tag ID     | The unique identifier for the tag. |         |

### Detach Company from Contact {#detachcompany}

Detach Company from Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |
| Company ID | The unique identifier for the company.             |         |

### Detach Tag from Contact {#detachtag}

Detach a Tag from a Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |
| Tag ID     | The unique identifier for the tag.                 |         |

### Get Company {#getcompany}

Retrieves an existing Company.

| Input      | Comments                               | Default |
| ---------- | -------------------------------------- | ------- |
| Connection |                                        |         |
| Company ID | The unique identifier for the company. |         |

### Get Contact {#getcontact}

Retrieves an existing Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |

### List Companies {#listcompanies}

Page through all Companies.

| Input                 | Comments                                                                                                                      | Default |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection            |                                                                                                                               |         |
| Fetch All             | When true, automatically fetches all pages of results using pagination.                                                       | false   |
| Pagination            | Page, page-size, and cursor controls for paging through results.                                                              |         |
| Page                  | The page number of results to fetch, starting at 1.                                                                           |         |
| Per Page              | How many results to return per page. Default is 15. Max is 50.                                                                |         |
| Starting After Cursor | The pagination cursor from a previous response's `pages.next.starting_after` value. Leave blank to start from the first page. |         |
| Order                 | The order to sort the results in. Default is 'desc'.                                                                          | desc    |
| Name                  | Name of the company to be used as filter.                                                                                     |         |
| Company ID            | The unique identifier for the company to filter by.                                                                           |         |
| Tag ID                | The unique identifier for the tag to filter by.                                                                               |         |
| Segment ID            | Id of the segment to be used as filter.                                                                                       |         |

### List Contacts {#listcontacts}

Page through all Contacts.

| Input                 | Comments                                                                                                                      | Default |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection            |                                                                                                                               |         |
| Fetch All             | When true, automatically fetches all pages of results using pagination.                                                       | false   |
| Pagination            | Page, page-size, and cursor controls for paging through results.                                                              |         |
| Page                  | The page number of results to fetch, starting at 1.                                                                           |         |
| Per Page              | How many results to return per page. Default is 15. Max is 50.                                                                |         |
| Starting After Cursor | The pagination cursor from a previous response's `pages.next.starting_after` value. Leave blank to start from the first page. |         |
| Order                 | The order to sort the results in. Default is 'desc'.                                                                          | desc    |

### List Tags {#listtags}

List all Tags.

| Input      | Comments | Default |
| ---------- | -------- | ------- |
| Connection |          |         |

### List Ticket Types {#listtickettypes}

Get a list of all ticket types for a workspace.

| Input      | Comments | Default |
| ---------- | -------- | ------- |
| Connection |          |         |

### Raw Request {#rawrequest}

Send a raw request to Intercom.

| Input                   | Comments                                                                                                                                                                                         | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              |                                                                                                                                                                                                  |                 |
| URL                     | This is the URL to call.                                                                                                                                                                         |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                          |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                        |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                             | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                 | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                           | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                              | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                      | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                         | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                              |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                              | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors. | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                              | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                    | false           |

### Retrieve Ticket {#getticket}

Retrieve a ticket by ID.

| Input      | Comments                      | Default |
| ---------- | ----------------------------- | ------- |
| Connection |                               |         |
| Ticket ID  | ID of the ticket to retrieve. |         |

### Search Contacts {#searchcontacts}

Search through all Contacts.

| Input                 | Comments                                                                                                                      | Default |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection            |                                                                                                                               |         |
| Role                  | Whether the contact is a user (has signed up) or a lead.                                                                      |         |
| Name                  | Name of the contact                                                                                                           |         |
| Email                 | The email address of the contact.                                                                                             |         |
| JSON Query            | A custom Intercom search query in JSON. When set, replaces the query built from Role, Name and Email.                         |         |
| Starting After Cursor | The pagination cursor from a previous response's `pages.next.starting_after` value. Leave blank to start from the first page. |         |

### Unarchive Contact {#unarchivecontact}

Unarchive an archived Contact.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection |                                                    |         |
| Contact ID | Unique identifier for the entity given by Intercom |         |

### Update Company {#updatecompany}

Update an existing Company.

| Input             | Comments                                                                                    | Default |
| ----------------- | ------------------------------------------------------------------------------------------- | ------- |
| Connection        |                                                                                             |         |
| Company ID        | The unique identifier for the company.                                                      |         |
| Remote Created At | The time the company was created in the external system. Format: Unix timestamp in seconds. |         |
| Name              | The company's display name in Intercom.                                                     |         |
| Company Details   | Monthly spend, plan, size, website, and industry.                                           |         |
| Monthly Spend     | The monthly revenue the company generates, as a whole number.                               |         |
| Plan              | Name of the plan associated with the company                                                |         |
| Size              | Number of employees in this company                                                         |         |
| Website           | The company's website, such as its homepage URL.                                            |         |
| Industry          | The industry the company operates in, such as Manufacturing.                                |         |

### Update Contact {#updatecontact}

Update an existing Contact.

| Input                    | Comments                                                                                                   | Default |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- | ------- |
| Connection               |                                                                                                            |         |
| Contact ID               | Unique identifier for the entity given by Intercom                                                         |         |
| Role                     | Whether the contact is a user (has signed up) or a lead.                                                   |         |
| Email                    | The email address of the contact.                                                                          |         |
| External ID              | Unique identifier for the entity from external systems                                                     |         |
| Phone                    | The contact's phone number, including the country code.                                                    |         |
| Name                     | Name of the contact                                                                                        |         |
| Additional Fields        | Additional optional fields: includes Avatar URL, Signed Up At, Last Seen At, and Unsubscribed From Emails. |         |
| Avatar URL               | An image URL containing the avatar of a contact                                                            |         |
| Signed Up At             | The time the contact signed up. Format: Unix timestamp in seconds.                                         |         |
| Last Seen At             | The time the contact was last seen. Format: Unix timestamp in seconds.                                     |         |
| Unsubscribed From Emails | When true, the contact is unsubscribed from emails.                                                        | false   |

### Update Tag {#updatetag}

Update an existing Tag.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection |                                              |         |
| Tag ID     | The unique identifier for the tag.           |         |
| Name       | The tag name shown in Intercom, such as VIP. |         |
