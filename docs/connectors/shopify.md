---
title: Shopify Connector
sidebar_label: Shopify
description: Manage customers, products, and orders in Shopify, and react to store events with webhook and polling triggers.
---

![Shopify](./assets/shopify.png#connector-icon)
[Shopify](https://www.shopify.com/) is a multinational e-commerce company. They offer subscription-based software that allows anyone to set up an online store and sell their products.
This component allows managing the products and customers connected to a Shopify account.

## API Documentation

This component was built using the [Shopify GraphQL Admin API Reference](https://shopify.dev/docs/api/admin-graphql/latest).

## Connections

### Access Token {#adminapiaccesstoken}

Authenticate requests to Shopify using an Admin API access token.

An **admin API access token** from an admin-created custom app can be used for testing purposes during integration development.

Admin API access tokens are recommended for testing only. For production integrations, use OAuth 2.0 to allow users to authenticate with their own credentials.

:::warning[New Admin-Created Custom Apps Can No Longer Be Created]
Shopify stopped allowing new admin-created custom apps on **January 1, 2026**; existing ones and their tokens continue to work. To create a new app, use the [Dev Dashboard](https://shopify.dev/docs/apps/build/dev-dashboard/create-apps-using-dev-dashboard) or the [Shopify CLI](https://shopify.dev/docs/apps/build/cli-for-apps) and authenticate with the **OAuth 2.0** connection instead.
:::

#### Prerequisites

- A Shopify store with an existing admin-created custom app (for testing purposes)
- A staff or collaborator account with the **Develop apps** permission

#### Setup Steps

To get the admin API access token from an existing custom app:

1. Log in to the Shopify admin dashboard.
2. Navigate to **Settings** > **Apps** and click **Develop apps**.
3. Click the name of the app.
4. If the page shows an **Install app** button, the app is not installed yet. Set its scopes and install it:
   1. Click **Manage scopes** to open the app in the Dev Dashboard, then click **Create version**.
   2. Under **Scopes**, enter the scopes the integration needs, separated by commas, and click **Release**. Refer to [Shopify's access scopes documentation](https://shopify.dev/docs/api/usage/access-scopes) for the available scopes.
   3. Return to the app in the Shopify admin and click **Install app**. The button is unavailable until the app has scopes.
5. Under **Admin API access token**, click **Reveal token once** and copy the token. If the app's page has tabs, this is on the **API credentials** tab.

The token can be revealed only once, so it may no longer be retrievable. Shopify does not support rotating the token in place: generating a new one means uninstalling and reinstalling the app from the Shopify admin, which keeps the app itself intact but disrupts its requests and webhooks until the new token is entered here.

Shopify pauses API access for an app after 180 days without activity. To restore it, open the app in the [Dev Dashboard](https://dev.shopify.com/dashboard) and click **Reactivate API access**. The existing token then works again.

Shopify's 2026 and 2027 deadlines for IP allowlists and expiring access tokens do not apply to admin-created custom apps. An IP allowlist is still recommended, because this token does not expire. Refer to [Shopify's IP allowlist documentation](https://shopify.dev/docs/apps/build/dev-dashboard/ip-allowlist) to add one.

The token will have a format similar to `shpat_00000000000000000000000000000000`.

Refer to [Shopify's admin-created custom apps documentation](https://shopify.dev/docs/apps/build/authentication-authorization/legacy/admin-custom-apps) for more information.

#### Configure the Connection

Create a connection of type **Access Token** and configure the following fields:

- Enter the **Admin API Access Token** into the connection configuration.
- **Host**: the store handle (e.g., `example-store`). The full `example-store.myshopify.com` domain is also accepted, and any `https://` prefix or trailing path is ignored. Custom domains are not supported. Find the handle in the Shopify admin URL bar (`https://<handle>.myshopify.com/admin`) or under **Settings > Domains**.
- Optionally set the **API Version**. It defaults to the version this component ships with, currently `2026-07`. Refer to [Shopify API versioning](https://shopify.dev/docs/api/usage/versioning) for the versions Shopify currently accepts and how long each remains available.

| Input                  | Comments                                                                                                                                                                                                                                                                                   | Default                           |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------- |
| Admin API Access Token | Reveal it from the app's page in the Shopify admin, under **Settings > Apps > Develop apps**. Requires an existing admin-created custom app. Learn more at [Shopify admin-created custom apps](https://shopify.dev/docs/apps/build/authentication-authorization/legacy/admin-custom-apps). |                                   |
| Host                   | The store handle (e.g., `my-store`). The full `my-store.myshopify.com` domain is also accepted, and any `https://` prefix or trailing path is ignored. Custom domains are not supported. Find the handle in the Shopify admin URL bar or under **Settings > Domains**.                     | YOUR-SHOPIFY-DOMAIN.myshopify.com |
| API Version            | Shopify API version to use. See [Shopify API versioning](https://shopify.dev/docs/api/usage/versioning) for available versions.                                                                                                                                                            | 2026-07                           |

### OAuth 2.0 {#oauth2-dynamic-inputs}

Authenticate requests to Shopify using OAuth 2.0.

:::note[Build-Only Connection Available]
If **Components** > **Shopify** > **Connections** lists a **Build Only** connection, it can be used for development, testing and proofs of concept without creating an OAuth app. It cannot be used in production or by customers, so complete the steps below before deploying.
:::

Shopify uses OAuth 2.0 for app authentication. This connection type simplifies configuration by using a single **Shop Name** input to automatically construct the authorization and token URLs. Use it instead of **OAuth 2.0 (Deprecated)**, which requires each URL to be entered separately.

#### Prerequisites

- A [Shopify Partners account](https://www.shopify.com/partners)
- Access to the [Dev Dashboard](https://dev.shopify.com/dashboard) or [Shopify CLI](https://shopify.dev/docs/apps/build/scaffold-app) for app creation
- A [development store](https://shopify.dev/docs/apps/build/stores/development-stores) for testing

#### Setup Steps

Choose one of the following methods to create a Shopify app.

#### Create App from Dev Dashboard

For backend-focused apps (API utilities, webhook handlers, sync jobs), create an app directly through the Dev Dashboard without scaffolding code.

1. Log in to the [Dev Dashboard](https://dev.shopify.com/dashboard) and open **Apps**.
2. Click **Create app**, then select **Create app manually**.
3. Enter an **App name**.
4. Under **App URL**, enter a valid URL (this is required but can be a placeholder).
5. Clear **Embed app in Shopify admin**, which is selected by default.
6. Under **Allowed redirection URL(s)**, enter:

   `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`

7. Select **Use legacy install flow**. Shopify then grants the scopes entered in this connection's **Scopes** field. If it is left cleared, Shopify ignores that field and grants the scopes configured in the app, so enter the same scopes, separated by commas, under **Scopes** in the app.
8. Click **Create app**.
9. Open the app's **Versions** page and confirm that a version is marked **Active**. If none is, click **Create version**, check the values above, and click **Release**. Later changes to these settings also need a new released version.

Refer to the [Dev Dashboard documentation](https://shopify.dev/docs/apps/build/dev-dashboard) for more details.

#### Create App with Shopify CLI

The Shopify CLI scaffolds a complete app project with best practices built in. This method is suitable for apps that need embedded UI, checkout extensions, or full-stack capabilities.

1. Install the [Shopify CLI](https://shopify.dev/docs/apps/build/cli-for-apps) if not already installed.
2. Navigate to the desired project directory and run:
   ```bash
   shopify app init
   ```
3. When prompted, provide an app name and select a template (the React Router template is recommended for most use cases).
4. Navigate to the new app directory and start the development server:
   ```bash
   cd my-new-app
   shopify app dev
   ```
5. The CLI prompts for login to a developer account, creates the app in the Dev Dashboard, and establishes a connection to a dev store.
6. Once the dev server is running, press `p` to open the preview URL and install the app on the dev store.
7. In `shopify.app.toml`, add the following URL to `redirect_urls` under `[auth]`, and set `use_legacy_install_flow = true` under `[access_scopes]` so that Shopify grants the scopes entered in this connection:

   `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`

8. Run `shopify app deploy` to release the change.

Refer to [Shopify's scaffold app documentation](https://shopify.dev/docs/apps/build/scaffold-app) for detailed instructions.

#### Retrieve App Credentials

Regardless of the creation method, retrieve the OAuth credentials:

1. Open the app in the [Dev Dashboard](https://dev.shopify.com/dashboard).
2. Select **Settings**.
3. Under **Credentials**, copy the **Client ID** and the **Client secret**.

#### Request Access to Customer Data

Actions and triggers that read customers, orders, draft orders, or fulfillments return protected customer data, which Shopify controls separately from scopes.

1. On the app's **Settings** page, find **Protected customer data** under **Access requests**.
2. If it shows **Included by default**, no request is needed. Otherwise, click **Manage** and select the customer data and fields the integration uses, including name, address, email, and phone where needed.

Refer to [Shopify's protected customer data documentation](https://shopify.dev/docs/apps/launch/protected-customer-data) for the requirements, including the review that public apps need.

#### Configure the Connection

Create a connection of type **OAuth 2.0** and configure the following fields:

- **Client ID (API Key)**: Enter the **Client ID** copied from the Shopify app credentials.
- **Client Secret (API Secret)**: Enter the **Client secret** copied from the Shopify app credentials.
- **Shop Name**: Enter the myshopify.com subdomain handle (the part before `.myshopify.com` in the store URL, e.g., `example-store`). Do not paste the `.myshopify.com` suffix, `https://`, a full URL, or a custom domain. Find the handle in the Shopify admin URL bar (`https://<handle>.myshopify.com/admin`) or under **Settings > Domains**.
- **Scopes**: Configure based on the required permissions. Default scopes include:

  ```
  read_customers read_draft_orders read_fulfillments read_inventory
  read_orders read_products read_locations write_customers
  write_draft_orders write_fulfillments write_inventory
  write_orders write_products write_locations
  ```

  Some actions need scopes that are not in the default list. Actions that return payment terms, such as **Create Order** and the draft order actions, need `read_payment_terms`. **List Fulfillment Orders** needs the scope for each type of location that fulfills orders: `read_merchant_managed_fulfillment_orders`, `read_assigned_fulfillment_orders`, or `read_third_party_fulfillment_orders`.

  Refer to [Shopify's access scopes documentation](https://shopify.dev/docs/api/usage/access-scopes) for a complete list of available scopes.

- **API Version** (optional): Specify the Shopify API version to use. Defaults to the version this component ships with, currently `2026-07`. Shopify keeps each version available for at least 12 months, so refer to [Shopify API versioning](https://shopify.dev/docs/api/usage/versioning) for the versions it currently accepts and how long each remains available.

Save the integration to connect and authenticate to Shopify.

#### App Distribution

Shopify vets all apps intended for distribution to multiple merchants through a formal App Store review to ensure quality and security standards. The distribution type (custom or public) is permanent once selected. For apps in a Partner organization, select it from the **Distribution** card on the app's **Overview** page. Apps created in a store's own organization do not have this card and are installed from the **Installs** card instead. Understanding the difference upfront avoids having to rebuild the app later.

Shopify app distribution determines which merchants can install the app and is a permanent, non-reversible choice.

**Custom apps** are installed on a single Shopify store, on multiple stores belonging to the same Plus organization, or on transfer-disabled development stores. They do not appear in the Shopify App Store and cannot be installed by other merchants, which makes them the appropriate choice for single-merchant integrations. New custom apps are created through the Dev Dashboard or the Shopify CLI; the older path of creating one directly in a merchant's Shopify admin was closed on January 1, 2026.

**Public apps** are created through the Shopify Partners program and can be distributed to multiple merchants. Public apps must be submitted for review and listed in the [Shopify App Store](https://apps.shopify.com/) before other merchants can install them.

For information on the App Store review process, refer to [Shopify's app distribution documentation](https://shopify.dev/docs/apps/launch/distribution).

#### Shopify Security Deadlines

Shopify enforces these requirements on the app, not on the connection, so an integration that works today can stop when a date passes. Check each app before the date that applies to it.

| Date              | Applies to                                                        | Requirement                                                                                                                 | If it is not met                                                                                         |
| ----------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| November 20, 2026 | Public apps, and custom apps created after this date              | IP allowlist                                                                                                                | New installs are blocked. For custom apps, this covers stores outside the organization that owns the app |
| January 1, 2027   | All custom apps installed outside the organization that owns them | IP allowlist                                                                                                                | No custom app from that organization can be installed on an outside store                                |
| January 1, 2027   | Public apps                                                       | Expiring access tokens                                                                                                      | The app is removed from the Shopify App Store and new installs are blocked                               |
| January 15, 2027  | Public apps                                                       | IP allowlist                                                                                                                | API access is revoked and the app is uninstalled from every store                                        |
| April 1, 2027     | Public apps                                                       | [Expiring access tokens](https://shopify.dev/changelog/posts/migrate-to-expiring-offline-access-tokens-before-january-2027) | Existing installs stop working: Admin API requests with a non-expiring token fail with a `403`           |

Custom apps created on or after December 1, 2026 must also use expiring access tokens. Refer to [Shopify's security deadlines](https://shopify.dev/docs/apps/build/security#upcoming-security-deadlines) for the current list, which also covers apps that add scripts or theme extensions to a storefront.

To see whether a custom app is installed outside its organization, open the app in the Dev Dashboard, select **Installs**, and compare the stores listed with the organization's own stores under **Stores**.

**Check and add an IP allowlist**

1. Open the app in the [Dev Dashboard](https://dev.shopify.com/dashboard), select **Settings**, and find the **IP allowlist** card. If it shows an assigned policy, open it and confirm that it is set to **Enforced**, not **Not enforced**. If it shows **Create policy**, the app has no allowlist.
2. Click **Create policy**. Under **Network access**, select **Allow some external requests**.
3. Click **Add rule**, select **IP addresses or CIDR ranges**, and enter the outbound IP addresses of every region where the integration runs. The platform's documentation lists them by region. Include the addresses of any other system that uses the same app.
4. Under **Assigned apps**, confirm that the app is listed, or add it with **Add apps**. Click **Test policy** and review the last 30 days of requests. If a request from the integration would be blocked, add its address and test again.
5. At the top of the page, change **Not enforced** to **Enforced** and save. The change can take up to 30 minutes to apply.
6. Run a flow that uses the connection, then open the app's **Logs** and confirm that there are no `403` responses. A `403` after this change usually means an address is missing from the policy.

Refer to [Shopify's IP allowlist documentation](https://shopify.dev/docs/apps/build/dev-dashboard/ip-allowlist) for more details.

**Check and replace non-expiring access tokens**

This connection requests expiring tokens, but a connection authorized before July 15, 2026, or with an older version of this component, can still hold a non-expiring one.

1. Open the app's **Logs** in the Dev Dashboard. Set **Type** to **GraphQL request** and **Token type** to **Offline, non-expiring**. Repeat with **Type** set to **REST request**. A search covers up to seven days, so check the last 30 days in parts.
2. If any requests appear, update the integration to the latest version of this component and reconnect the connection for each store listed. For an **OAuth 2.0 (Deprecated)** connection, first confirm that its **Token URL** ends in `?expiring=1`.
3. Run a flow, then check the logs again. No new requests with a non-expiring token should appear.

Refer to [Shopify's guide to expiring access tokens](https://shopify.dev/docs/apps/build/authentication-authorization/migrate-to-expiring-offline-access-tokens) for more details.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input                      | Comments                                                                                                                                                                                                                                                                                     | Default                                                                                                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shop Name                  | The myshopify.com subdomain handle (the part before `.myshopify.com` in the store URL). Do not paste the `.myshopify.com` suffix, `https://`, a full URL, or a custom domain. Find it in the Shopify admin URL bar (`https://<handle>.myshopify.com/admin`) or under **Settings > Domains**. |                                                                                                                                                                                                                              |
| Scopes                     | Space-separated list of OAuth permission scopes. See [Shopify access scopes](https://shopify.dev/docs/api/usage/access-scopes) for all available scopes.                                                                                                                                     | read_customers read_draft_orders read_fulfillments read_inventory read_orders read_products read_locations write_customers write_draft_orders write_fulfillments write_inventory write_orders write_products write_locations |
| Client ID (API Key)        | The Client ID (also called API Key) from the Shopify app credentials.                                                                                                                                                                                                                        |                                                                                                                                                                                                                              |
| Client Secret (API Secret) | The Client Secret (also called API Secret) from the Shopify app credentials.                                                                                                                                                                                                                 |                                                                                                                                                                                                                              |
| API Version                | Shopify API version to use. See [Shopify API versioning](https://shopify.dev/docs/api/usage/versioning) for available versions.                                                                                                                                                              | 2026-07                                                                                                                                                                                                                      |

### OAuth 2.0 (Deprecated) {#oauth2}

Authenticate requests to Shopify using values obtained from the Developer Console.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input                      | Comments                                                                                                                                                 | Default                                                                                                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authorize URL              | The OAuth 2.0 Authorization URL for Shopify. Replace `YOUR-SHOPIFY-DOMAIN` with the store handle (the part before `.myshopify.com`).                     | https://YOUR-SHOPIFY-DOMAIN.myshopify.com/admin/oauth/authorize                                                                                                                                                              |
| Token URL                  | The OAuth 2.0 Token URL for Shopify. Replace `YOUR-SHOPIFY-DOMAIN` with the store handle (the part before `.myshopify.com`).                             | https://YOUR-SHOPIFY-DOMAIN.myshopify.com/admin/oauth/access_token?expiring=1                                                                                                                                                |
| Scopes                     | Space-separated list of OAuth permission scopes. See [Shopify access scopes](https://shopify.dev/docs/api/usage/access-scopes) for all available scopes. | read_customers read_draft_orders read_fulfillments read_inventory read_orders read_products read_locations write_customers write_draft_orders write_fulfillments write_inventory write_orders write_products write_locations |
| Client ID (API Key)        | The Client ID (also called API Key) from the Shopify app credentials.                                                                                    |                                                                                                                                                                                                                              |
| Client Secret (API Secret) | The Client Secret (also called API Secret) from the Shopify app credentials.                                                                             |                                                                                                                                                                                                                              |
| Host                       | The domain of the Shopify store without https:// (e.g., my-store.myshopify.com).                                                                         | YOUR-SHOPIFY-DOMAIN.myshopify.com                                                                                                                                                                                            |
| API Version                | Shopify API version to use. See [Shopify API versioning](https://shopify.dev/docs/api/usage/versioning) for available versions.                          | 2026-07                                                                                                                                                                                                                      |

## Triggers

### Event Topic Subscription {#eventtopicwebhookgql}

Receive event notifications from Shopify. Automatically creates and manages a webhook subscription for selected event topics when the instance is deployed, and removes the subscription when the instance is deleted.

> **Creates webhook:** This trigger configures a webhook in Shopify when your %WORKFLOW% is enabled.

| Input         | Comments                                                                    | Default         |
| ------------- | --------------------------------------------------------------------------- | --------------- |
| Connection    | The Shopify connection to use.                                              |                 |
| Secret Key    | The Shopify app's client secret, viewable from the Dev Dashboard.           |                 |
| Webhook Topic | The topic for the webhook. This is the event that will trigger the webhook. | <code>[]</code> |

### New and Updated Customers {#customerspollingtrigger}

Retrieves existing and ongoing customer changes from Shopify. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                              | Default |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Shopify connection to use.                                                                                                                                                                                                        |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync reports every record updated on or after this date. |         |

### New and Updated Orders {#orderspollingtrigger}

Retrieves existing and ongoing order changes from Shopify. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                              | Default |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Shopify connection to use.                                                                                                                                                                                                        |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync reports every record updated on or after this date. |         |

### New and Updated Products {#productspollingtrigger}

Retrieves existing and ongoing product changes from Shopify. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                              | Default |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Shopify connection to use.                                                                                                                                                                                                        |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync reports every record updated on or after this date. |         |

### Webhook {#webhook}

Receive and validate webhook requests from Shopify for manually configured webhook subscriptions.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Secret Key | The Shopify app's client secret, viewable from the Dev Dashboard. |         |

## Actions

### Cancel Order {#cancelordergql}

Cancels an existing order.

| Input           | Comments                                                                               | Default |
| --------------- | -------------------------------------------------------------------------------------- | ------- |
| Connection      | The Shopify connection to use.                                                         |         |
| Order ID        | The unique identifier for the order.                                                   |         |
| Reason          | Why the order is canceled. Shopify records this reason on the order.                   |         |
| Refund          | When true, refunds the amount paid by the customer.                                    | false   |
| Restock         | When true, restocks the inventory committed to the order.                              | false   |
| Notify Customer | When true, Shopify notifies the customer of the cancellation.                          | false   |
| Staff Note      | A staff-facing note about the order cancellation. This is not visible to the customer. |         |

### Close Order {#closeordergql}

Closes an existing order.

| Input      | Comments                             | Default |
| ---------- | ------------------------------------ | ------- |
| Connection | The Shopify connection to use.       |         |
| Order ID   | The unique identifier for the order. |         |

### Complete Draft Order {#completedraftordergql}

Marks a draft order as complete.

| Input          | Comments                                   | Default |
| -------------- | ------------------------------------------ | ------- |
| Connection     | The Shopify connection to use.             |         |
| Draft Order ID | The unique identifier for the draft order. |         |

### Connect Inventory Item to Location {#connectinventorylevelgql}

Connects an existing inventory item to a location.

| Input             | Comments                                                    | Default |
| ----------------- | ----------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                              |         |
| Location ID       | The ID of the location that the inventory level belongs to. |         |
| Inventory Item ID | The unique identifier for the inventory item.               |         |

### Count Collections {#countcollectionsgql}

Returns a count of all collections.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Customers {#countcustomersgql}

Returns a count of all customers.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Draft Orders {#countdraftordersgql}

Returns a count of all draft orders. Note: this action currently utilizes an unstable version of the Shopify Admin GraphQL API and is subject to change.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Locations {#countlocationsgql}

Returns a count of all locations.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Orders {#countordersgql}

Returns a count of all orders.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Product Images {#countproductimagesgql}

Returns a count of all product images for the specified product.

| Input      | Comments                               | Default |
| ---------- | -------------------------------------- | ------- |
| Connection | The Shopify connection to use.         |         |
| Product ID | The unique identifier for the product. |         |

### Count Products {#countproducts}

Returns a count of all products.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Count Variants {#countvariantsgql}

Returns a count of all product variants.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Create Account Activation URL {#createaccountactivationurlgql}

Creates an account activation URL for an existing customer.

| Input      | Comments                                | Default |
| ---------- | --------------------------------------- | ------- |
| Connection | The Shopify connection to use.          |         |
| Customer   | The unique identifier for the customer. |         |

### Create Customer {#createcustomer}

Creates a new customer.

| Input             | Comments                                                                                                                             | Default         |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection        | The Shopify connection to use.                                                                                                       |                 |
| First Name        | The customer's given name, shown on the customer record and in customer notifications.                                               |                 |
| Last Name         | The customer's family name, shown on the customer record and in customer notifications.                                              |                 |
| Email             | The email address of the customer.                                                                                                   |                 |
| Address List      | A JSON array of address objects for the customer. Each object should include fields like address1, city, province, country, and zip. |                 |
| Verified Email    | This input has no effect. Shopify does not accept a verified email flag when creating a customer, so the value is not sent.          | false           |
| Values            | This input has no effect. The key-value pairs are not sent to Shopify.                                                               | <code>[]</code> |
| Tags              | Tags to apply to the record. Each list item is one tag.                                                                              | <code>[]</code> |
| Additional Fields | Additional optional fields: includes Phone, Notes, Currency Format, Tax Exempt, and Metafields.                                      |                 |
| Phone             | The phone number of the customer in E.164 format.                                                                                    |                 |
| Notes             | Additional notes about the customer.                                                                                                 |                 |
| Currency Format   | This input has no effect. Shopify does not accept a currency when creating a customer, so the value is not sent.                     |                 |
| Tax Exempt        | When true, the customer is tax exempt.                                                                                               | false           |
| Metafields        | JSON array containing metadata objects.                                                                                              |                 |

### Create Draft Order {#createdraftordergql}

Creates a new draft order.

| Input                | Comments                                                                                                                     | Default         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection           | The Shopify connection to use.                                                                                               |                 |
| Customer             | The unique identifier for the customer.                                                                                      |                 |
| Line Items           | Provide a JSON array containing line item objects.                                                                           |                 |
| Use Customer Address | When true, the draft order uses the customer's default address.                                                              | true            |
| Note                 | An optional note the merchant attaches to the draft order.                                                                   |                 |
| Tax Exempt           | When true, the draft order is tax exempt. When a customer is set, Shopify applies the customer's tax-exempt setting instead. | false           |
| Tags                 | Provide a list of tags for the draft order.                                                                                  | <code>[]</code> |
| Additional Fields    | Additional fields that might not be covered by the standard inputs. This is a JSON object.                                   |                 |

### Create Fulfillment Service {#createfulfillmentservicegql}

Creates a new fulfillment service.

| Input                    | Comments                                                                                     | Default |
| ------------------------ | -------------------------------------------------------------------------------------------- | ------- |
| Connection               | The Shopify connection to use.                                                               |         |
| Fulfillment Service Name | The display name of the fulfillment service, shown to merchants in the Shopify admin.        |         |
| Callback URL             | The URL Shopify sends fulfillment and inventory requests to for this fulfillment service.    |         |
| Inventory Management     | When true, the fulfillment service tracks product inventory and provides updates to Shopify. | false   |
| Tracking Support         | When true, the fulfillment service supports tracking numbers for packages.                   | false   |

### Create Order {#createordergql}

Creates a new order.

| Input      | Comments                                   | Default |
| ---------- | ------------------------------------------ | ------- |
| Connection | The Shopify connection to use.             |         |
| Order Data | JSON data to be sent as the Order payload. |         |

### Create Product {#createproductgql}

Creates a new product.

| Input             | Comments                                                                                                                                                          | Default         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection        | The Shopify connection to use.                                                                                                                                    |                 |
| Title             | The product name shown to customers and in the Shopify admin.                                                                                                     |                 |
| Description HTML  | Provide an HTML string for the description of the product.                                                                                                        |                 |
| Product Type      | A product classification used for filtering, such as T-shirt, Shoes, or Accessories.                                                                              |                 |
| Vendor            | The name of the product's vendor or manufacturer, used to filter and group products.                                                                              |                 |
| Product Status    | Whether the product is ready to sell (Active), still being prepared (Draft), or no longer sold (Archived). Draft and archived products are hidden from customers. |                 |
| Image URL         | The publicly accessible URL of an image to add to the product.                                                                                                    |                 |
| Image Alt Text    | Alternative text for the product image, used for accessibility and SEO.                                                                                           |                 |
| Tags              | Provide a list of tags for the product.                                                                                                                           | <code>[]</code> |
| Additional Fields | Additional fields that might not be covered by the standard inputs. This is a JSON object.                                                                        |                 |

### Create Product Image {#createproductimagegql}

Creates a new image for an existing product.

| Input          | Comments                                                                                    | Default |
| -------------- | ------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Shopify connection to use.                                                              |         |
| Product ID     | The unique identifier for the product.                                                      |         |
| Image URL      | The publicly accessible URL of the image to add to the product.                             |         |
| Image Alt Text | Alternative text displayed when the image cannot be loaded. Used for accessibility and SEO. |         |

### Create Variant {#createvariantgql}

Creates a new variant for the specified product.

| Input      | Comments                                           | Default |
| ---------- | -------------------------------------------------- | ------- |
| Connection | The Shopify connection to use.                     |         |
| Product ID | The unique identifier for the product.             |         |
| Variant    | Provide a JSON object containing the variant data. |         |

### Create Webhook {#createwebhook}

Creates a webhook for the specified topic.

| Input          | Comments                                                                                                                              | Default |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Shopify connection to use.                                                                                                        |         |
| Webhook Topic  | The event topic for the webhook. See [Shopify webhook topics](https://shopify.dev/docs/api/webhooks/latest) for all available topics. |         |
| Post URL       | The URL where the newly created webhook will post to. Used to configure the Shopify trigger.                                          |         |
| Webhook Format | Specifies whether the webhook payload is delivered as JSON or XML.                                                                    | json    |

### Delete Collection {#deletecollectiongql}

Deletes a collection by ID.

| Input         | Comments                                  | Default |
| ------------- | ----------------------------------------- | ------- |
| Connection    | The Shopify connection to use.            |         |
| Collection ID | The unique identifier for the collection. |         |

### Delete Customer {#deletecustomergql}

Deletes an existing customer.

| Input      | Comments                                | Default |
| ---------- | --------------------------------------- | ------- |
| Connection | The Shopify connection to use.          |         |
| Customer   | The unique identifier for the customer. |         |

### Delete Draft Order {#deletedraftordergql}

Deletes an existing draft order.

| Input          | Comments                                   | Default |
| -------------- | ------------------------------------------ | ------- |
| Connection     | The Shopify connection to use.             |         |
| Draft Order ID | The unique identifier for the draft order. |         |

### Delete Fulfillment Service {#deletefulfillmentservicegql}

Deletes an existing fulfillment service.

| Input                  | Comments                                           | Default |
| ---------------------- | -------------------------------------------------- | ------- |
| Connection             | The Shopify connection to use.                     |         |
| Fulfillment Service ID | The unique identifier for the fulfillment service. |         |

### Delete Instance Webhooks {#deleteinstancewebhooks}

Deletes all webhooks related to the current instance.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Delete Inventory Levels {#deleteinventorylevelsgql}

Deletes an inventory level.

| Input              | Comments                                       | Default |
| ------------------ | ---------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                 |         |
| Inventory Level ID | The unique identifier for the inventory level. |         |

### Delete Metafield {#deletemetafieldgql}

Deletes a resource metafield. Note: This action currently utilizes an unstable version of the Shopify Admin GraphQL API and is subject to change.

| Input      | Comments                                                                                                           | Default |
| ---------- | ------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection | The Shopify connection to use.                                                                                     |         |
| Key        | The identifier of the metafield within its namespace. 2–64 characters: letters, numbers, hyphens, and underscores. |         |
| Owner ID   | The global ID of the resource that owns the metafield, such as a product, customer, or order.                      |         |
| Namespace  | The container that groups related metafields, used with Key to identify the metafield to delete.                   |         |

### Delete Order {#deleteordergql}

Deletes an existing order by ID.

| Input      | Comments                             | Default |
| ---------- | ------------------------------------ | ------- |
| Connection | The Shopify connection to use.       |         |
| Order ID   | The unique identifier for the order. |         |

### Delete Product {#deleteproductgql}

Deletes an existing product.

| Input      | Comments                               | Default |
| ---------- | -------------------------------------- | ------- |
| Connection | The Shopify connection to use.         |         |
| Product ID | The unique identifier for the product. |         |

### Delete Product Image {#deleteproductimagegql}

Deletes a product image.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Shopify connection to use.               |         |
| Product ID | The unique identifier for the product.       |         |
| Image ID   | The unique identifier for the product image. |         |

### Delete Variant {#deletevariantgql}

Deletes an existing variant by ID.

| Input      | Comments                                       | Default |
| ---------- | ---------------------------------------------- | ------- |
| Connection | The Shopify connection to use.                 |         |
| Product ID | The unique identifier for the product.         |         |
| Variant ID | The unique identifier for the product variant. |         |

### Delete Webhook {#deletewebhook}

Deletes a webhook by ID.

| Input      | Comments                               | Default |
| ---------- | -------------------------------------- | ------- |
| Connection | The Shopify connection to use.         |         |
| Webhook ID | The unique identifier for the webhook. |         |

### Get Collection {#getcollectiongql}

Retrieves a collection by ID.

| Input         | Comments                                  | Default |
| ------------- | ----------------------------------------- | ------- |
| Connection    | The Shopify connection to use.            |         |
| Collection ID | The unique identifier for the collection. |         |

### Get Customer {#getcustomer}

Retrieves a customer by ID.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |
| Customer   | The unique ID of the customer. |         |

### Get Draft Order {#getdraftordergql}

Retrieves a draft order by ID.

| Input          | Comments                                   | Default |
| -------------- | ------------------------------------------ | ------- |
| Connection     | The Shopify connection to use.             |         |
| Draft Order ID | The unique identifier for the draft order. |         |

### Get Fulfillment {#getfulfillmentgql}

Retrieves a fulfillment by ID.

| Input          | Comments                                   | Default |
| -------------- | ------------------------------------------ | ------- |
| Connection     | The Shopify connection to use.             |         |
| Fulfillment ID | The unique identifier for the fulfillment. |         |

### Get Fulfillment Order {#getfulfillmentorder}

Retrieves a specific fulfillment order by ID.

| Input                | Comments                                         | Default |
| -------------------- | ------------------------------------------------ | ------- |
| Connection           | The Shopify connection to use.                   |         |
| Fulfillment Order ID | The unique identifier for the fulfillment order. |         |

### Get Fulfillment Service {#getfulfillmentservicegql}

Retrieves a fulfillment service by ID.

| Input                  | Comments                                           | Default |
| ---------------------- | -------------------------------------------------- | ------- |
| Connection             | The Shopify connection to use.                     |         |
| Fulfillment Service ID | The unique identifier for the fulfillment service. |         |

### Get Inventory Item {#getinventoryitemsgql}

Retrieves an inventory item by ID.

| Input             | Comments                                      | Default |
| ----------------- | --------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                |         |
| Inventory Item ID | The unique identifier for the inventory item. |         |

### Get Inventory Levels {#getinventorylevelsgql}

Retrieves an inventory level by ID.

| Input              | Comments                                       | Default |
| ------------------ | ---------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                 |         |
| Inventory Level ID | The unique identifier for the inventory level. |         |

### Get Location {#getlocationsgql}

Retrieves a location by ID.

| Input       | Comments                                | Default |
| ----------- | --------------------------------------- | ------- |
| Connection  | The Shopify connection to use.          |         |
| Location ID | The unique identifier for the location. |         |

### Get Order {#getordergql}

Retrieves an order by ID.

| Input      | Comments                             | Default |
| ---------- | ------------------------------------ | ------- |
| Connection | The Shopify connection to use.       |         |
| Order ID   | The unique identifier for the order. |         |

### Get Order (Deprecated) {#getorder}

Retrieves the information and metadata about an order. This version of the action is being deprecated. Please replace this action with Get Order.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |
| Order ID   | The unique ID of the order.    |         |

### Get Product {#getproduct}

Retrieves a product by ID.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |
| Product ID | The unique ID of the product.  |         |

### Get Product Image {#getproductimagegql}

Retrieves a product image by ID.

| Input      | Comments                                                                                                          | Default |
| ---------- | ----------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Shopify connection to use.                                                                                    |         |
| Product ID | The unique identifier for the product.                                                                            |         |
| Image ID   | Provide a unique ID of a product image, as its ID number or its Shopify GID (gid://shopify/MediaImage/916933471). |         |

### Get Shop Configuration {#getshopconfig}

Retrieves the shop configuration.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### Get Variant {#getvariantgql}

Retrieves a product variant by ID.

| Input      | Comments                                       | Default |
| ---------- | ---------------------------------------------- | ------- |
| Connection | The Shopify connection to use.                 |         |
| Variant ID | The unique identifier for the product variant. |         |

### List Collections {#listcollectionsgql}

Lists all collections.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Currencies {#listcurrenciesgql}

Lists all enabled currencies.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Customers {#listcustomers}

Lists all customers.

| Input             | Comments                                                                                                                                                    | Default |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                                                                                                                              |         |
| Fetch All         | When true, automatically fetches all pages of results instead of a single page. The API returns up to 250 records per page, and the Limit input is ignored. | false   |
| Pagination        | Cursor and page-size controls for paging through results.                                                                                                   |         |
| Limit             | The maximum number of results to return per page. Maximum: 250.                                                                                             |         |
| Page Offset Token | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                                                       |         |

### List Draft Orders {#listdraftorders}

Lists all draft orders.

| Input             | Comments                                                                                                                                                    | Default |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                                                                                                                              |         |
| Fetch All         | When true, automatically fetches all pages of results instead of a single page. The API returns up to 250 records per page, and the Limit input is ignored. | false   |
| Pagination        | Cursor and page-size controls for paging through results.                                                                                                   |         |
| Limit             | The maximum number of results to return per page. Maximum: 250.                                                                                             |         |
| Page Offset Token | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                                                       |         |

### List Fulfillment Orders {#listfulfillmentorders}

Lists all fulfillment orders for a specific order.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |
| Order ID   | The unique ID of the order.    |         |

### List Fulfillments {#listfulfillments}

Lists all fulfillments for a specified order.

| Input             | Comments                                                                                                                            | Default |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                                                                                                      |         |
| Order ID          | The unique ID of the order.                                                                                                         |         |
| Fetch All         | This input has no effect. Shopify returns every fulfillment of an order in a single response.                                       | false   |
| Pagination        | This input has no effect. Every fulfillment of an order is returned in a single response, so Limit and the page cursor are ignored. |         |
| Limit             | The maximum number of results to return per page. Maximum: 250.                                                                     |         |
| Page Offset Token | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                               |         |

### List Fulfillment Services {#listfulfillmentservicesgql}

Lists all fulfillment services.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |

### List Inventory Items {#listinventoryitemsgql}

Lists all inventory items.

| Input              | Comments                                                                                                                                       | Default |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                                                 |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max.                        | false   |
| Query              | The query to filter the inventory items. From API version 2026-10, filtering by a metafield that is not set up for filtering returns an error. |         |
| Pagination         | Cursor and page-size controls for paging through results.                                                                                      |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                                                |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                                          |         |

### List Inventory Levels at Location {#listinventorylevelsgql}

Lists all inventory levels at a specified location.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Location ID        | The ID of the location that the inventory level belongs to.                                                             |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Locations {#listlocationsgql}

Lists all locations.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Metafields {#listmetafieldsgql}

Lists resource metafields. Note: This action currently utilizes an unstable version of the Shopify Admin GraphQL API and is subject to change.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Resource           | The global ID of the resource whose metafields are listed, such as a product, customer, or order.                       |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Orders {#listordersgql}

Lists all orders.

| Input              | Comments                                                                                                                              | Default |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                                        |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max.               | false   |
| Query              | The query to filter the orders. From API version 2026-10, filtering by a metafield that is not set up for filtering returns an error. |         |
| Pagination         | Cursor and page-size controls for paging through results.                                                                             |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                                       |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                                 |         |

### List Product Images {#listproductimages}

Lists all product images for the specified product.

| Input      | Comments                       | Default |
| ---------- | ------------------------------ | ------- |
| Connection | The Shopify connection to use. |         |
| Product ID | The unique ID of the product.  |         |

### List Products {#listproducts}

Lists all products.

| Input             | Comments                                                                                                                                                    | Default |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                                                                                                                              |         |
| Fetch All         | When true, automatically fetches all pages of results instead of a single page. The API returns up to 250 records per page, and the Limit input is ignored. | false   |
| Pagination        | Cursor and page-size controls for paging through results.                                                                                                   |         |
| Limit             | The maximum number of results to return per page. Maximum: 250.                                                                                             |         |
| Page Offset Token | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                                                       |         |

### List Variants {#listvariantsgql}

Lists all variants for the specified product.

| Input              | Comments                                                                                                                | Default |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Shopify connection to use.                                                                                          |         |
| Product ID         | The unique identifier for the product.                                                                                  |         |
| Fetch All          | When true, automatically fetches all pages of results using pagination. The API is limited to 250 records per page max. | false   |
| Pagination         | Cursor and page-size controls for paging through results.                                                               |         |
| Limit              | The maximum number of results to return per page. Defaults to 50 when left blank. Maximum: 250.                         |         |
| Page Offset Cursor | Cursor for pagination. Use the value from the previous response to retrieve the next page of results.                   |         |

### List Webhooks {#listwebhooks}

Lists all webhooks or webhooks for the current instance.

| Input                       | Comments                                                           | Default |
| --------------------------- | ------------------------------------------------------------------ | ------- |
| Connection                  | The Shopify connection to use.                                     |         |
| Show Only Instance Webhooks | When true, only webhooks that point to this instance are returned. | true    |

### Raw Request {#graphqlrawrequest}

Sends a raw GraphQL request to Shopify.

| Input             | Comments                                                                                                                                 | Default         |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection        | The Shopify connection to use.                                                                                                           |                 |
| API Version       | Shopify versions its API. See [Shopify API release notes](https://shopify.dev/changelog/release-notes) for a list of available versions. | 2026-07         |
| Query or Mutation | GraphQL query or mutation. See Shopify's GraphQL API documentation for examples. Ex: { shop { name } }                                   |                 |
| Variables         | Variables to pass to the query or mutation.                                                                                              | <code>[]</code> |
| Variables Object  | Variables to pass to the query or mutation.                                                                                              |                 |

### Raw Request (Deprecated) {#rawrequest}

Sends a raw HTTP request to Shopify. This version of the action uses REST and is being deprecated. Please replace this action with the Raw Request utilizing GraphQL.

| Input                   | Comments                                                                                                                                                                                                                                                                                         | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The Shopify connection to use.                                                                                                                                                                                                                                                                   |                 |
| API Version             | Shopify versions its API. See [Shopify API release notes](https://shopify.dev/changelog/release-notes) for a list of available versions.                                                                                                                                                         | 2026-07         |
| URL                     | Input the path only (/users/current.json). The base URL is already included (https://YOUR-DOMAIN.myshopify.com/admin/api/API-VERSION). For example, to connect to https://YOUR-DOMAIN.myshopify.com/admin/api/API-VERSION/users/current.json, only /users/current.json is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                                                          |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                                                        |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                                             | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                                                 | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                                                           | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                                              | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                                                      | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                                                         | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                                              |                 |
| Debug Request           | Enabling this flag will log out the current request.                                                                                                                                                                                                                                             | false           |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                                              | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                                                 | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                                              | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                                                    | false           |
| Return Headers          | When true, response headers will be included in the output object.                                                                                                                                                                                                                               | false           |

### Set Metafield {#setmetafieldgql}

Sets a resource metafield. Note: This action currently utilizes an unstable version of the Shopify Admin GraphQL API and is subject to change.

| Input      | Comments                                                                                                                                      | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Shopify connection to use.                                                                                                                |         |
| Key        | The identifier of the metafield within its namespace. 2–64 characters: letters, numbers, hyphens, and underscores.                            |         |
| Value      | The data stored in the metafield, formatted to match the metafield type.                                                                      |         |
| Owner ID   | The global ID of the resource that owns the metafield, such as a product, customer, or order.                                                 |         |
| Type       | Provide a type for the metafield. Required when there is no corresponding definition for the given namespace, key, and owner resource type.   |         |
| Namespace  | The container that groups related metafields, used with Key to identify the metafield. When omitted, Shopify uses the app-reserved namespace. |         |

### Update Customer {#updatecustomergql}

Updates an existing customer by ID.

| Input                      | Comments                                                                                                                                                      | Default         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection                 | The Shopify connection to use.                                                                                                                                |                 |
| Customer                   | The unique identifier for the customer.                                                                                                                       |                 |
| Name & Contact Information | First and last name, email, and phone.                                                                                                                        |                 |
| First Name                 | The customer's given name, shown on the customer record and in customer notifications.                                                                        |                 |
| Last Name                  | The customer's family name, shown on the customer record and in customer notifications.                                                                       |                 |
| Email                      | The email address of the customer.                                                                                                                            |                 |
| Phone                      | The customer's phone number in E.164 format, such as +16135551111.                                                                                            |                 |
| Address List               | Provide a JSON array containing address objects.                                                                                                              |                 |
| Notes                      | An internal note about the customer, visible to staff in the Shopify admin.                                                                                   |                 |
| Tags                       | Tags to apply to the customer. Each list item is one tag. Leave blank to keep the current tags; to remove every tag, set `{"tags": []}` in Additional Fields. | <code>[]</code> |
| Tax Exempt                 | When true, the customer is exempt from paying taxes.                                                                                                          |                 |
| Metafields                 | Provide a JSON array containing metadata objects.                                                                                                             |                 |
| Additional Fields          | Additional fields that might not be covered by the standard inputs. This is a JSON object.                                                                    |                 |

### Update Fulfillment Service {#updatefulfillmentservicegql}

Updates an existing fulfillment service.

| Input                    | Comments                                                                                     | Default |
| ------------------------ | -------------------------------------------------------------------------------------------- | ------- |
| Connection               | The Shopify connection to use.                                                               |         |
| Fulfillment Service ID   | The unique identifier for the fulfillment service.                                           |         |
| Fulfillment Service Name | The display name of the fulfillment service, shown to merchants in the Shopify admin.        |         |
| Callback URL             | The URL Shopify sends fulfillment and inventory requests to for this fulfillment service.    |         |
| Inventory Management     | When true, the fulfillment service tracks product inventory and provides updates to Shopify. |         |
| Tracking Support         | When true, the fulfillment service supports tracking numbers for packages.                   |         |

### Update Inventory Item {#updateinventoryitemsgql}

Updates an existing inventory item.

| Input             | Comments                                                                                              | Default |
| ----------------- | ----------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The Shopify connection to use.                                                                        |         |
| Inventory Item ID | The unique identifier for the inventory item.                                                         |         |
| SKU               | The SKU (stock keeping unit) of the inventory item.                                                   |         |
| Cost              | Unit cost associated with the inventory item, the currency is the shop's default currency.            |         |
| Tracked           | When true, Shopify tracks inventory quantities for the item. Leave blank to keep the current setting. |         |

### Update Product {#updateproductgql}

Updates an existing product by ID.

| Input             | Comments                                                                                                                                                          | Default         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection        | The Shopify connection to use.                                                                                                                                    |                 |
| Product ID        | The unique identifier for the product.                                                                                                                            |                 |
| Title             | The product name shown to customers and in the Shopify admin.                                                                                                     |                 |
| Description HTML  | Provide an HTML string for the description of the product.                                                                                                        |                 |
| Product Type      | A product classification used for filtering, such as T-shirt, Shoes, or Accessories.                                                                              |                 |
| Vendor            | The name of the product's vendor or manufacturer, used to filter and group products.                                                                              |                 |
| Product Status    | Whether the product is ready to sell (Active), still being prepared (Draft), or no longer sold (Archived). Draft and archived products are hidden from customers. |                 |
| Image URL         | The publicly accessible URL of an image to add to the product.                                                                                                    |                 |
| Image Alt Text    | Alternative text for the product image, used for accessibility and SEO.                                                                                           |                 |
| Tags              | Tags to apply to the record. Each list item is one tag.                                                                                                           | <code>[]</code> |
| Additional Fields | Additional fields that might not be covered by the standard inputs. This is a JSON object.                                                                        |                 |

### Update Variant {#updatevariantgql}

Updates an existing product variant by ID.

| Input          | Comments                                                     | Default |
| -------------- | ------------------------------------------------------------ | ------- |
| Connection     | The Shopify connection to use.                               |         |
| Product ID     | The unique identifier for the product.                       |         |
| Update Variant | Provide a JSON object containing the variant data to update. |         |
