---
title: Microsoft Dynamics 365 Business Central Connector
sidebar_label: Microsoft Dynamics 365 Business Central
description: Manage Sales Orders, Customers, Invoices, Vendors, and Shipments in Microsoft Dynamics 365 Business Central, and react to record changes with webhook and polling triggers.
---

![Microsoft Dynamics 365 Business Central](./assets/ms-business-central.png#connector-icon)
[Microsoft Dynamics 365 Business Central](https://www.microsoft.com/en-us/dynamics-365/products/business-central) is a comprehensive enterprise resource planning (ERP) solution with capabilities including finance, manufacturing, customer relationship management (CRM), supply chains, analytics, and e-commerce.

This component manages Sales Orders, Customers, Invoices, Vendors, and Shipments in Microsoft Dynamics 365 Business Central.

## API Documentation

This component was built using the [Microsoft Dynamics v2.0 REST API](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/).

## Connections

### OAuth 2.0 Authorization Code {#businesscentraloauth2}

Authenticate using OAuth 2.0 Authorization Code

The OAuth 2.0 Authorization Code flow allows users to grant permission for integrations to interact with Business Central on their behalf. For more information, refer to the [Microsoft Business Central OAuth Documentation](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/authenticate-web-services-using-oauth).

#### Prerequisites

- A Microsoft Azure account with administrator access
- Access to the Azure Portal

#### Register an Application in Azure

1. Log in to [Azure Portal](https://portal.azure.com/)
2. Select **App registrations**
3. Click **+ New registration**
   - **Supported account types** should be **Multi-tenant** for customers authenticating with their own Business Central instance, or **Single-tenant** for authenticating with a specific Business Central instance
   - Under **Redirect URI** enter `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
   - Click **Register**

#### Configure API Permissions

1. Under **API permissions** click **+ Add a permission**
2. Select **Business Central**
3. Check the following permissions:
   - `user_impersonation`
   - `offline_access`
   - `Financials.ReadWrite.All`
4. Click **Add permissions**

#### Create a Client Secret

1. Under **Certificates & secrets** click **+ New client secret**
2. Provide a description and expiration date
3. Take note of the **Value** (not the Secret ID) of the client secret

#### Retrieve the Client ID

1. Return to the **Overview** page
2. Take note of the **Application (client) ID**

#### Configure the Connection

Create a connection of type **OAuth 2.0 Authorization Code** and enter:

- **Web API URL**: The Business Central API URL in the format `https://api.businesscentral.dynamics.com/v2.0/<TENANT_DOMAIN>/<ENVIRONMENT>`
- **Scopes**: Use `https://api.businesscentral.dynamics.com/.default offline_access`
- **Client ID**: The Application (client) ID from the Azure app registration
- **Client Secret**: The secret value created above

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                                                                                               | Default                                                          |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Web API URL   | The Microsoft Business Central Web API URL, made of the tenant domain and the environment name. See [Endpoints for the APIs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/endpoints-apis-for-dynamics). |                                                                  |
| Scopes        | A space-delimited set of one or more scopes to get the user's permission to access.                                                                                                                                                                    | https://api.businesscentral.dynamics.com/.default offline_access |
| Client ID     | The Client ID from the Azure AD application registration. Found in Azure Portal > App registrations > Overview.                                                                                                                                        |                                                                  |
| Client Secret | The Client Secret from the Azure AD application registration. Found in Azure Portal > App registrations > Certificates & secrets.                                                                                                                      |                                                                  |

### OAuth 2.0 Client Credentials {#businesscentralclientcredentials}

Authenticate using OAuth 2.0 Client Credentials

The OAuth 2.0 Client Credentials flow allows applications to send requests to Business Central without user interaction. This requires creating an **Application User** in Business Central. For more information, refer to the [Microsoft Business Central OAuth Documentation](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/webservices/authenticate-web-services-using-oauth).

Setting up a client credentials connection is a two-step process:

1. Create an app in Azure
2. Create an Application User in Business Central

#### Prerequisites

- A Microsoft Azure account with administrator access
- Access to the Power Platform admin center

#### Create an App in Microsoft Azure

1. Log in to [Azure Portal](https://portal.azure.com/)
2. Select **App registrations**
3. Click **+ New registration**
   - **Supported account types** can be **Single tenant**
   - No **Redirect URI** is necessary
   - Click **Register**

#### Configure API Permissions

1. Under **API permissions** click **+ Add a permission**
2. Select **Business Central**
3. Check the following permissions:
   - `user_impersonation`
   - `offline_access`
   - `Financials.ReadWrite.All`
4. Click **Add permissions**
5. Click **Grant admin consent for (organization name)**

#### Create a Client Secret

1. Under **Certificates & secrets** click **+ New client secret**
2. Provide a description and expiration date
3. Take note of the **Value** (not the Secret ID) of the client secret

#### Retrieve the Client ID and Token Endpoint

1. Return to the **Overview** page and take note of the **Application (client) ID**
2. Click **Endpoints** and take note of the **OAuth 2.0 token endpoint (v2)**

#### Add the App as an Application User in Business Central

1. Log in to [Power Platform admin center](https://admin.powerplatform.microsoft.com/)
2. Select **Environments** and choose the Business Central environment
3. Select **S2S Apps**
4. Click **+ New app user**
   - Click **+ Add an app**
   - Choose the app created in Azure Portal (search by client ID)
   - Select the Business Central tenant as the **Business unit**
   - Under **Security Roles** select **System Administrator**
   - Click **Create**

#### Configure the Connection

Create a connection of type **OAuth 2.0 Client Credentials** and enter:

- **Web API URL**: The Business Central API URL in the format `https://api.businesscentral.dynamics.com/v2.0/<TENANT_DOMAIN>/<ENVIRONMENT>`
- **Token URL**: The OAuth 2.0 token endpoint (v2) from Azure
- **Scopes**: Use `https://api.businesscentral.dynamics.com/.default`
- **Client ID**: The Application (client) ID from the Azure app registration
- **Client Secret Value**: The secret value created above

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input               | Comments                                                                                                                                                                                                                                               | Default                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| Web API URL         | The Microsoft Business Central Web API URL, made of the tenant domain and the environment name. See [Endpoints for the APIs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/endpoints-apis-for-dynamics). |                                                   |
| Token URL           | The OAuth 2.0 Token URL. Found in Azure Portal > App registrations > Endpoints.                                                                                                                                                                        |                                                   |
| Scopes              | The Business Central API URL with '/.default' appended.                                                                                                                                                                                                | https://api.businesscentral.dynamics.com/.default |
| Client ID           | The Client ID generated when an app is registered in Azure Portal. Found in App registrations > Overview.                                                                                                                                              |                                                   |
| Client Secret Value | The Client Secret value from Azure Portal. Found in App registrations > Certificates & secrets.                                                                                                                                                        |                                                   |

## Triggers

### Managed Subscription Events {#webhook}

Automatically registers and manages webhook subscriptions for resource changes in Business Central. Supports scheduled renewal to keep the subscription active.

> **Creates webhook:** This trigger configures a webhook in Microsoft Dynamics 365 Business Central when your %WORKFLOW% is enabled.

| Input      | Comments                                          | Default |
| ---------- | ------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use. |         |
| Resource   | Resource to subscribe to.                         |         |

### Manual Webhook {#webhookreceiver}

Receive and validate webhook requests from Business Central for manually configured webhooks.

### New and Updated Records {#pollchangestrigger}

Retrieves existing and ongoing records of a Microsoft Dynamics 365 Business Central entity. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                 | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection           | The Microsoft Business Central connection to use.                                                                                                                                                                                                                        |         |
| Company ID           | The unique identifier of the Business Central company to work in.                                                                                                                                                                                                        |         |
| Resource Type        | The Business Central entity to poll for changes.                                                                                                                                                                                                                         |         |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the visibility filter. |         |
| Additional Filter    | Optional OData filter to combine (AND) with the modification-time filter applied by the trigger.                                                                                                                                                                         |         |
| Show Updated Records | When true, records modified after the last poll are included in the trigger output.                                                                                                                                                                                      | true    |

## Actions

### Create Attachment {#createattachment}

Create a new attachment.

| Input       | Comments                                                           | Default |
| ----------- | ------------------------------------------------------------------ | ------- |
| Connection  | The Microsoft Business Central connection to use.                  |         |
| Company ID  | The unique identifier of the Business Central company to work in.  |         |
| Parent ID   | The ID of the parent object that the attachment is associated with |         |
| File Name   | The name of the file                                               |         |
| Parent Type | The type of the parent object                                      |         |

### Create Customer {#createcustomer}

Creates a customer object in Microsoft Business Central.

| Input                   | Comments                                                                                                     | Default |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| Connection              | The Microsoft Business Central connection to use.                                                            |         |
| Company ID              | The ID of the company to create the customer in.                                                             |         |
| Display Name            | Specifies the customer's name.                                                                               |         |
| Customer Type           | Specifies the type of customer.                                                                              |         |
| Address Line 1          | Specifies the first line of the customer's address.                                                          |         |
| Address Line 2          | Specifies the second line of the customer's address.                                                         |         |
| City                    | Specifies the city of the customer's address.                                                                |         |
| State                   | Specifies the state of the customer's address.                                                               |         |
| Country                 | Specifies the country of the customer's address.                                                             |         |
| Postal Code             | Specifies the postal code of the customer's address.                                                         |         |
| Phone Number            | Specifies the customer's phone number.                                                                       |         |
| Email                   | Specifies the customer's email address.                                                                      |         |
| Website                 | Specifies the customer's website.                                                                            |         |
| Tax Liable              | When true, the customer is liable for sales tax.                                                             | false   |
| Tax Area Id             | Specifies which tax area the customer belongs to.                                                            |         |
| Tax Registration Number | Specifies the customer's tax registration number.                                                            |         |
| Currency Id             | Specifies the currency used by the customer.                                                                 |         |
| Currency Code           | Specifies the currency code used by the customer.                                                            |         |
| Payment Terms Id        | Specifies the payment terms used by the customer.                                                            |         |
| Shipment Method Id      | Specifies the shipment method used by the customer.                                                          |         |
| Payment Method Id       | Specifies the payment method used by the customer.                                                           |         |
| Actions Blocked         | Specifies which transactions with the customer cannot be posted. It can be empty, 'Ship', 'Invoice' or 'All' |         |

### Create Event Subscription {#createeventsubscription}

Create an Event subscription for Microsoft Business Central.

| Input            | Comments                                              | Default |
| ---------------- | ----------------------------------------------------- | ------- |
| Connection       | The Microsoft Business Central connection to use.     |         |
| Notification URL | URL to send events of this Subscription to.           |         |
| Resource         | Resource to subscribe to.                             |         |
| Allow Duplicates | When true, allows more than one webhook per endpoint. | false   |

### Create Item {#createitem}

Creates a new item object in the Business Central organization.

| Input        | Comments                                                          | Default |
| ------------ | ----------------------------------------------------------------- | ------- |
| Connection   | The Microsoft Business Central connection to use.                 |         |
| Company ID   | The unique identifier of the Business Central company to work in. |         |
| Number       | The number of the item.                                           |         |
| Display Name | The display name of the item.                                     |         |

### Create Purchase Invoice {#createpurchaseinvoice}

Creates a purchase invoice object in Microsoft Business Central.

| Input                   | Comments                                                        | Default |
| ----------------------- | --------------------------------------------------------------- | ------- |
| Connection              | The Microsoft Business Central connection to use.               |         |
| Company ID              | The ID of the company to create the purchase invoice in.        |         |
| Vendor Number           | Specifies the vendor's number.                                  |         |
| Vendor ID               | The unique identifier of the vendor for this invoice.           |         |
| Invoice Dates           | Invoice, posting, and due dates.                                |         |
| Invoice Date            | The date of the invoice, in YYYY-MM-DD format.                  |         |
| Posting Date            | The date the invoice posts to the ledger, in YYYY-MM-DD format. |         |
| Due Date                | The date payment of the invoice is due, in YYYY-MM-DD format.   |         |
| Vendor Invoice Number   | The vendor's invoice number.                                    |         |
| Pay To Vendor ID        | The unique identifier of the vendor to pay to.                  |         |
| Pay To Vendor Number    | Specifies the number of the vendor to pay to.                   |         |
| Ship To Name            | The name for the ship-to address.                               |         |
| Ship To Contact         | The contact name for the ship-to address.                       |         |
| Buy From Address        | Buy-from street, city, state, postal code, and country.         |         |
| Buy From Address Line 1 | The first line of the buy-from address.                         |         |
| Buy From Address Line 2 | The second line of the buy-from address.                        |         |
| Buy From City           | The city of the buy-from address.                               |         |
| Buy From State          | The state of the buy-from address.                              |         |
| Buy From Post Code      | The postal code of the buy-from address.                        |         |
| Buy From Country        | The country of the buy-from address.                            |         |
| Currency ID             | The unique identifier of the currency.                          |         |
| Currency Code           | The currency code.                                              |         |
| Prices Include Tax      | When true, the prices on the invoice include tax.               | false   |
| Discount Amount         | The discount amount for the invoice.                            |         |

### Create Purchase Order {#createpurchaseorder}

Creates a purchase order object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Vendor Number          | Specifies vendor's number.                                                                                                                               |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Ship To Name           | The name on the purchase order's ship-to address.                                                                                                        |         |
| Currency Code          | The currency code for the purchase order amounts, such as USD.                                                                                           |         |
| Order Date             | The date of the purchase order, in YYYY-MM-DD format.                                                                                                    |         |
| Pay To Vendor ID       | The unique ID of the vendor to pay to.                                                                                                                   |         |
| Pay To Vendor Number   | Specifies the number of the vendor to pay to.                                                                                                            |         |
| Purchaser              | The purchaser in the purchase order.                                                                                                                     |         |
| Discount Amount        | The discount amount.                                                                                                                                     |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Create Purchase Order Line {#createpurchaseorderline}

Creates a purchase order line object in the Business Central organization.

| Input                 | Comments                                                                                                                                                 | Default |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection            | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID            | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Document ID           | The unique identifier of the purchase order the line belongs to.                                                                                         |         |
| Item ID               | The ID of the item in the purchase order line.                                                                                                           |         |
| Account ID            | The id of the account that the purchase order line is related to.                                                                                        |         |
| Line Type             | The type of the purchase order line.                                                                                                                     |         |
| Line Object Number    | The number of the object (account or item) of the purchase order line.                                                                                   |         |
| Description           | Specifies the description of the purchase order line.                                                                                                    |         |
| Quantity              | The quantity of the item in the purchase order line.                                                                                                     |         |
| Direct Unit Cost      | The direct cost per unit.                                                                                                                                |         |
| Additional Properties | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Create Sales Invoice {#createsalesinvoice}

Creates a sales invoice object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Customer ID            | The unique identifier of the customer.                                                                                                                   |         |
| Customer Number        | The customer number for the sales invoice.                                                                                                               |         |
| Bill To Customer ID    | The unique identifier of the customer billed for the invoice.                                                                                            |         |
| Ship To Name           | The name of the ship to customer.                                                                                                                        |         |
| Sell To Address Line 1 | The first line of the sell to address.                                                                                                                   |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Currency Code          | The currency code for the sales invoice.                                                                                                                 |         |
| Customer Email Address | The email address for the sales invoice.                                                                                                                 |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Create Sales Order {#createsalesorder}

Creates a sales order object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Customer ID            | The unique identifier of the customer.                                                                                                                   |         |
| Customer Number        | The customer number for the sales order.                                                                                                                 |         |
| Bill To Customer ID    | The customer ID for the bill to customer.                                                                                                                |         |
| Ship To Name           | The name of the ship to customer.                                                                                                                        |         |
| Sell To Address Line 1 | The first line of the sell to address.                                                                                                                   |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Currency Code          | The currency code for the sales order.                                                                                                                   |         |
| Customer Email Address | The email address for the sales order.                                                                                                                   |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Create Shipment Method {#createshipmentmethod}

Create a new shipment method.

| Input                | Comments                                                          | Default |
| -------------------- | ----------------------------------------------------------------- | ------- |
| Connection           | The Microsoft Business Central connection to use.                 |         |
| Company ID           | The unique identifier of the Business Central company to work in. |         |
| Shipment Method Name | The display name for the shipment method.                         |         |
| Shipment Code        | The unique code for the shipment method.                          |         |

### Create Vendor {#createvendor}

Creates a vendor object in Microsoft Business Central.

| Input                   | Comments                                                                                             | Default |
| ----------------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| Connection              | The Microsoft Business Central connection to use.                                                    |         |
| Company ID              | The ID of the company to create the vendor in.                                                       |         |
| Display Name            | Specifies the vendor's name.                                                                         |         |
| Address                 | Street, city, state, postal code, and country.                                                       |         |
| Address Line 1          | Specifies the first line of the vendor's address.                                                    |         |
| Address Line 2          | Specifies the second line of the vendor's address.                                                   |         |
| City                    | Specifies the city of the vendor's address.                                                          |         |
| State                   | Specifies the state of the vendor's address.                                                         |         |
| Postal Code             | Specifies the postal code of the vendor's address.                                                   |         |
| Country                 | Specifies the country of the vendor's address.                                                       |         |
| Contact Information     | Email, phone, and other contact channel details.                                                     |         |
| Email                   | Specifies the vendor's email address.                                                                |         |
| Phone Number            | Specifies the vendor's phone number.                                                                 |         |
| Website                 | Specifies the vendor's website.                                                                      |         |
| Tax Liable              | When true, the vendor is liable for sales tax.                                                       | false   |
| Tax Registration Number | Specifies the vendor's tax registration number.                                                      |         |
| Currency ID             | Specifies the currency used by the vendor.                                                           |         |
| Currency Code           | Specifies the currency code used by the vendor.                                                      |         |
| IRS 1099 Code           | Specifies the IRS 1099 code for the vendor.                                                          |         |
| Payment Terms ID        | Specifies the payment terms used by the vendor.                                                      |         |
| Payment Method ID       | Specifies the payment method used by the vendor.                                                     |         |
| Blocked                 | Specifies which transactions with the vendor cannot be posted. It can be empty, 'Payment', or 'All'. |         |

### Delete All Instance Subscriptions {#deleteallinstancesubscriptions}

Delete all subscriptions pointed at this instance.

| Input      | Comments                                          | Default |
| ---------- | ------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use. |         |

### Delete Attachment {#deleteattachment}

Delete an attachment object in Business Central.

| Input         | Comments                                                          | Default |
| ------------- | ----------------------------------------------------------------- | ------- |
| Connection    | The Microsoft Business Central connection to use.                 |         |
| Company ID    | The unique identifier of the Business Central company to work in. |         |
| Attachment ID | The ID of the attachment to delete.                               |         |

### Delete Customer {#deletecustomer}

Deletes a customer object in the Business Central organization.

| Input       | Comments                                                          | Default |
| ----------- | ----------------------------------------------------------------- | ------- |
| Connection  | The Microsoft Business Central connection to use.                 |         |
| Company ID  | The unique identifier of the Business Central company to work in. |         |
| Customer ID | The unique identifier of the customer.                            |         |

### Delete Item {#deleteitem}

Deletes an item object in the Business Central organization.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |
| Item Id    | The id of the item.                                               |         |

### Delete Purchase Invoice {#deletepurchaseinvoice}

Deletes a purchase invoice object in the Business Central organization.

| Input               | Comments                                                          | Default |
| ------------------- | ----------------------------------------------------------------- | ------- |
| Connection          | The Microsoft Business Central connection to use.                 |         |
| Company ID          | The unique identifier of the Business Central company to work in. |         |
| Purchase Invoice ID | The unique identifier of the purchase invoice.                    |         |

### Delete Purchase Order {#deletepurchaseorder}

Deletes a purchase order object in the Business Central organization.

| Input             | Comments                                                          | Default |
| ----------------- | ----------------------------------------------------------------- | ------- |
| Connection        | The Microsoft Business Central connection to use.                 |         |
| Company ID        | The unique identifier of the Business Central company to work in. |         |
| Purchase Order ID | The unique ID of the purchase order to delete.                    |         |

### Delete Purchase Order Line {#deletepurchaseorderline}

Deletes a purchase order line object in the Business Central organization.

| Input                  | Comments                                                          | Default |
| ---------------------- | ----------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                 |         |
| Company ID             | The unique identifier of the Business Central company to work in. |         |
| Purchase Order Line ID | The unique ID of the purchase order line to delete.               |         |

### Delete Sales Invoice {#deletesalesinvoice}

Deletes a sales invoice object in the Business Central organization.

| Input            | Comments                                                          | Default |
| ---------------- | ----------------------------------------------------------------- | ------- |
| Connection       | The Microsoft Business Central connection to use.                 |         |
| Company ID       | The unique identifier of the Business Central company to work in. |         |
| Sales Invoice ID | The unique identifier of the sales invoice object.                |         |

### Delete Sales Order {#deletesalesorder}

Deletes a sales order object in the Business Central organization.

| Input          | Comments                                                          | Default |
| -------------- | ----------------------------------------------------------------- | ------- |
| Connection     | The Microsoft Business Central connection to use.                 |         |
| Company ID     | The unique identifier of the Business Central company to work in. |         |
| Sales Order ID | The unique identifier of the sales order.                         |         |

### Delete Shipment Method {#deleteshipmentmethod}

Deletes a shipment method object in the Business Central organization.

| Input              | Comments                                                          | Default |
| ------------------ | ----------------------------------------------------------------- | ------- |
| Connection         | The Microsoft Business Central connection to use.                 |         |
| Company ID         | The unique identifier of the Business Central company to work in. |         |
| Shipment Method Id | Specifies the shipment method used by the customer.               |         |

### Delete Subscription {#deletesubscription}

Delete existing subscription for Microsoft Business Central.

| Input           | Comments                                                                                                             | Default |
| --------------- | -------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection      | The Microsoft Business Central connection to use.                                                                    |         |
| Subscription ID | Subscription ID to manage.                                                                                           |         |
| Etag            | The ETag of the subscription, returned as etag by List Subscriptions. Required to change or delete the subscription. |         |

### Delete Vendor {#deletevendor}

Deletes a vendor object in the Business Central organization.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |
| Vendor ID  | The unique identifier of the vendor.                              |         |

### Get Account {#getaccount}

Retrieve the properties and relationships of an account object in Microsoft Business Central.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |
| Account ID | The unique identifier of the general ledger account to retrieve.  |         |

### Get Attachment {#getattachment}

Gets an attachment object.

| Input       | Comments                                                           | Default |
| ----------- | ------------------------------------------------------------------ | ------- |
| Connection  | The Microsoft Business Central connection to use.                  |         |
| Company ID  | The unique identifier of the Business Central company to work in.  |         |
| Parent ID   | The ID of the parent object that the attachment is associated with |         |
| Parent Type | The type of the parent object                                      |         |

### Get Company Information {#getcompanyinformation}

Get information about a company in the Business Central organization.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |

### Get Customer {#getcustomer}

Retrieve the properties and relationships of a customer object in the Business Central organization.

| Input       | Comments                                                          | Default |
| ----------- | ----------------------------------------------------------------- | ------- |
| Connection  | The Microsoft Business Central connection to use.                 |         |
| Company ID  | The unique identifier of the Business Central company to work in. |         |
| Customer ID | The unique identifier of the customer.                            |         |

### Get General Ledger Entry {#getgeneralledgerentry}

Retrieve the properties and relationships of a general ledger entry object in the Business Central organization.

| Input                   | Comments                                                          | Default |
| ----------------------- | ----------------------------------------------------------------- | ------- |
| Connection              | The Microsoft Business Central connection to use.                 |         |
| Company ID              | The unique identifier of the Business Central company to work in. |         |
| General Ledger Entry ID | The unique identifier of the general ledger entry.                |         |

### Get Item {#getitem}

Retrieves an item object from the Business Central organization.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |
| Item Id    | The id of the item.                                               |         |

### Get Item Ledger Entry {#getitemledgerentry}

Retrieve the properties and relationships of an item ledger entry object in the Business Central organization.

| Input                | Comments                                                          | Default |
| -------------------- | ----------------------------------------------------------------- | ------- |
| Connection           | The Microsoft Business Central connection to use.                 |         |
| Company ID           | The unique identifier of the Business Central company to work in. |         |
| Item Ledger Entry ID | The unique identifier of the item ledger entry.                   |         |

### Get Purchase Invoice {#getpurchaseinvoice}

Retrieve the properties and relationships of a purchase invoice object in the Business Central organization.

| Input               | Comments                                                          | Default |
| ------------------- | ----------------------------------------------------------------- | ------- |
| Connection          | The Microsoft Business Central connection to use.                 |         |
| Company ID          | The unique identifier of the Business Central company to work in. |         |
| Purchase Invoice ID | The unique identifier of the purchase invoice.                    |         |

### Get Purchase Order {#getpurchaseorder}

Retrieves a purchase order object in the Business Central organization.

| Input             | Comments                                                          | Default |
| ----------------- | ----------------------------------------------------------------- | ------- |
| Connection        | The Microsoft Business Central connection to use.                 |         |
| Company ID        | The unique identifier of the Business Central company to work in. |         |
| Purchase Order ID | The unique ID of the purchase order to retrieve.                  |         |

### Get Purchase Order Line {#getpurchaseorderline}

Retrieves a purchase order line object in the Business Central organization.

| Input                  | Comments                                                          | Default |
| ---------------------- | ----------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                 |         |
| Company ID             | The unique identifier of the Business Central company to work in. |         |
| Purchase Order Line ID | The unique ID of the purchase order line to retrieve.             |         |

### Get Purchase Receipt {#getpurchasereceipt}

Retrieves a purchase receipt object in the Business Central organization.

| Input               | Comments                                                          | Default |
| ------------------- | ----------------------------------------------------------------- | ------- |
| Connection          | The Microsoft Business Central connection to use.                 |         |
| Company ID          | The unique identifier of the Business Central company to work in. |         |
| Purchase Receipt ID | The unique identifier of the purchase receipt.                    |         |

### Get Purchase Receipt Line {#getpurchasereceiptline}

Retrieves a purchase receipt line object in the Business Central organization.

| Input                    | Comments                                                          | Default |
| ------------------------ | ----------------------------------------------------------------- | ------- |
| Connection               | The Microsoft Business Central connection to use.                 |         |
| Company ID               | The unique identifier of the Business Central company to work in. |         |
| Purchase Receipt Line ID | The unique identifier of the purchase receipt line.               |         |

### Get Sales Invoice {#getsalesinvoice}

Retrieves a sales invoice object in the Business Central organization.

| Input            | Comments                                                          | Default |
| ---------------- | ----------------------------------------------------------------- | ------- |
| Connection       | The Microsoft Business Central connection to use.                 |         |
| Company ID       | The unique identifier of the Business Central company to work in. |         |
| Sales Invoice ID | The unique identifier of the sales invoice object.                |         |

### Get Sales Order {#getsalesorder}

Retrieves a sales order object in the Business Central organization.

| Input          | Comments                                                          | Default |
| -------------- | ----------------------------------------------------------------- | ------- |
| Connection     | The Microsoft Business Central connection to use.                 |         |
| Company ID     | The unique identifier of the Business Central company to work in. |         |
| Sales Order ID | The unique identifier of the sales order.                         |         |

### Get Sales Shipment {#getsaleshipment}

Retrieves a sales shipment object from the Business Central organization.

| Input             | Comments                                                          | Default |
| ----------------- | ----------------------------------------------------------------- | ------- |
| Connection        | The Microsoft Business Central connection to use.                 |         |
| Company ID        | The unique identifier of the Business Central company to work in. |         |
| Sales Shipment ID | The unique identifier of the sales shipment to retrieve.          |         |

### Get Sales Shipment Line Item {#getsalesshipmentlines}

Gets a sales shipment line object.

| Input                  | Comments                                                          | Default |
| ---------------------- | ----------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                 |         |
| Company ID             | The unique identifier of the Business Central company to work in. |         |
| Sales Shipment Line ID | The ID of the sales shipment line object.                         |         |

### Get Shipment Method {#getshipmentmethod}

Retrieves a shipment method object in the Business Central organization.

| Input              | Comments                                                          | Default |
| ------------------ | ----------------------------------------------------------------- | ------- |
| Connection         | The Microsoft Business Central connection to use.                 |         |
| Company ID         | The unique identifier of the Business Central company to work in. |         |
| Shipment Method Id | Specifies the shipment method used by the customer.               |         |

### Get Vendor {#getvendor}

Retrieve the properties and relationships of a vendor object in the Business Central organization.

| Input      | Comments                                                          | Default |
| ---------- | ----------------------------------------------------------------- | ------- |
| Connection | The Microsoft Business Central connection to use.                 |         |
| Company ID | The unique identifier of the Business Central company to work in. |         |
| Vendor ID  | The unique identifier of the vendor.                              |         |

### List Accounts {#listaccounts}

Retrieve the properties and relationships of all account objects in the Business Central organization.

| Input                  | Comments                                                                                                                           | Default |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                  |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                  |         |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                               |         |
| Filter                 | Filters results (rows).                                                                                                            |         |
| Select                 | Filters properties (columns).                                                                                                      |         |
| Expand                 | Retrieves related resources.                                                                                                       |         |
| Order By               | Orders results.                                                                                                                    |         |
| Top                    | Sets the page size of results.                                                                                                     |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results. |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                        | false   |
| Search                 | Returns results based on search criteria.                                                                                          |         |
| Format                 | Returns the results in the specified media format.                                                                                 |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                         |         |

### List Companies {#listcompanies}

Retrieve the properties and relationships of companies in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Customers {#listcustomers}

Retrieve the properties and relationships of all customer objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List General Ledger Entries {#listgeneralledgerentries}

Retrieve all general ledger entries in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Item Ledger Entries {#listitemledgerentries}

Retrieve all item ledger entries in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Items {#listitems}

List all item objects from the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Purchase Invoices {#listpurchaseinvoices}

Retrieve all purchase invoices in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Purchase Order Lines {#listpurchaseorderlines}

List all purchase order line objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Purchase Order ID      | The unique ID of the purchase order.                                                                                                                              |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Purchase Orders {#listpurchaseorders}

List all purchase order objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Purchase Receipt Lines {#listpurchasereceiptlines}

List all purchase receipt line objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Purchase Receipts {#listpurchasereceipts}

List all purchase receipt objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Sales Invoices {#listsalesinvoices}

List all sales invoice objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Sales Orders {#listsalesorders}

List all sales order objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Sales Shipment Line Items {#listsalesshipmentlines}

Lists all sales shipment line objects in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Sales Shipments {#listsaleshipments}

List all sales shipment objects from the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### List Subscriptions {#listsubscriptions}

List all subscriptions for Microsoft Business Central.

| Input                  | Comments                                                          | Default |
| ---------------------- | ----------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                 |         |
| Show Instance Webhooks | When true, shows only subscriptions for this Instance's webhooks. | false   |

### List Vendors {#listvendors}

Retrieve all vendors in the Business Central organization.

| Input                  | Comments                                                                                                                                                          | Default |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                                 |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                                 |         |
| Fetch All              | When true, automatically fetches all pages of results using pagination. Top sets the size of each page, and Skip and Skip Token still apply to the first request. | false   |
| OData Query Parameters | OData system query options for filtering, sorting, selecting, and expanding results.                                                                              |         |
| Filter                 | Filters results (rows).                                                                                                                                           |         |
| Select                 | Filters properties (columns).                                                                                                                                     |         |
| Expand                 | Retrieves related resources.                                                                                                                                      |         |
| Order By               | Orders results.                                                                                                                                                   |         |
| Top                    | Sets the page size of results.                                                                                                                                    |         |
| Skip                   | Indexes into a result set. Also used by some APIs to implement paging and can be used together with $top to manually page results.                                |         |
| Count                  | When true, retrieves the total count of matching resources.                                                                                                       | false   |
| Search                 | Returns results based on search criteria.                                                                                                                         |         |
| Format                 | Returns the results in the specified media format.                                                                                                                |         |
| Skip Token             | The skip token from the @odata.nextLink of a previous response, used to retrieve the next page of results.                                                        |         |

### Post Purchase Invoice {#postpurchaseinvoice}

Posts a purchase invoice in the Business Central organization. This will finalize the invoice and create ledger entries.

| Input               | Comments                                                          | Default |
| ------------------- | ----------------------------------------------------------------- | ------- |
| Connection          | The Microsoft Business Central connection to use.                 |         |
| Company ID          | The unique identifier of the Business Central company to work in. |         |
| Purchase Invoice ID | The unique identifier of the purchase invoice.                    |         |

### Raw Request {#rawrequest}

Send a raw HTTP request to Microsoft's Business Central API.

| Input                   | Comments                                                                                                                                                                                         | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The Microsoft Business Central connection to use.                                                                                                                                                |                 |
| URL                     | The path to request, relative to the API base URL, which already includes the version. For example, /companies(5d115c9c-44e3-ea11-bb43-000d3a2feca1)/customers.                                  |                 |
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

### Update Attachment {#updateattachment}

Update the attachment content in Business Central.

| Input              | Comments                                                          | Default |
| ------------------ | ----------------------------------------------------------------- | ------- |
| Connection         | The Microsoft Business Central connection to use.                 |         |
| Company ID         | The unique identifier of the Business Central company to work in. |         |
| Attachment ID      | The ID of the attachment to update.                               |         |
| Attachment Content | The content of the attachment.                                    |         |

### Update Company Information {#updatecompanyinformation}

Update the properties of a company information object in the Business Central organization.

| Input                          | Comments                                                                   | Default |
| ------------------------------ | -------------------------------------------------------------------------- | ------- |
| Connection                     | The Microsoft Business Central connection to use.                          |         |
| Company ID                     | The unique identifier of the Business Central company to work in.          |         |
| Company Information ID         | The unique identifier of the company information object.                   |         |
| Display Name                   | The name of the company as it should be displayed to users.                |         |
| Address                        | Street, city, state, postal code, and country.                             |         |
| Address Line 1                 | The first line of the company's address.                                   |         |
| Address Line 2                 | The second line of the company's address.                                  |         |
| City                           | The city where the company is located.                                     |         |
| State                          | The state where the company is located.                                    |         |
| Postal Code                    | The postal code of the company's address.                                  |         |
| Country                        | The country where the company is located.                                  |         |
| Contact Information            | Email, phone, and other contact channel details.                           |         |
| Email                          | The company's email address.                                               |         |
| Phone Number                   | The company's phone number.                                                |         |
| Fax Number                     | The company's fax number.                                                  |         |
| Website                        | The company's website URL.                                                 |         |
| Tax Registration Number        | The company's tax registration number.                                     |         |
| Currency Code                  | The currency code used by the company.                                     |         |
| Current Fiscal Year Start Date | The start date of the company's current fiscal year, in YYYY-MM-DD format. |         |
| Industry                       | The industry in which the company operates.                                |         |

### Update Customer {#updatecustomer}

Update a customer object in the Business Central organization.

| Input                   | Comments                                                                                                     | Default |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| Connection              | The Microsoft Business Central connection to use.                                                            |         |
| Company ID              | The ID of the company to which the customer belongs.                                                         |         |
| Customer ID             | The unique identifier of the customer.                                                                       |         |
| Display Name            | Specifies the customer's name.                                                                               |         |
| Customer Type           | Specifies the type of customer.                                                                              |         |
| Address                 | Street, city, state, postal code, and country.                                                               |         |
| Address Line 1          | Specifies the first line of the customer's address.                                                          |         |
| Address Line 2          | Specifies the second line of the customer's address.                                                         |         |
| City                    | Specifies the city of the customer's address.                                                                |         |
| State                   | Specifies the state of the customer's address.                                                               |         |
| Postal Code             | Specifies the postal code of the customer's address.                                                         |         |
| Country                 | Specifies the country of the customer's address.                                                             |         |
| Contact Information     | Email, phone, and other contact channel details.                                                             |         |
| Email                   | Specifies the customer's email address.                                                                      |         |
| Phone Number            | Specifies the customer's phone number.                                                                       |         |
| Website                 | Specifies the customer's website.                                                                            |         |
| Tax Area Id             | Specifies which tax area the customer belongs to.                                                            |         |
| Tax Registration Number | Specifies the customer's tax registration number.                                                            |         |
| Currency Id             | Specifies the currency used by the customer.                                                                 |         |
| Currency Code           | Specifies the currency code used by the customer.                                                            |         |
| Payment Terms Id        | Specifies the payment terms used by the customer.                                                            |         |
| Shipment Method Id      | Specifies the shipment method used by the customer.                                                          |         |
| Payment Method Id       | Specifies the payment method used by the customer.                                                           |         |
| Actions Blocked         | Specifies which transactions with the customer cannot be posted. It can be empty, 'Ship', 'Invoice' or 'All' |         |
| Tax Liable              | When true, the customer is liable for sales tax.                                                             |         |

### Update Event Subscription {#updateeventsubscription}

Update existing Event subscription for Microsoft Business Central.

| Input            | Comments                                                                                                             | Default |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection       | The Microsoft Business Central connection to use.                                                                    |         |
| Subscription ID  | Subscription ID to manage.                                                                                           |         |
| Etag             | The ETag of the subscription, returned as etag by List Subscriptions. Required to change or delete the subscription. |         |
| Notification URL | URL to send events of this Subscription to.                                                                          |         |
| Resource         | Resource to subscribe to.                                                                                            |         |

### Update Item {#updateitem}

Updates an item object in the Business Central organization.

| Input                     | Comments                                                          | Default |
| ------------------------- | ----------------------------------------------------------------- | ------- |
| Connection                | The Microsoft Business Central connection to use.                 |         |
| Company ID                | The unique identifier of the Business Central company to work in. |         |
| Item Id                   | The id of the item.                                               |         |
| Display Name              | The display name of the item.                                     |         |
| Type                      | The type of the item.                                             |         |
| Item Category Id          | The id of the item category in the item.                          |         |
| Item Category Code        | The code of the item category in the item.                        |         |
| Blocked                   | When true, entries cannot be posted to the item.                  | false   |
| Global Trade Item Number  | The Global Trade Item Number (GTIN) of the item.                  |         |
| Pricing                   | Unit price, unit cost, and whether the price includes tax.        |         |
| Unit Price                | The unit price of the item.                                       |         |
| Unit Cost                 | The unit cost of the item.                                        |         |
| Price Includes Tax        | When true, the unit price includes tax.                           | false   |
| Tax Group Id              | The id of the tax group in the item.                              |         |
| Tax Group Code            | The code of the tax group in the item.                            |         |
| Base Unit Of Measure Code | The item's base unit of measure code.                             |         |
| Base Unit Of Measure Id   | Specifies the ID of the unit of measure.                          |         |

### Update Purchase Invoice {#updatepurchaseinvoice}

Update a purchase invoice object in the Business Central organization.

| Input                   | Comments                                                        | Default |
| ----------------------- | --------------------------------------------------------------- | ------- |
| Connection              | The Microsoft Business Central connection to use.               |         |
| Company ID              | The ID of the company to which the purchase invoice belongs.    |         |
| Purchase Invoice ID     | The unique identifier of the purchase invoice.                  |         |
| Vendor ID               | The unique identifier of the vendor for this invoice.           |         |
| Vendor Number           | Specifies the vendor's number.                                  |         |
| Invoice Dates           | Invoice, posting, and due dates.                                |         |
| Invoice Date            | The date of the invoice, in YYYY-MM-DD format.                  |         |
| Posting Date            | The date the invoice posts to the ledger, in YYYY-MM-DD format. |         |
| Due Date                | The date payment of the invoice is due, in YYYY-MM-DD format.   |         |
| Vendor Invoice Number   | The vendor's invoice number.                                    |         |
| Pay To Vendor ID        | The unique identifier of the vendor to pay to.                  |         |
| Pay To Vendor Number    | Specifies the number of the vendor to pay to.                   |         |
| Ship To Name            | The name for the ship-to address.                               |         |
| Ship To Contact         | The contact name for the ship-to address.                       |         |
| Buy From Address        | Buy-from street, city, state, postal code, and country.         |         |
| Buy From Address Line 1 | The first line of the buy-from address.                         |         |
| Buy From Address Line 2 | The second line of the buy-from address.                        |         |
| Buy From City           | The city of the buy-from address.                               |         |
| Buy From State          | The state of the buy-from address.                              |         |
| Buy From Post Code      | The postal code of the buy-from address.                        |         |
| Buy From Country        | The country of the buy-from address.                            |         |
| Currency ID             | The unique identifier of the currency.                          |         |
| Currency Code           | The currency code.                                              |         |
| Prices Include Tax      | When true, the prices on the invoice include tax.               |         |
| Discount Amount         | The discount amount for the invoice.                            |         |

### Update Purchase Order {#updatepurchaseorder}

Updates a purchase order object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Purchase Order ID      | The ID of the purchase order to update.                                                                                                                  |         |
| Vendor Number          | Specifies vendor's number.                                                                                                                               |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Ship To Name           | The name on the purchase order's ship-to address.                                                                                                        |         |
| Currency Code          | The currency code for the purchase order amounts, such as USD.                                                                                           |         |
| Order Date             | The date of the purchase order, in YYYY-MM-DD format.                                                                                                    |         |
| Pay To Vendor ID       | The unique ID of the vendor to pay to.                                                                                                                   |         |
| Pay To Vendor Number   | Specifies the number of the vendor to pay to.                                                                                                            |         |
| Purchaser              | The purchaser in the purchase order.                                                                                                                     |         |
| Discount Amount        | The discount amount.                                                                                                                                     |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Update Purchase Order Line {#updatepurchaseorderline}

Updates a purchase order line object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Purchase Order Line ID | The ID of the purchase order line to update.                                                                                                             |         |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Document ID            | The unique identifier of the purchase order the line belongs to.                                                                                         |         |
| Item ID                | The ID of the item in the purchase order line.                                                                                                           |         |
| Account ID             | The id of the account that the purchase order line is related to.                                                                                        |         |
| Line Type              | The type of the purchase order line.                                                                                                                     |         |
| Line Object Number     | The number of the object (account or item) of the purchase order line.                                                                                   |         |
| Description            | Specifies the description of the purchase order line.                                                                                                    |         |
| Quantity               | The quantity of the item in the purchase order line.                                                                                                     |         |
| Direct Unit Cost       | The direct cost per unit.                                                                                                                                |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Update Sales Invoice {#updatesalesinvoice}

Updates a sales invoice object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Sales Invoice ID       | The unique identifier of the sales invoice object.                                                                                                       |         |
| Customer ID            | The unique identifier of the customer.                                                                                                                   |         |
| Customer Number        | The customer number for the sales invoice.                                                                                                               |         |
| Bill To Customer ID    | The unique identifier of the customer billed for the invoice.                                                                                            |         |
| Ship To Name           | The name of the ship to customer.                                                                                                                        |         |
| Sell To Address Line 1 | The first line of the sell to address.                                                                                                                   |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Currency Code          | The currency code for the sales invoice.                                                                                                                 |         |
| Customer Email Address | The email address for the sales invoice.                                                                                                                 |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Update Sales Order {#updatesalesorder}

Updates a sales order object in the Business Central organization.

| Input                  | Comments                                                                                                                                                 | Default |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection             | The Microsoft Business Central connection to use.                                                                                                        |         |
| Company ID             | The unique identifier of the Business Central company to work in.                                                                                        |         |
| Sales Order ID         | The unique identifier of the sales order.                                                                                                                |         |
| Customer ID            | The unique identifier of the customer.                                                                                                                   |         |
| Customer Number        | The customer number for the sales order.                                                                                                                 |         |
| Bill To Customer ID    | The customer ID for the bill to customer.                                                                                                                |         |
| Ship To Name           | The name of the ship to customer.                                                                                                                        |         |
| Sell To Address Line 1 | The first line of the sell to address.                                                                                                                   |         |
| Ship To Address Line 1 | The first line of the ship to address.                                                                                                                   |         |
| Currency Code          | The currency code for the sales order.                                                                                                                   |         |
| Customer Email Address | The email address for the sales order.                                                                                                                   |         |
| Additional Properties  | Additional properties to include in the request body. In case of supplying a property that is already defined as an input, the input value will be used. |         |

### Update Shipment Method {#updateshipmentmethod}

Update a shipment method object in the Business Central organization.

| Input                | Comments                                                          | Default |
| -------------------- | ----------------------------------------------------------------- | ------- |
| Connection           | The Microsoft Business Central connection to use.                 |         |
| Company ID           | The unique identifier of the Business Central company to work in. |         |
| Shipment Method Id   | Specifies the shipment method used by the customer.               |         |
| Shipment Method Name | The display name for the shipment method.                         |         |
| Shipment Code        | The unique code for the shipment method.                          |         |

### Update Vendor {#updatevendor}

Update a vendor object in the Business Central organization.

| Input                   | Comments                                                                                             | Default |
| ----------------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| Connection              | The Microsoft Business Central connection to use.                                                    |         |
| Company ID              | The ID of the company to which the vendor belongs.                                                   |         |
| Vendor ID               | The unique identifier of the vendor.                                                                 |         |
| Display Name            | Specifies the vendor's name.                                                                         |         |
| Address                 | Street, city, state, postal code, and country.                                                       |         |
| Address Line 1          | Specifies the first line of the vendor's address.                                                    |         |
| Address Line 2          | Specifies the second line of the vendor's address.                                                   |         |
| City                    | Specifies the city of the vendor's address.                                                          |         |
| State                   | Specifies the state of the vendor's address.                                                         |         |
| Postal Code             | Specifies the postal code of the vendor's address.                                                   |         |
| Country                 | Specifies the country of the vendor's address.                                                       |         |
| Contact Information     | Email, phone, and other contact channel details.                                                     |         |
| Email                   | Specifies the vendor's email address.                                                                |         |
| Phone Number            | Specifies the vendor's phone number.                                                                 |         |
| Website                 | Specifies the vendor's website.                                                                      |         |
| Tax Liable              | When true, the vendor is liable for sales tax.                                                       |         |
| Tax Registration Number | Specifies the vendor's tax registration number.                                                      |         |
| Currency ID             | Specifies the currency used by the vendor.                                                           |         |
| Currency Code           | Specifies the currency code used by the vendor.                                                      |         |
| IRS 1099 Code           | Specifies the IRS 1099 code for the vendor.                                                          |         |
| Payment Terms ID        | Specifies the payment terms used by the vendor.                                                      |         |
| Payment Method ID       | Specifies the payment method used by the vendor.                                                     |         |
| Blocked                 | Specifies which transactions with the vendor cannot be posted. It can be empty, 'Payment', or 'All'. |         |
