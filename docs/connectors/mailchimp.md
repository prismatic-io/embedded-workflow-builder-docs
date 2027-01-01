---
title: Mailchimp Connector
sidebar_label: Mailchimp
description: Manage Mailchimp lists, members, and webhooks, send campaigns, and manage e-commerce stores, customers, products, carts, and orders.
---

![Mailchimp](./assets/mailchimp.png#connector-icon)
[Mailchimp](https://mailchimp.com/) is a marketing automation platform and email marketing service.
This component allows managing Mailchimp audiences, members, campaigns, and webhooks, along with e-commerce stores, customers, products, carts, and orders.

## API Documentation

This component was built using the [Mailchimp Marketing API](https://mailchimp.com/developer/marketing/api/root/list).

## Connections

### API Key {#apikey}

Authenticate requests to Mailchimp using an API key

To authenticate with Mailchimp using an API Key, generate a key from the Mailchimp account settings.

For detailed information about API key authentication, refer to [Mailchimp's API quickstart guide](https://mailchimp.com/developer/marketing/build/start-developing/send-your-first-api-request).

#### Prerequisites

- A [Mailchimp account](https://mailchimp.com/) with admin access
- Access to the **API Keys** page in the Mailchimp account settings (see [About API Keys](https://mailchimp.com/help/about-api-keys/))

#### Setup Steps

To generate an API key:

1. Navigate to **Account > Extras > API Keys** in the Mailchimp account settings.
2. Scroll to the **Your API keys** section.
3. Click **Create A Key** to generate a new API key.
4. Enter a descriptive name for the key (e.g., "Integration API Key").
5. Copy the generated API key value.

#### Configure the Connection

- Enter the full **API Key** (including the data center suffix) into the connection configuration.

| Input   | Comments                                                                                                                                                                                                             | Default |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| API Key | The Mailchimp API Key. Generate one in the Mailchimp account under Account > Extras > API Keys, as described in [About API Keys](https://mailchimp.com/help/about-api-keys/). The key includes a data center suffix. |         |

### OAuth 2.0 {#oauth2}

Authenticate using OAuth 2.0

To connect to Mailchimp using OAuth 2.0, an OAuth application must be registered in the Mailchimp account.

For detailed information about Mailchimp OAuth, refer to the [Mailchimp OAuth 2.0 documentation](https://mailchimp.com/developer/marketing/build/start-developing/set-up-an-oauth-app).

#### Prerequisites

- A [Mailchimp account](https://mailchimp.com/) with admin access
- Access to the **Mailchimp OAuth Apps** page in the Mailchimp account settings

#### Setup Steps

1. Navigate to **Account > Extras > API Keys > OAuth 2.0** in the Mailchimp account settings.
2. Click **Register an App** to create a new OAuth application.
3. Fill in the required fields:
   - **App Name**: A descriptive name for the application
   - **App Description**: A brief description of what the application does
   - **Redirect URL**: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
4. Click **Create** to register the application.
5. Once created, copy the **Client ID** and **Client Secret** values displayed on the app details page.

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the registered OAuth application.
- The **Authorize URL** and **Token URL** are pre-configured with the correct Mailchimp endpoints.

The connection is now ready to authenticate with Mailchimp.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                                                   | Default |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Client ID     | The Client ID of the Mailchimp OAuth app. Find it in the Mailchimp account under Account > Extras > API Keys > OAuth 2.0; see [Set up an OAuth app](https://mailchimp.com/developer/marketing/build/start-developing/set-up-an-oauth-app). |         |
| Client Secret | The Client Secret of the Mailchimp OAuth app. Keep this value secure.                                                                                                                                                                      |         |

## Triggers

### List Events Webhook {#listeventswebhook}

Receive list event notifications from Mailchimp. Automatically creates and manages a webhook subscription for selected event types when the instance is deployed, and removes the subscription when the instance is deleted.

> **Creates webhook:** This trigger configures a webhook in Mailchimp when your %WORKFLOW% is enabled.

| Input      | Comments                                                                                                                                                     | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The Mailchimp connection to use.                                                                                                                             |                 |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                      |                 |
| Events     | Select the events that will trigger the webhook (e.g., subscribe, unsubscribe, profile update).                                                              | <code>[]</code> |
| Sources    | Select the sources that should trigger the webhook. User: changes made by subscribers. Admin: changes made by account admins. API: changes made via the API. | <code>[]</code> |

### Webhook {#webhook}

Receive webhook requests from Mailchimp for manually configured webhooks.

## Actions

### Add Customer {#addcustomer}

Add a new customer to a store

| Input         | Comments                                                                                                                                                                                                                                                                                 | Default |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID      | The unique identifier for the e-commerce store.                                                                                                                                                                                                                                          |         |
| Customer ID   | The unique identifier for the customer.                                                                                                                                                                                                                                                  |         |
| Email         | The email address of the subscriber.                                                                                                                                                                                                                                                     |         |
| Opt In Status | When true, the customer is opted-in to receive marketing communications. This value will not overwrite the opt-in status of pre-existing list members but will apply to new members added through the e-commerce API. Customers who don't opt in will be added as Transactional members. | false   |
| Company       | The organization name, such as the business that owns the list or the customer's employer.                                                                                                                                                                                               |         |
| First Name    | The customer's given name, used in personalized emails.                                                                                                                                                                                                                                  |         |
| Last Name     | The customer's family name, used in personalized emails.                                                                                                                                                                                                                                 |         |
| Address       | Street, city, state, postal code, and country.                                                                                                                                                                                                                                           |         |
| Address 1     | The first line of the street address.                                                                                                                                                                                                                                                    |         |
| Address 2     | The second line of the street address (apartment, suite, etc.).                                                                                                                                                                                                                          |         |
| City          | The city of the mailing address, such as San Francisco.                                                                                                                                                                                                                                  |         |
| Province      | The province name (primarily for Canadian addresses).                                                                                                                                                                                                                                    |         |
| Province Code | The province code (primarily for Canadian addresses).                                                                                                                                                                                                                                    |         |
| Postal Code   | The postal or ZIP code.                                                                                                                                                                                                                                                                  |         |
| Country       | The full country name of the mailing address, such as United States.                                                                                                                                                                                                                     |         |
| Country Code  | The two-letter ISO country code (e.g., US, CA, GB).                                                                                                                                                                                                                                      |         |
| Connection    | The Mailchimp connection to use.                                                                                                                                                                                                                                                         |         |

### Add List {#addlist}

Create a new list in the Mailchimp account.

| Input                 | Comments                                                                                                                                                                                                 | Default |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Name                  | The name of the audience list.                                                                                                                                                                           |         |
| Permission reminder   | The permission reminder text explaining why subscribers are receiving emails.                                                                                                                            |         |
| Email Type Option     | When true, the list supports multiple email formats and subscribers can choose between HTML or plain-text emails. When false, subscribers will receive HTML emails with a plain-text alternative backup. | false   |
| From Name             | The default 'from' name displayed for campaigns sent to this list.                                                                                                                                       |         |
| From Email            | The default 'from' email address for campaigns sent to this list.                                                                                                                                        |         |
| Subject               | The subject line of the email.                                                                                                                                                                           |         |
| Language              | The default language for this list's forms (use ISO 639-1 language code).                                                                                                                                |         |
| Company               | The organization name, such as the business that owns the list or the customer's employer.                                                                                                               |         |
| Address 1             | The first line of the street address.                                                                                                                                                                    |         |
| Address 2             | The second line of the street address (apartment, suite, etc.).                                                                                                                                          |         |
| City                  | The city of the mailing address, such as San Francisco.                                                                                                                                                  |         |
| State                 | The state or region code.                                                                                                                                                                                |         |
| Postal Code           | The postal or ZIP code.                                                                                                                                                                                  |         |
| Country               | The full country name of the mailing address, such as United States.                                                                                                                                     |         |
| Phone                 | The phone number in E.164 format or local format.                                                                                                                                                        |         |
| Marketing Permissions | When true, the list has marketing permissions (e.g., GDPR) enabled.                                                                                                                                      | false   |
| Connection            | The Mailchimp connection to use.                                                                                                                                                                         |         |

### Add Member {#addmember}

Add a new member to a list

| Input        | Comments                                                                                                                                                                                                   | Default         |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| List ID      | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                                                    |                 |
| Email        | The email address of the subscriber.                                                                                                                                                                       |                 |
| Status       | The subscriber's current status. Possible values: "subscribed", "unsubscribed", "cleaned", "pending", or "transactional".                                                                                  |                 |
| Language     | The default language for this list's forms (use ISO 639-1 language code).                                                                                                                                  |                 |
| Email Type   | The type of email format the member prefers: 'html' or 'text'.                                                                                                                                             |                 |
| Merge Fields | Merge fields (audience fields) as key-value pairs where the key is the merge tag. See [Mailchimp's merge fields documentation](https://mailchimp.com/developer/marketing/concepts/audiences/merge-fields). | <code>[]</code> |
| Tags         | Tags associated with the member. Provide a list of tag names.                                                                                                                                              | <code>[]</code> |
| Interests    | Interest categories as key-value pairs where the key is the interest ID and the value is true/false.                                                                                                       | <code>[]</code> |
| VIP          | When true, marks the subscriber as a VIP member with priority status.                                                                                                                                      | false           |
| Connection   | The Mailchimp connection to use.                                                                                                                                                                           |                 |

### Add Webhook {#addwebhook}

Create a new webhook for a specific list/audience.

| Input       | Comments                                                                                                                                                     | Default         |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection  | The Mailchimp connection to use.                                                                                                                             |                 |
| List ID     | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                      |                 |
| Webhook URL | The URL where the webhook will send requests, such as the URL of a flow's webhook trigger.                                                                   |                 |
| Events      | Select the events that will trigger the webhook (e.g., subscribe, unsubscribe, profile update).                                                              | <code>[]</code> |
| Sources     | Select the sources that should trigger the webhook. User: changes made by subscribers. Admin: changes made by account admins. API: changes made via the API. | <code>[]</code> |

### Archive Member {#archivemember}

Archive a list member

| Input          | Comments                                                                                                                                                                   | Default |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID        | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                    |         |
| SubscriberHash | The MD5 hash of the lowercase version of the list member's email address (32-character hex string). This endpoint also accepts plain email addresses in place of the hash. |         |
| Connection     | The Mailchimp connection to use.                                                                                                                                           |         |

### Delete Cart {#deletecart}

Delete a specific cart

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store. |         |
| Cart ID    | The unique identifier for the cart.             |         |
| Connection | The Mailchimp connection to use.                |         |

### Delete Cart Line Item {#deletecartlineitem}

Delete a specific line item from a cart.

| Input      | Comments                                                      | Default |
| ---------- | ------------------------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store.               |         |
| Cart ID    | The unique identifier for the cart.                           |         |
| Line ID    | The unique identifier for the line item in the cart or order. |         |
| Connection | The Mailchimp connection to use.                              |         |

### Delete Customer {#deletecustomer}

Delete a customer from a store

| Input       | Comments                                        | Default |
| ----------- | ----------------------------------------------- | ------- |
| Store ID    | The unique identifier for the e-commerce store. |         |
| Customer ID | The unique identifier for the customer.         |         |
| Connection  | The Mailchimp connection to use.                |         |

### Delete List {#deletelist}

Delete a list from the Mailchimp account.

| Input      | Comments                                                                                                                                | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults. |         |
| Connection | The Mailchimp connection to use.                                                                                                        |         |

### Delete Member {#deletemember}

Delete all personally identifiable information related to a list member, and remove them from a list. This will make it impossible to re-import the list member

| Input          | Comments                                                                                                                                                                   | Default |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID        | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                    |         |
| SubscriberHash | The MD5 hash of the lowercase version of the list member's email address (32-character hex string). This endpoint also accepts plain email addresses in place of the hash. |         |
| Connection     | The Mailchimp connection to use.                                                                                                                                           |         |

### Delete Order {#deleteorder}

Delete an order

| Input      | Comments                                          | Default |
| ---------- | ------------------------------------------------- | ------- |
| Order ID   | The unique identifier for the order in the store. |         |
| Store ID   | The unique identifier for the e-commerce store.   |         |
| Connection | The Mailchimp connection to use.                  |         |

### Delete Order Line Item {#deleteorderlineitem}

Delete an order Line Item

| Input      | Comments                                                      | Default |
| ---------- | ------------------------------------------------------------- | ------- |
| Order ID   | The unique identifier for the order in the store.             |         |
| Store ID   | The unique identifier for the e-commerce store.               |         |
| Line ID    | The unique identifier for the line item in the cart or order. |         |
| Connection | The Mailchimp connection to use.                              |         |

### Delete Product {#deleteproduct}

Delete a product from a store

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store. |         |
| Product ID | The unique identifier for the product.          |         |
| Connection | The Mailchimp connection to use.                |         |

### Delete Webhook {#deletewebhook}

Delete a webhook from a specific list/audience.

| Input      | Comments                                                                                                                                | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Mailchimp connection to use.                                                                                                        |         |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults. |         |
| Webhook ID | The unique identifier for the webhook (10-character alphanumeric string).                                                               |         |

### Get Cart {#getcart}

Get information about a specific cart

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store. |         |
| Cart ID    | The unique identifier for the cart.             |         |
| Connection | The Mailchimp connection to use.                |         |

### Get Cart Line Item {#getcartlineitem}

Get information about a cart's specific line item

| Input      | Comments                                                      | Default |
| ---------- | ------------------------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store.               |         |
| Cart ID    | The unique identifier for the cart.                           |         |
| Line ID    | The unique identifier for the line item in the cart or order. |         |
| Connection | The Mailchimp connection to use.                              |         |

### Get Customer {#getcustomerinfo}

Get information about a store's specific customer

| Input       | Comments                                        | Default |
| ----------- | ----------------------------------------------- | ------- |
| Store ID    | The unique identifier for the e-commerce store. |         |
| Customer ID | The unique identifier for the customer.         |         |
| Connection  | The Mailchimp connection to use.                |         |

### Get List {#getlist}

Get information about a specific list in the Mailchimp account. Results include list members who have signed up but haven't confirmed their subscription yet and unsubscribed or cleaned.

| Input      | Comments                                                                                                                                | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults. |         |
| Connection | The Mailchimp connection to use.                                                                                                        |         |

### Get Lists Info {#getlistsinfo}

Get information about all lists in the account

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### Get Member {#getmember}

Get information about a specific list member, including a currently subscribed, unsubscribed, or bounced member

| Input          | Comments                                                                                                                                                                   | Default |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID        | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                    |         |
| SubscriberHash | The MD5 hash of the lowercase version of the list member's email address (32-character hex string). This endpoint also accepts plain email addresses in place of the hash. |         |
| Connection     | The Mailchimp connection to use.                                                                                                                                           |         |

### Get Order {#getorderinfo}

Get information about a specific order

| Input      | Comments                                          | Default |
| ---------- | ------------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store.   |         |
| Order ID   | The unique identifier for the order in the store. |         |
| Connection | The Mailchimp connection to use.                  |         |

### Get Order Line Item {#getorderlineitem}

Get an order Line Item

| Input      | Comments                                                      | Default |
| ---------- | ------------------------------------------------------------- | ------- |
| Order ID   | The unique identifier for the order in the store.             |         |
| Store ID   | The unique identifier for the e-commerce store.               |         |
| Line ID    | The unique identifier for the line item in the cart or order. |         |
| Connection | The Mailchimp connection to use.                              |         |

### Get Product {#getproductinfo}

Get information about a specific product

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store. |         |
| Product ID | The unique identifier for the product.          |         |
| Connection | The Mailchimp connection to use.                |         |

### Get Store {#getstore}

Get information about a specific store

| Input      | Comments                                        | Default |
| ---------- | ----------------------------------------------- | ------- |
| Store ID   | The unique identifier for the e-commerce store. |         |
| Connection | The Mailchimp connection to use.                |         |

### Get Webhook {#getwebhook}

Get information about a specific webhook for a list/audience.

| Input      | Comments                                                                                                                                | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Mailchimp connection to use.                                                                                                        |         |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults. |         |
| Webhook ID | The unique identifier for the webhook (10-character alphanumeric string).                                                               |         |

### List Account Orders {#listaccountorders}

Get information about an account's orders

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |

### List Campaigns {#listcampaigns}

Get all campaigns in an account

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Cart Line Items {#listcartlineitem}

Get information about a cart's line items.

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Cart ID      | The unique identifier for the cart.                                                                                                          |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Carts {#listcarts}

Get information about a store's carts

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Customers {#listcustomers}

Get information about a store's customers

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Members {#listmembers}

Get information about members in a specific Mailchimp list

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID      | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.      |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Order Line Items {#listorderlineitems}

List Order Line items

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Order ID     | The unique identifier for the order in the store.                                                                                            |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Orders {#listorders}

List all the orders in a store

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Products {#listproducts}

List all products from a store

| Input        | Comments                                                                                                                                     | Default |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID     | The unique identifier for the e-commerce store.                                                                                              |         |
| Fetch All    | When true, automatically fetches all pages of results. The Count and Offset inputs are ignored when this is enabled.                         | false   |
| Pagination   | Page and page-size controls.                                                                                                                 |         |
| Result Count | The maximum number of results to return per page (1-1000). Defaults to 10 if not specified.                                                  |         |
| Offset       | The number of records to skip before returning results. Use with Count for pagination (e.g., offset 10 with count 50 returns records 11-60). |         |
| Connection   | The Mailchimp connection to use.                                                                                                             |         |

### List Stores {#liststores}

Get information about all stores in the account

| Input      | Comments                         | Default |
| ---------- | -------------------------------- | ------- |
| Connection | The Mailchimp connection to use. |         |

### List Webhooks {#listwebhooks}

List all webhooks configured for a specific list/audience.

| Input      | Comments                                                                                                                                | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Mailchimp connection to use.                                                                                                        |         |
| List ID    | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults. |         |

### Ping {#ping}

Send a ping to determine the status of the Mailchimp servers

| Input      | Comments                         | Default |
| ---------- | -------------------------------- | ------- |
| Connection | The Mailchimp connection to use. |         |

### Raw Request {#rawrequest}

Send raw HTTP request to Mailchimp

| Input                   | Comments                                                                                                                                                                                                                                                             | Default         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              | The Mailchimp connection to use.                                                                                                                                                                                                                                     |                 |
| URL                     | Input the path only (/reporting/facebook-ads). The base URL is already included (https://${dc}.api.mailchimp.com/3.0). For example, to connect to https://${dc}.api.mailchimp.com/3.0/reporting/facebook-ads, only /reporting/facebook-ads is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                              |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                            |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                 | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                     | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                               | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                  | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                          | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                             | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                  |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                  | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                     | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                  | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                        | false           |

### Send Campaign {#sendcampaign}

Send a Mailchimp campaign. For RSS Campaigns, the campaign will send according to its schedule. All other campaigns will send immediately.

| Input       | Comments                                                                   | Default |
| ----------- | -------------------------------------------------------------------------- | ------- |
| Campaign ID | The unique identifier for the campaign (10-character alphanumeric string). |         |
| Connection  | The Mailchimp connection to use.                                           |         |

### Update Customer {#updatecustomer}

Update a specific customer's information

| Input         | Comments                                                                                                                                                                                                                                                                                 | Default |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Store ID      | The unique identifier for the e-commerce store.                                                                                                                                                                                                                                          |         |
| Customer ID   | The unique identifier for the customer.                                                                                                                                                                                                                                                  |         |
| Opt In Status | When true, the customer is opted-in to receive marketing communications. This value will not overwrite the opt-in status of pre-existing list members but will apply to new members added through the e-commerce API. Customers who don't opt in will be added as Transactional members. | false   |
| Company       | The organization name, such as the business that owns the list or the customer's employer.                                                                                                                                                                                               |         |
| First Name    | The customer's given name, used in personalized emails.                                                                                                                                                                                                                                  |         |
| Last Name     | The customer's family name, used in personalized emails.                                                                                                                                                                                                                                 |         |
| Address       | Street, city, state, postal code, and country.                                                                                                                                                                                                                                           |         |
| Address 1     | The first line of the street address.                                                                                                                                                                                                                                                    |         |
| Address 2     | The second line of the street address (apartment, suite, etc.).                                                                                                                                                                                                                          |         |
| City          | The city of the mailing address, such as San Francisco.                                                                                                                                                                                                                                  |         |
| Province      | The province name (primarily for Canadian addresses).                                                                                                                                                                                                                                    |         |
| Province Code | The province code (primarily for Canadian addresses).                                                                                                                                                                                                                                    |         |
| Postal Code   | The postal or ZIP code.                                                                                                                                                                                                                                                                  |         |
| Country       | The full country name of the mailing address, such as United States.                                                                                                                                                                                                                     |         |
| Country Code  | The two-letter ISO country code (e.g., US, CA, GB).                                                                                                                                                                                                                                      |         |
| Connection    | The Mailchimp connection to use.                                                                                                                                                                                                                                                         |         |

### Update List {#updatelist}

Update the information or metadata of a list

| Input                 | Comments                                                                                                                                                                                                 | Default |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| List ID               | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                                                  |         |
| Name                  | The name of the audience list.                                                                                                                                                                           |         |
| Permission reminder   | The permission reminder text explaining why subscribers are receiving emails.                                                                                                                            |         |
| Email Type Option     | When true, the list supports multiple email formats and subscribers can choose between HTML or plain-text emails. When false, subscribers will receive HTML emails with a plain-text alternative backup. | false   |
| From Name             | The default 'from' name displayed for campaigns sent to this list.                                                                                                                                       |         |
| From Email            | The default 'from' email address for campaigns sent to this list.                                                                                                                                        |         |
| Subject               | The subject line of the email.                                                                                                                                                                           |         |
| Language              | The default language for this list's forms (use ISO 639-1 language code).                                                                                                                                |         |
| Company               | The organization name, such as the business that owns the list or the customer's employer.                                                                                                               |         |
| Address 1             | The first line of the street address.                                                                                                                                                                    |         |
| Address 2             | The second line of the street address (apartment, suite, etc.).                                                                                                                                          |         |
| City                  | The city of the mailing address, such as San Francisco.                                                                                                                                                  |         |
| State                 | The state or region code.                                                                                                                                                                                |         |
| Postal Code           | The postal or ZIP code.                                                                                                                                                                                  |         |
| Country               | The full country name of the mailing address, such as United States.                                                                                                                                     |         |
| Phone                 | The phone number in E.164 format or local format.                                                                                                                                                        |         |
| Marketing Permissions | When true, the list has marketing permissions (e.g., GDPR) enabled.                                                                                                                                      | false   |
| Connection            | The Mailchimp connection to use.                                                                                                                                                                         |         |

### Update Member {#updatemember}

Update a specific member in a given list

| Input                 | Comments                                                                                                                                                                                                   | Default         |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| List ID               | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                                                                    |                 |
| SubscriberHash        | The MD5 hash of the lowercase version of the list member's email address (32-character hex string). This endpoint also accepts plain email addresses in place of the hash.                                 |                 |
| Email                 | The email address of the subscriber.                                                                                                                                                                       |                 |
| Language              | The default language for this list's forms (use ISO 639-1 language code).                                                                                                                                  |                 |
| Status                | The subscriber's current status. Possible values: "subscribed", "unsubscribed", "cleaned", "pending", or "transactional".                                                                                  |                 |
| Email Type            | The type of email format the member prefers: 'html' or 'text'.                                                                                                                                             |                 |
| Merge Fields          | Merge fields (audience fields) as key-value pairs where the key is the merge tag. See [Mailchimp's merge fields documentation](https://mailchimp.com/developer/marketing/concepts/audiences/merge-fields). | <code>[]</code> |
| Interests             | Interest categories as key-value pairs where the key is the interest ID and the value is true/false.                                                                                                       | <code>[]</code> |
| VIP                   | When true, marks the subscriber as a VIP member with priority status.                                                                                                                                      | false           |
| Marketing Permissions | The marketing permissions for the subscriber as an array of objects. Each object should contain 'marketing_permission_id' and 'enabled' fields.                                                            |                 |
| Skip Merge Fields     | When true, member data will be accepted without merge field values, even if the merge field is usually required.                                                                                           | false           |
| Connection            | The Mailchimp connection to use.                                                                                                                                                                           |                 |

### Update Webhook {#updatewebhook}

Update an existing webhook for a specific list/audience.

| Input       | Comments                                                                                                                                                     | Default         |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection  | The Mailchimp connection to use.                                                                                                                             |                 |
| List ID     | The unique identifier for the audience list. Find this in the Mailchimp account under Audience > Settings > Audience name and defaults.                      |                 |
| Webhook ID  | The unique identifier for the webhook (10-character alphanumeric string).                                                                                    |                 |
| Webhook URL | The URL where the webhook will send requests, such as the URL of a flow's webhook trigger.                                                                   |                 |
| Events      | Select the events that will trigger the webhook (e.g., subscribe, unsubscribe, profile update).                                                              | <code>[]</code> |
| Sources     | Select the sources that should trigger the webhook. User: changes made by subscribers. Admin: changes made by account admins. API: changes made via the API. | <code>[]</code> |
