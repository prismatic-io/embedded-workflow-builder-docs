---
title: Google Cloud Pub/Sub Connector
sidebar_label: Google Cloud Pub/Sub
description: Manage topics, subscriptions, and messages in Google Cloud Pub/Sub, and receive push notifications with a webhook trigger.
---

![Google Cloud Pub/Sub](./assets/google-cloud-pub-sub.png#connector-icon)
[Google Cloud Pub/Sub](https://cloud.google.com/pubsub) is a messaging service from Google Cloud Platform for asynchronous communication between applications.
The Google Cloud Pub/Sub component allows creating, updating, deleting, and listing topics and subscriptions, as well as publishing and pulling messages.

## API Documentation

This component was built using the [Google Cloud Pub/Sub REST API](https://docs.cloud.google.com/pubsub/docs/reference/rest) currently utilizing v1.

## Connections

### Google Pub/Sub Private Key {#privatekey}

Authenticate requests to Google Cloud Pub/Sub using values obtained from the Google Cloud Platform.

The Private Key connection authenticates requests to Google Cloud Pub/Sub as a Google Cloud service account, using the client email and private key from the service account's JSON key file. No user consent screen is involved, so this connection suits server-to-server integrations.

#### Prerequisites

- A Google Cloud project with the Cloud Pub/Sub API enabled
- Permission in that project to create service accounts, grant IAM roles and create service account keys

#### Setup Steps

1. In the Google Cloud console, open **IAM & Admin** > **Service Accounts** and [create a service account](https://docs.cloud.google.com/iam/docs/service-accounts-create) in the project.
2. Grant the service account the [Pub/Sub IAM roles](https://docs.cloud.google.com/pubsub/docs/access-control) the integration requires, such as **Pub/Sub Editor** to manage topics and subscriptions and to publish and consume messages, or **Pub/Sub Admin** for full access.
3. Open the service account, select the **Keys** tab, click **Add key** > **Create new key**, select **JSON** and click **Create**. The JSON key file downloads once and cannot be downloaded again. See [Create and delete service account keys](https://docs.cloud.google.com/iam/docs/keys-create-delete).

#### Configure the Connection

Create a connection of type **Google Pub/Sub Private Key** and enter the following values from the downloaded JSON key file:

- **Client Email**: The value of the `client_email` field.
- **Private Key**: The value of the `private_key` field, including the `-----BEGIN PRIVATE KEY-----` and `-----END PRIVATE KEY-----` lines.
- **Project ID**: The value of the `project_id` field, or the ID of the project that contains the Pub/Sub resources.
- **Scopes**: Keep the default value unless the integration requires different scopes:
  ```
  https://www.googleapis.com/auth/cloud-platform https://www.googleapis.com/auth/pubsub
  ```

| Input        | Comments                                                                                                                                                                      | Default                                                                               |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Client Email | The service account email address from the Google Cloud service account JSON key file.                                                                                        |                                                                                       |
| Private Key  | The private key from the Google Cloud service account JSON key file. This should be the entire key value including the BEGIN and END markers.                                 |                                                                                       |
| Project ID   | The Google Cloud project ID that contains the Pub/Sub resources. This is the project_id value in the service account JSON key file.                                           |                                                                                       |
| Scopes       | Space-delimited list of OAuth 2.0 scopes. See [OAuth 2.0 Scopes for Google APIs](https://developers.google.com/identity/protocols/oauth2/scopes#pubsub) for more information. | https://www.googleapis.com/auth/cloud-platform https://www.googleapis.com/auth/pubsub |

### OAuth2 {#oauth2}

Authenticate using OAuth 2.0.

:::note[Build-Only Connection Available]
If **Components** > **Google Cloud Pub/Sub** > **Connections** lists a **Build Only** connection, it can be used for development, testing and proofs of concept without creating an OAuth app. It cannot be used in production or by customers, so complete the steps below before deploying.
:::

All requests to the Google Cloud Pub/Sub API must be authorized by an authenticated user.

To create a Google Cloud Pub/Sub OAuth 2.0 connection, configure an OAuth application in the [Google Cloud Console](https://console.cloud.google.com/).

#### Prerequisites

- A Google Cloud account with access to create projects and credentials
- A Google Cloud project (or the ability to create one)

#### Setup Steps

1. Navigate to the [Google Cloud Console](https://console.cloud.google.com/) and select or create a project
2. From **APIs & Services** > **Library**, search for and enable the **Cloud Pub/Sub API**
3. Navigate to **APIs & Services** > **Credentials** and select **Create Credentials**
4. Choose **OAuth client ID**
5. If this is the first time creating credentials, configure the OAuth consent screen:
   - Enter an **App name** (company or product name)
   - Provide a **User support email**
   - Add **App logo**, **Application home page**, and **Authorized domains** as needed
   - Enter **Developer contact information**
6. On the **Scopes** screen, select **Add Or Remove Scopes**:
   - Search for "Pub/Sub" and add the following scopes:
     - `https://www.googleapis.com/auth/cloud-platform`
     - `https://www.googleapis.com/auth/pubsub`
   - Refer to [Google's OAuth 2.0 Scopes documentation](https://developers.google.com/identity/protocols/oauth2/scopes#pubsub) for additional scope information
7. Return to **Create OAuth client ID**:
   - Under **Application type** select **Web application**
   - Provide a **Name** for the OAuth client
   - Under **Authorized redirect URIs** click **Add URI** and enter: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
   - Click **CREATE**
8. Copy the **Client ID** and **Client Secret** from the confirmation dialog

The **Client ID** and **Client Secret** can be retrieved later from **APIs & Services** > **Credentials** under the **OAuth 2.0 Client IDs** section by selecting the name of the OAuth client.

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the OAuth client created above
- For **Scopes**, use the following value:
  ```
  https://www.googleapis.com/auth/cloud-platform https://www.googleapis.com/auth/pubsub
  ```

#### App Verification

Google requires OAuth apps that request access to user data to pass a verification review before being deployed at scale. This process ensures the app complies with Google's API Services User Data Policy, accurately represents its functionality, and handles user data responsibly.

Google OAuth apps pass through three stages before they are ready for production use.

**Testing (unpublished):** The app is only accessible to users manually added as test users in the OAuth consent screen. Up to 100 test users are allowed. All other users receive an error. This is the expected state during initial development.

**Published, unverified:** After publishing the app, all Google users can authenticate. However, for sensitive scopes, users see a **"This app isn't verified"** warning. Users can proceed by clicking **Advanced** → **Go to [app name] (unsafe)**, but this warning reduces trust and may be blocked by organizations with strict Google Workspace policies.

**Verified:** Google has reviewed and approved the app. No warning is shown. Verification is required before deploying to production users.

#### Publishing the App

Publishing is required before any users outside the test list can authenticate:

1. In the [Google Cloud Console](https://console.cloud.google.com/), navigate to **APIs & Services** → **OAuth consent screen**
2. Click **PUBLISH APP** and confirm

#### Requesting Verification

The scopes used by this component are classified as **sensitive** by Google. Submitting for verification removes the "This app isn't verified" warning:

1. On the **OAuth consent screen**, click **Prepare for verification**
2. Provide a privacy policy URL, authorized domain, and app logo
3. Submit for review. Google typically responds within several weeks

Refer to [Google's Manage OAuth App Branding documentation](https://support.google.com/cloud/answer/15549049) for the full verification requirements.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                                      | Default                                                                               |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Scopes        | Space-delimited list of OAuth 2.0 scopes. See [OAuth 2.0 Scopes for Google APIs](https://developers.google.com/identity/protocols/oauth2/scopes#pubsub) for more information. | https://www.googleapis.com/auth/cloud-platform https://www.googleapis.com/auth/pubsub |
| Client ID     | The Client ID from the Google Cloud OAuth 2.0 credentials.                                                                                                                    |                                                                                       |
| Client Secret | The Client Secret from the Google Cloud OAuth 2.0 credentials.                                                                                                                |                                                                                       |

## Triggers

### PubSub Notification {#mytrigger}

Receive push messages from Google Cloud Pub/Sub when a message is published to a subscribed topic.

| Input                      | Comments                                                                                                                                                                                                                                                                                                                                                                                                                         | Default |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Push Token Audience        | When set, verifies the signed token Google attaches to each push request and rejects requests whose token is missing, invalid, or issued for a different audience. Must match the audience configured on the push subscription. Leave blank to accept push requests without verification. See [Authenticate push subscriptions](https://docs.cloud.google.com/pubsub/docs/authenticate-push-subscriptions) for more information. |         |
| Push Service Account Email | When set, verifies the signed token Google attaches to each push request and rejects requests that were not signed for this service account. Must match the service account configured on the push subscription. Use together with Push Token Audience: without an audience, a token this service account signed for any other endpoint is also accepted. Leave blank to skip this check.                                        |         |

## Actions

### Create Subscription {#createsubscription}

Creates a subscription to a given topic.

| Input                        | Comments                                                                                                                                                                                                                                                                                                    | Default |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                   | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                                                                                                                  |         |
| Project ID                   | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                                                                                                               |         |
| Subscription                 | The name of the subscription to create.                                                                                                                                                                                                                                                                     |         |
| Topic                        | The name of the topic from which this subscription is receiving messages. The value of this field will be _deleted-topic_ if the topic has been deleted.                                                                                                                                                    |         |
| Topic Name or Full Format    | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic').                                                                                                                                                             |         |
| Additional Fields            | Additional optional fields: includes Push Config, BigQuery Config, Cloud Storage Config, Ack Deadline Seconds, Retain Acked Messages, Message Retention Duration, Labels, Enable Message Ordering, Expiration Policy, Filter, Dead Letter Policy, Retry Policy, Detached, and Enable Exactly Once Delivery. |         |
| Push Config                  | Configuration for push delivery. See [PushConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#PushConfig) for more information.                                                                                                                                      |         |
| BigQuery Config              | Configuration for BigQuery delivery. See [BigQueryConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#BigQueryConfig) for more information.                                                                                                                          |         |
| Cloud Storage Config         | Configuration for Cloud Storage delivery. See [CloudStorageConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#CloudStorageConfig) for more information. The maxDuration value must not exceed Ack Deadline Seconds.                                                 |         |
| Ack Deadline Seconds         | The time (in seconds) Pub/Sub waits for acknowledgment before resending the message. Must be between 10 and 600 seconds. Default is 10 seconds if not specified.                                                                                                                                            |         |
| Retain Acked Messages        | When true, acknowledged messages are retained in the subscription's backlog until they fall outside the messageRetentionDuration window. Required for seeking to past timestamps.                                                                                                                           | false   |
| Message Retention Duration   | The minimum duration to retain a message after publication. Must be between 10 minutes (600s) and 31 days (2678400s). Format: duration in seconds with up to nine fractional digits, ending with 's' (e.g., '3600s' for 1 hour).                                                                            |         |
| Labels                       | Labels to organize and group resources. See [Creating and Updating Labels](https://docs.cloud.google.com/pubsub/docs/labels) for more information.                                                                                                                                                          |         |
| Enable Message Ordering      | When true, messages with the same orderingKey are delivered to subscribers in the order they are received by Pub/Sub.                                                                                                                                                                                       | false   |
| Expiration Policy            | Policy specifying when the subscription expires. Default TTL is 31 days if not set. See [ExpirationPolicy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#ExpirationPolicy) for more information.                                                                       |         |
| Filter                       | A filter expression to select which messages are delivered. See [Filtering Messages](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter) for syntax.                                                                                                                                     |         |
| Dead Letter Policy           | Policy for dead lettering undeliverable messages. See [Dead Letter Topics](https://docs.cloud.google.com/pubsub/docs/dead-letter-topics) for more information.                                                                                                                                              |         |
| Retry Policy                 | Policy for retrying message delivery. See [RetryPolicy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#RetryPolicy) for more information.                                                                                                                               |         |
| Detached                     | When true, the subscription is detached from its topic and will not receive messages or retain backlog.                                                                                                                                                                                                     | false   |
| Enable Exactly Once Delivery | When true, Pub/Sub guarantees exactly-once delivery semantics for messages on this subscription.                                                                                                                                                                                                            | false   |

### Create Topic {#createtopic}

Creates the given topic with the given name.

| Input                      | Comments                                                                                                                                                                                                                         | Default |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                 | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                                       |         |
| Project ID                 | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                                    |         |
| Topic                      | The ID of the topic to create, such as 'my-topic'. The project ID is prepended automatically.                                                                                                                                    |         |
| Additional Fields          | Additional optional fields: includes Labels, Message Storage Policy, KMS Key Name, Schema Settings, Satisfies PZS, and Message Retention Duration.                                                                               |         |
| Labels                     | Labels to organize and group resources. See [Creating and Updating Labels](https://docs.cloud.google.com/pubsub/docs/labels) for more information.                                                                               |         |
| Message Storage Policy     | Policy constraining the Google Cloud regions where messages may be stored. See [Message Storage Policy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics#MessageStoragePolicy) for more information.  |         |
| KMS Key Name               | The resource name of the Cloud KMS CryptoKey used to protect access to messages published on this topic. See [Customer-Managed Encryption Keys](https://docs.cloud.google.com/pubsub/docs/encryption) for more information.      |         |
| Schema Settings            | Settings for validating messages against a schema. See [Schema Settings](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics#SchemaSettings) for more information.                                       |         |
| Satisfies PZS              | When true, indicates the topic satisfies physical zone separation. This is an output-only field reserved for future use.                                                                                                         | false   |
| Message Retention Duration | The minimum duration to retain a message after publication. Must be between 10 minutes (600s) and 31 days (2678400s). Format: duration in seconds with up to nine fractional digits, ending with 's' (e.g., '3600s' for 1 hour). |         |

### Create Webhook Subscription {#createwebhooksubscription}

Creates a webhook subscription to a given topic.

| Input                     | Comments                                                                                                                                        | Default |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                      |         |
| Project ID                | The Google Cloud project ID containing the Pub/Sub resources.                                                                                   |         |
| Subscription Name         | The name of the subscription to create.                                                                                                         |         |
| Topic                     | The name of the topic. Can be either the topic name (e.g., 'my-topic') or the full resource path (e.g., 'projects/my-project/topics/my-topic'). |         |
| Topic Name or Full Format | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic'). |         |
| Webhook URL               | The URL endpoint to which messages are sent. This is typically the webhook URL of a sibling flow.                                               |         |

### Delete Subscription {#deletesubscription}

Deletes an existing subscription.

| Input                            | Comments                                                                                                                                                                           | Default |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                       | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                         |         |
| Project ID                       | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                      |         |
| Subscription                     | The name of the subscription. Can be either the subscription name (e.g., 'my-subscription') or the full resource path (e.g., 'projects/my-project/subscriptions/my-subscription'). |         |
| Subscription Name or Full Format | Select whether the subscription input is a full resource path (e.g., 'projects/my-project/subscriptions/my-subscription') or just the subscription name (e.g., 'my-subscription'). |         |

### Delete Topic {#deletetopic}

Deletes the topic with the given name.

| Input                     | Comments                                                                                                                                        | Default |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                      |         |
| Project ID                | The Google Cloud project ID containing the Pub/Sub resources.                                                                                   |         |
| Topic                     | The name of the topic. Can be either the topic name (e.g., 'my-topic') or the full resource path (e.g., 'projects/my-project/topics/my-topic'). |         |
| Topic Name or Full Format | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic'). |         |

### Get Policy {#getpolicy}

Gets the access control policy for a resource.

| Input                    | Comments                                                                                                                                          | Default |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection               | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                        |         |
| Resource                 | The resource name for which the policy is being requested. See [Resource Names](https://google.aip.dev/122) for more information.                 |         |
| Requested Policy Version | The maximum policy version to use for formatting the policy. Valid values are 0, 1, and 3. Policies with conditional bindings must use version 3. |         |

### Get Subscription {#getsubscription}

Gets the configuration details of a subscription.

| Input                            | Comments                                                                                                                                                                           | Default |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                       | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                         |         |
| Project ID                       | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                      |         |
| Subscription                     | The name of the subscription. Can be either the subscription name (e.g., 'my-subscription') or the full resource path (e.g., 'projects/my-project/subscriptions/my-subscription'). |         |
| Subscription Name or Full Format | Select whether the subscription input is a full resource path (e.g., 'projects/my-project/subscriptions/my-subscription') or just the subscription name (e.g., 'my-subscription'). |         |

### Get Topic {#gettopic}

Gets the configuration of a topic.

| Input                     | Comments                                                                                                                                        | Default |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                      |         |
| Project ID                | The Google Cloud project ID containing the Pub/Sub resources.                                                                                   |         |
| Topic                     | The name of the topic. Can be either the topic name (e.g., 'my-topic') or the full resource path (e.g., 'projects/my-project/topics/my-topic'). |         |
| Topic Name or Full Format | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic'). |         |

### List Subscriptions {#listsubscriptions}

Lists matching Subscriptions.

| Input      | Comments                                                                                                                                                                                     | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                   |         |
| Project ID | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination.                                                                                                                      | false   |
| Pagination | Page token and page size to page through results.                                                                                                                                            |         |
| Page Token | The value returned by the last ListSubscriptionsResponse; indicates that this is a continuation of a prior subscriptions.list call, and that the system should return the next page of data. |         |
| Page Size  | Maximum number of subscriptions to return.                                                                                                                                                   |         |

### List Topics {#listtopics}

Lists matching topics.

| Input      | Comments                                                                             | Default |
| ---------- | ------------------------------------------------------------------------------------ | ------- |
| Connection | The connection to use for authenticating requests to Google Cloud Pub/Sub.           |         |
| Project ID | The Google Cloud project ID containing the Pub/Sub resources.                        |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination.              | false   |
| Pagination | Page token and page size to page through results.                                    |         |
| Page Token | The page token returned by a previous list call to request the next page of results. |         |
| Page Size  | The maximum number of results to return per page.                                    |         |

### Pull Messages {#pullmessages}

Pulls messages from the server.

| Input                            | Comments                                                                                                                                                                           | Default |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                       | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                         |         |
| Project ID                       | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                      |         |
| Subscription                     | The name of the subscription. Can be either the subscription name (e.g., 'my-subscription') or the full resource path (e.g., 'projects/my-project/subscriptions/my-subscription'). |         |
| Subscription Name or Full Format | Select whether the subscription input is a full resource path (e.g., 'projects/my-project/subscriptions/my-subscription') or just the subscription name (e.g., 'my-subscription'). |         |
| Max Messages                     | The maximum number of messages to return. Must be a positive integer. Pub/Sub may return fewer messages than specified.                                                            |         |
| Return Immediately               | When true, the system responds immediately even if no messages are available. **Warning:** Setting this to true adversely impacts performance and is discouraged.                  | false   |

### Raw Request {#rawrequest}

Send raw HTTP request to Google Cloud Pub/Sub.

| Input                   | Comments                                                                                                                                                                                                                                                                             | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                                                                                           |                 |
| API Version             | The API version to use for constructing the base URL for requests.                                                                                                                                                                                                                   | v1              |
| URL                     | Input the path only (/projects/{projectId}/topics). The base URL is already included (https://pubsub.googleapis.com/{version}). For example, to connect to https://pubsub.googleapis.com/v1/projects/{projectId}/topics, only /projects/{projectId}/topics is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                                              |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                                            |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                                 | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                                     | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                                               | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                                  | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                                          | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                                             | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                                  |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                                  | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                                     | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                                  | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                                        | false           |

### Set Gmail IAM Policy for Topic {#settopiciampolicy}

Configure a topic to allow publish notifications from Gmail.

| Input      | Comments                                                                   | Default |
| ---------- | -------------------------------------------------------------------------- | ------- |
| Connection | The connection to use for authenticating requests to Google Cloud Pub/Sub. |         |
| Topic      | The full name of the topic to set the IAM policy for.                      |         |

### Set Policy {#setpolicy}

Sets the access control policy on the specified resource.

| Input      | Comments                                                                                                                                                 | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                               |         |
| Resource   | The resource name for which the policy is being requested. See [Resource Names](https://google.aip.dev/122) for more information.                        |         |
| Policy     | The complete IAM policy to apply to the resource. See [Policy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/Policy) for more information. |         |

### Update Push Config {#updatepushconfig}

Changes a push subscription to a pull subscription (signified by an empty push config) or vice versa, or updates the endpoint URL and other attributes of a push subscription.

| Input                            | Comments                                                                                                                                                                                                         | Default |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                       | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                       |         |
| Project ID                       | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                    |         |
| Subscription                     | The name of the subscription. Can be either the subscription name (e.g., 'my-subscription') or the full resource path (e.g., 'projects/my-project/subscriptions/my-subscription').                               |         |
| Subscription Name or Full Format | Select whether the subscription input is a full resource path (e.g., 'projects/my-project/subscriptions/my-subscription') or just the subscription name (e.g., 'my-subscription').                               |         |
| Push Configuration               | Endpoint, attributes, and OIDC token settings for push delivery.                                                                                                                                                 |         |
| Push Endpoint                    | The URL endpoint to which messages should be pushed.                                                                                                                                                             |         |
| Attributes                       | Endpoint configuration attributes for message delivery. The x-goog-version attribute controls the push message format. See [Push Delivery](https://docs.cloud.google.com/pubsub/docs/push) for more information. |         |
| OIDC Token                       | Configuration for generating an OIDC JWT token as an Authorization header for push requests. See [Authentication](https://docs.cloud.google.com/pubsub/docs/push#authentication) for more information.           |         |

### Update Subscription {#updatesubscription}

Updates an existing subscription.

| Input                            | Comments                                                                                                                                                                                                                                                                                                    | Default |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                       | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                                                                                                                  |         |
| Project ID                       | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                                                                                                               |         |
| Subscription                     | The name of the subscription. Can be either the subscription name (e.g., 'my-subscription') or the full resource path (e.g., 'projects/my-project/subscriptions/my-subscription').                                                                                                                          |         |
| Topic                            | The name of the topic from which this subscription is receiving messages. The value of this field will be _deleted-topic_ if the topic has been deleted.                                                                                                                                                    |         |
| Topic Name or Full Format        | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic').                                                                                                                                                             | false   |
| Subscription Name or Full Format | Select whether the subscription input is a full resource path (e.g., 'projects/my-project/subscriptions/my-subscription') or just the subscription name (e.g., 'my-subscription').                                                                                                                          |         |
| Update Mask                      | Comma-separated list of field paths to update. See [Field Masks](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics/patch#request-body) for more information.                                                                                                                      |         |
| Additional Fields                | Additional optional fields: includes Push Config, BigQuery Config, Cloud Storage Config, Ack Deadline Seconds, Retain Acked Messages, Message Retention Duration, Labels, Enable Message Ordering, Expiration Policy, Filter, Dead Letter Policy, Retry Policy, Detached, and Enable Exactly Once Delivery. |         |
| Push Config                      | Configuration for push delivery. See [PushConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#PushConfig) for more information.                                                                                                                                      |         |
| BigQuery Config                  | Configuration for BigQuery delivery. See [BigQueryConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#BigQueryConfig) for more information.                                                                                                                          |         |
| Cloud Storage Config             | Configuration for Cloud Storage delivery. See [CloudStorageConfig](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#CloudStorageConfig) for more information. The maxDuration value must not exceed Ack Deadline Seconds.                                                 |         |
| Ack Deadline Seconds             | The time (in seconds) Pub/Sub waits for acknowledgment before resending the message. Must be between 10 and 600 seconds. Default is 10 seconds if not specified.                                                                                                                                            |         |
| Retain Acked Messages            | When true, acknowledged messages are retained in the subscription's backlog until they fall outside the messageRetentionDuration window. Required for seeking to past timestamps.                                                                                                                           | false   |
| Message Retention Duration       | The minimum duration to retain a message after publication. Must be between 10 minutes (600s) and 31 days (2678400s). Format: duration in seconds with up to nine fractional digits, ending with 's' (e.g., '3600s' for 1 hour).                                                                            |         |
| Labels                           | Labels to organize and group resources. See [Creating and Updating Labels](https://docs.cloud.google.com/pubsub/docs/labels) for more information.                                                                                                                                                          |         |
| Enable Message Ordering          | When true, messages with the same orderingKey are delivered to subscribers in the order they are received by Pub/Sub.                                                                                                                                                                                       | false   |
| Expiration Policy                | Policy specifying when the subscription expires. Default TTL is 31 days if not set. See [ExpirationPolicy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#ExpirationPolicy) for more information.                                                                       |         |
| Filter                           | A filter expression to select which messages are delivered. See [Filtering Messages](https://docs.cloud.google.com/pubsub/docs/subscription-message-filter) for syntax.                                                                                                                                     |         |
| Dead Letter Policy               | Policy for dead lettering undeliverable messages. See [Dead Letter Topics](https://docs.cloud.google.com/pubsub/docs/dead-letter-topics) for more information.                                                                                                                                              |         |
| Retry Policy                     | Policy for retrying message delivery. See [RetryPolicy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.subscriptions#RetryPolicy) for more information.                                                                                                                               |         |
| Detached                         | When true, the subscription is detached from its topic and will not receive messages or retain backlog.                                                                                                                                                                                                     | false   |
| Enable Exactly Once Delivery     | When true, Pub/Sub guarantees exactly-once delivery semantics for messages on this subscription.                                                                                                                                                                                                            | false   |

### Update Topic {#updatetopic}

Updates an existing topic.

| Input                      | Comments                                                                                                                                                                                                                         | Default |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                 | The connection to use for authenticating requests to Google Cloud Pub/Sub.                                                                                                                                                       |         |
| Project ID                 | The Google Cloud project ID containing the Pub/Sub resources.                                                                                                                                                                    |         |
| Topic                      | The name of the topic. Can be either the topic name (e.g., 'my-topic') or the full resource path (e.g., 'projects/my-project/topics/my-topic').                                                                                  |         |
| Topic Name or Full Format  | Select whether the topic input is a full resource path (e.g., 'projects/my-project/topics/my-topic') or just the topic name (e.g., 'my-topic').                                                                                  |         |
| Update Mask                | Comma-separated list of field paths to update. See [Field Masks](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics/patch#request-body) for more information.                                           |         |
| Additional Fields          | Additional optional fields: includes Labels, Message Storage Policy, KMS Key Name, Schema Settings, Satisfies PZS, and Message Retention Duration.                                                                               |         |
| Labels                     | Labels to organize and group resources. See [Creating and Updating Labels](https://docs.cloud.google.com/pubsub/docs/labels) for more information.                                                                               |         |
| Message Storage Policy     | Policy constraining the Google Cloud regions where messages may be stored. See [Message Storage Policy](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics#MessageStoragePolicy) for more information.  |         |
| KMS Key Name               | The resource name of the Cloud KMS CryptoKey used to protect access to messages published on this topic. See [Customer-Managed Encryption Keys](https://docs.cloud.google.com/pubsub/docs/encryption) for more information.      |         |
| Schema Settings            | Settings for validating messages against a schema. See [Schema Settings](https://docs.cloud.google.com/pubsub/docs/reference/rest/v1/projects.topics#SchemaSettings) for more information.                                       |         |
| Satisfies PZS              | When true, indicates the topic satisfies physical zone separation. This is an output-only field reserved for future use.                                                                                                         | false   |
| Message Retention Duration | The minimum duration to retain a message after publication. Must be between 10 minutes (600s) and 31 days (2678400s). Format: duration in seconds with up to nine fractional digits, ending with 's' (e.g., '3600s' for 1 hour). |         |
