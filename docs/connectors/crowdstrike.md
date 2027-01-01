---
title: CrowdStrike Falcon (Beta) Connector
sidebar_label: CrowdStrike Falcon (Beta)
description: Manage hosts, alerts, and indicators of compromise in CrowdStrike Falcon, search threat intelligence, and react to new and updated alerts with a polling trigger.
---

![CrowdStrike Falcon (Beta)](./assets/crowdstrike.png#connector-icon)
:::note[Beta Component]
This component is a work in progress and has not yet been verified against a live CrowdStrike Falcon account. It was built to current component standards and tested against mocked API responses to deliver the highest quality possible without live access. Beta components may receive changes that are not backwards compatible, so review the component changelog before upgrading to a new version. Feedback on functionality, and confirmation that actions work against a live account, is encouraged.
:::

[CrowdStrike](https://www.crowdstrike.com/en-us/) is an AI-native cybersecurity platform whose Falcon product provides endpoint detection and response, threat intelligence, vulnerability management, and remote host investigation.
This component allows managing hosts and host groups, triaging alerts, maintaining custom indicators of compromise, reviewing Spotlight vulnerabilities, running Real Time Response commands, and searching CrowdStrike Intelligence.

## API Documentation

This component was built using the [CrowdStrike Falcon API Reference](https://developer.crowdstrike.com/api-reference/overview/).

## Connections

### API Client Credentials {#apiclientcredentials}

Authenticate with an API client ID and secret, with optional MSSP member CID scoping

To authenticate with CrowdStrike Falcon, an API client ID and secret are required, along with the regional cloud the Falcon tenant belongs to.

This connection exchanges the credentials for an access token within the component. Use it when a managed service provider parent tenant needs to act on behalf of a member customer, which the OAuth 2.0 connection cannot express.

#### Prerequisites

- A CrowdStrike Falcon subscription
- A user with the Falcon Administrator role, which is required to create API clients
- Knowledge of which regional Falcon cloud the tenant belongs to
- For managed service provider use, a parent customer ID with Falcon Flight Control and the customer ID of the member tenant

#### Setup Steps

1. Log in to the Falcon console
2. Go to **Support and resources**, then **API clients and keys**
3. Select **Create API client** and give the client a name and description. See [Falcon API credentials](https://developer.crowdstrike.com/falcon-mcp/getting-started/credentials/) for the steps
4. Grant the API scopes the flow needs. Scopes are granted per client here rather than requested at sign-in. Grant **Read** for actions that only retrieve data and **Write** for actions that change it:
   - Hosts and host group actions require **Hosts** and **Host groups**
   - Alert actions require **Alerts**
   - Custom indicator actions require **IOC Manager APIs** or **IOCs (Indicators of Compromise)**
   - Vulnerability actions require **Spotlight vulnerabilities**
   - Real Time Response actions require **Real time response**
   - Threat intelligence actions require **Actors (Falcon Intelligence)**, **Indicators (Falcon Intelligence)**, and **Reports (Falcon Intelligence)**
5. Select **Create**. The client secret is displayed once and cannot be retrieved later, so record it before closing the dialog

#### Configure the Connection

- Select the **Falcon Cloud Region** matching the tenant. Requests sent to the wrong region fail authentication rather than redirecting
- Enter the **Client ID** shown on the API clients page
- Enter the **Client Secret** recorded when the client was created
- Leave **Member CID** empty to operate on the tenant that owns the API client. Managed service providers can enter a member customer ID to scope every request to that member tenant instead

#### Notes

- Access tokens are valid for 30 minutes. A token is obtained per execution rather than cached between them
- **Member CID** requires the API client to belong to a parent tenant with Falcon Flight Control. Supplying a member customer ID from a tenant without that entitlement causes authentication to fail
- If an action fails with an authorization error while the credentials are correct, the API client is most likely missing a scope. Add the scope in the Falcon console and retry

| Input               | Comments                                                                                                                                                                                                                      | Default                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Falcon Cloud Region | The regional cloud the Falcon tenant lives in. Requests sent to another region fail authentication rather than redirecting.                                                                                                   | https://api.crowdstrike.com |
| Client ID           | The API client ID. Create one in the Falcon console under Support and resources, API clients and keys. See [Falcon API credentials](https://developer.crowdstrike.com/falcon-mcp/getting-started/credentials/) for the steps. |                             |
| Client Secret       | The API client secret. Shown only once, when the API client is created.                                                                                                                                                       |                             |
| Member CID          | For MSSP parent tenants only. Scopes the issued token to act on behalf of this member customer ID (the CID of a member tenant managed through Falcon Flight Control). Leave empty to operate on the parent tenant.            |                             |

### OAuth 2.0 Client Credentials {#oauth2clientcredentials}

Authenticate with an API client using the OAuth 2.0 client credentials flow

To authenticate with CrowdStrike Falcon, an API client ID and secret are required, along with the regional cloud the Falcon tenant belongs to.

This connection uses the OAuth 2.0 client credentials flow. Token exchange and renewal are handled automatically, and the connection reports its health so an expired or revoked API client surfaces without waiting for an action to fail.

#### Prerequisites

- A CrowdStrike Falcon subscription
- A user with the Falcon Administrator role, which is required to create API clients
- Knowledge of which regional Falcon cloud the tenant belongs to

#### Setup Steps

1. Log in to the Falcon console
2. Go to **Support and resources**, then **API clients and keys**
3. Select **Create API client** and give the client a name and description. See [Falcon API credentials](https://developer.crowdstrike.com/falcon-mcp/getting-started/credentials/) for the steps
4. Grant the API scopes the flow needs. Scopes are granted per client here rather than requested at sign-in, so a client can only ever do what is selected on this screen. Grant **Read** for actions that only retrieve data and **Write** for actions that change it:
   - Hosts and host group actions require **Hosts** and **Host groups**
   - Alert actions require **Alerts**
   - Custom indicator actions require **IOC Manager APIs** or **IOCs (Indicators of Compromise)**
   - Vulnerability actions require **Spotlight vulnerabilities**
   - Real Time Response actions require **Real time response**
   - Threat intelligence actions require **Actors (Falcon Intelligence)**, **Indicators (Falcon Intelligence)**, and **Reports (Falcon Intelligence)**
5. Select **Create**. The client secret is displayed once and cannot be retrieved later, so record it before closing the dialog

#### Configure the Connection

- Select the **Falcon Cloud Region** matching the tenant. Requests sent to the wrong region fail authentication rather than redirecting
- Enter the **Client ID** shown on the API clients page
- Enter the **Client Secret** recorded when the client was created

#### Notes

- Access tokens are valid for 30 minutes and are renewed automatically
- If an action fails with an authorization error while the credentials are correct, the API client is most likely missing a scope. Add the scope in the Falcon console and retry; the client does not need to be recreated
- This connection cannot act on behalf of a member tenant. Managed service providers that need to reach a member customer ID should use the API client connection instead

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input               | Comments                                                                                                                                                                                                                      | Default                                  |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Falcon Cloud Region | The regional cloud the Falcon tenant lives in. Requests sent to another region fail authentication rather than redirecting.                                                                                                   | https://api.crowdstrike.com/oauth2/token |
| Client ID           | The API client ID. Create one in the Falcon console under Support and resources, API clients and keys. See [Falcon API credentials](https://developer.crowdstrike.com/falcon-mcp/getting-started/credentials/) for the steps. |                                          |
| Client Secret       | The API client secret. Shown only once, when the API client is created.                                                                                                                                                       |                                          |

## Triggers

### New or Updated Alerts {#neworupdatedalerts}

Retrieves existing and ongoing alerts from CrowdStrike Falcon. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                  | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           | The CrowdStrike Falcon connection to use.                                                                                                                                                                                                                                 |         |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the visibility filters. |         |
| Filter               | An additional FQL expression combined with the timestamp watermark, narrowing which records are emitted.                                                                                                                                                                  |         |
| Include Hidden       | When true, includes alerts that have been hidden from the console.                                                                                                                                                                                                        | false   |
| Show New Records     | When enabled, records created since the previous execution are included in the trigger output.                                                                                                                                                                            | true    |
| Show Updated Records | When enabled, records that already existed and were modified since the previous execution are included in the trigger output.                                                                                                                                             | true    |
| Records Per Poll     | The maximum number of records fetched per execution, from 1 to 10000. Records already emitted at the previous watermark are excluded after the fetch, so an execution can yield fewer than this. Records beyond it are picked up by the next execution.                   | 100     |

## Actions

### Check RTR Command Status {#checkcommandstatus}

Collect the output of a Real Time Response command that was submitted earlier

| Input            | Comments                                                                                                                           | Default |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection       | The CrowdStrike Falcon connection to use.                                                                                          |         |
| Cloud Request ID | The identifier returned when the command was submitted. RTR commands run asynchronously, so results are collected with this value. |         |
| Sequence ID      | The chunk of command output to retrieve. Long output is returned in sequence, starting at zero.                                    | 0       |

### Contain Host {#containhost}

Network contain hosts so they can only reach the CrowdStrike cloud

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Create Custom Indicator {#createioc}

Add a custom indicator of compromise that the sensor will detect or block

| Input                      | Comments                                                                                                                                                           | Default         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection                 | The CrowdStrike Falcon connection to use.                                                                                                                          |                 |
| Type                       | The kind of artifact the indicator matches on.                                                                                                                     |                 |
| Value                      | The artifact to match. Its format must correspond to the selected type, such as a 64 character digest for sha256.                                                  |                 |
| Platforms                  | The operating systems the indicator applies to.                                                                                                                    | <code>[]</code> |
| Action                     | What the sensor does when the indicator matches. Detect, Prevent, and Prevent No UI require a severity.                                                            | detect          |
| Severity                   | The severity recorded on matches. Required when the action is Detect, Prevent, or Prevent No UI.                                                                   |                 |
| Description                | A description explaining why the indicator exists.                                                                                                                 |                 |
| Filename                   | A filename recorded alongside the indicator for analyst context.                                                                                                   |                 |
| Apply Globally             | When true, the indicator applies to every host in the tenant. Set to false to restrict it to the selected host groups.                                             | true            |
| Host Groups                | The host groups the indicator is restricted to. Select them from the list, or enter group IDs. Required when Apply Globally is false, and ignored when it is true. | <code>[]</code> |
| Expiration                 | An RFC 3339 timestamp after which the indicator stops matching. Omit for an indicator that never expires.                                                          |                 |
| Request Options            | An audit comment and request-level flags applied alongside the change.                                                                                             |                 |
| Comment                    | An audit comment recorded against the change.                                                                                                                      |                 |
| Run Retroactive Detections | When true, evaluates the indicator against historical telemetry as well as future activity.                                                                        | false           |
| Ignore Warnings            | When true, accepts indicators that the API flags as risky, such as a hash belonging to a common system file.                                                       | false           |

### Create Host Group {#createhostgroup}

Create a static or dynamic host group

| Input           | Comments                                                                                                                                                   | Default |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection      | The CrowdStrike Falcon connection to use.                                                                                                                  |         |
| Name            | The display name shown for the group in the Falcon console.                                                                                                |         |
| Group Type      | Static groups hold an explicit list of hosts. Dynamic groups derive membership from an assignment rule. This cannot be changed after the group is created. | static  |
| Description     | A description of what the host group contains.                                                                                                             |         |
| Assignment Rule | An FQL expression defining membership. Required for dynamic groups and ignored for static groups.                                                          |         |

### Delete Custom Indicators {#deleteioc}

Permanently remove custom indicators of compromise

| Input         | Comments                                                | Default         |
| ------------- | ------------------------------------------------------- | --------------- |
| Connection    | The CrowdStrike Falcon connection to use.               |                 |
| Indicator IDs | The identifiers of the custom indicators to operate on. | <code>[]</code> |
| Comment       | An audit comment recorded against the change.           |                 |

### Delete Host Group {#deletehostgroup}

Permanently delete host groups

| Input          | Comments                                                                                                                     | Default         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection     | The CrowdStrike Falcon connection to use.                                                                                    |                 |
| Host Group IDs | The host groups to operate on. Select them from the list, or enter group IDs returned as the `id` field by List Host Groups. | <code>[]</code> |

### Delete RTR Session {#deletesession}

Close a Real Time Response session on a host

| Input      | Comments                                                                           | Default |
| ---------- | ---------------------------------------------------------------------------------- | ------- |
| Connection | The CrowdStrike Falcon connection to use.                                          |         |
| Session ID | The Real Time Response session to run against, returned by Initialize RTR Session. |         |

### Execute RTR Command {#executecommand}

Run a read-only Real Time Response command in an open session

| Input          | Comments                                                                                         | Default |
| -------------- | ------------------------------------------------------------------------------------------------ | ------- |
| Connection     | The CrowdStrike Falcon connection to use.                                                        |         |
| Session ID     | The Real Time Response session to run against, returned by Initialize RTR Session.               |         |
| Base Command   | The RTR command to run, such as ls, ps, or cat. Must match the first word of the command string. |         |
| Command String | The full command including its arguments. The first word must equal the base command.            |         |

### Get Alerts {#getalerts}

Retrieve the full records for specific alerts

| Input      | Comments                                                                                      | Default         |
| ---------- | --------------------------------------------------------------------------------------------- | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                     |                 |
| Alert IDs  | The composite identifiers of the alerts, returned as the `composite_id` field by List Alerts. | <code>[]</code> |

### Get Custom Indicators {#getioc}

Retrieve the full records for specific custom indicators

| Input         | Comments                                                | Default         |
| ------------- | ------------------------------------------------------- | --------------- |
| Connection    | The CrowdStrike Falcon connection to use.               |                 |
| Indicator IDs | The identifiers of the custom indicators to operate on. | <code>[]</code> |

### Get Host Details {#gethostdetails}

Retrieve the full device records for specific hosts

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Get Host Group {#gethostgroup}

Retrieve the full records for specific host groups

| Input          | Comments                                                                                                                     | Default         |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection     | The CrowdStrike Falcon connection to use.                                                                                    |                 |
| Host Group IDs | The host groups to operate on. Select them from the list, or enter group IDs returned as the `id` field by List Host Groups. | <code>[]</code> |

### Get Host Online State {#gethostonlinestate}

Check whether hosts are currently online, offline, or unknown

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Get Indicator Device Count {#getiocdevicecount}

Return how many hosts in the tenant have observed a given indicator

| Input      | Comments                                                                                                          | Default |
| ---------- | ----------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                         |         |
| Type       | The kind of artifact the indicator matches on.                                                                    |         |
| Value      | The artifact to match. Its format must correspond to the selected type, such as a 64 character digest for sha256. |         |

### Get Remediations {#getremediations}

Retrieve the remediation steps referenced by Spotlight vulnerability records

| Input           | Comments                                                                                                       | Default         |
| --------------- | -------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection      | The CrowdStrike Falcon connection to use.                                                                      |                 |
| Remediation IDs | The identifiers of the remediations to retrieve, referenced by the `remediation.ids` field of a vulnerability. | <code>[]</code> |

### Get Vulnerabilities {#getvulnerabilities}

Retrieve the full records for specific Spotlight vulnerabilities

| Input             | Comments                                                            | Default         |
| ----------------- | ------------------------------------------------------------------- | --------------- |
| Connection        | The CrowdStrike Falcon connection to use.                           |                 |
| Vulnerability IDs | The identifiers of the Spotlight vulnerability records to retrieve. | <code>[]</code> |

### Hide Host {#hidehost}

Remove hosts from the Falcon console without uninstalling the sensor

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Initialize RTR Session {#initsession}

Open a Real Time Response session against a host

| Input            | Comments                                                                                                                        | Default |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection       | The CrowdStrike Falcon connection to use.                                                                                       |         |
| Host ID          | The host to operate on. Select one from the list, or enter the Falcon agent ID returned as the `device_id` field by List Hosts. |         |
| Queue If Offline | When true, queues the session for up to seven days so it runs once the host next comes online.                                  | false   |

### Lift Host Containment {#lifthostcontainment}

Restore normal network access to contained hosts

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### List Alerts {#listalerts}

Search for alerts and return their full records

| Input          | Comments                                                                                                                                                                                                                                                         | Default |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The CrowdStrike Falcon connection to use.                                                                                                                                                                                                                        |         |
| Fetch All      | When true, automatically fetches all pages of results using pagination. Stops at the first 10,000 alerts the query matches, which is as deep as Falcon pages alerts. The response's total reports the full count; narrow the filter to reach alerts past 10,000. | false   |
| Filter         | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                                                                                                  |         |
| Query          | A free text search across the record body. Use alongside or instead of an FQL filter.                                                                                                                                                                            |         |
| Pagination     | Page-size and offset controls for paging through results.                                                                                                                                                                                                        |         |
| Limit          | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                                                                                                 |         |
| Offset         | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                                                                                                             |         |
| Sort           | An FQL sort expression, written as a property name and an ordering direction separated by a pipe.                                                                                                                                                                |         |
| Include Hidden | When true, includes alerts that have been hidden from the console.                                                                                                                                                                                               | false   |

### List Custom Indicators {#listiocs}

Search the custom indicator of compromise list and return full records

| Input      | Comments                                                                                                                                                                           | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false   |
| Filter     | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |         |
| Pagination | Cursor and page-size controls for paging through results.                                                                                                                          |         |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |         |
| After      | A pagination token returned in the previous response. Leave empty to start from the first page.                                                                                    |         |
| Sort       | An FQL sort expression, written as a property name followed by an ordering direction.                                                                                              |         |

### List Host Group Members {#listhostgroupmembers}

Return the full device records of the hosts in a host group

| Input         | Comments                                                                                                                                                                           | Default |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection    | The CrowdStrike Falcon connection to use.                                                                                                                                          |         |
| Host Group ID | The host group to operate on. Select one from the list, or enter the group ID returned as the `id` field by List Host Groups.                                                      |         |
| Fetch All     | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false   |
| Filter        | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |         |
| Pagination    | Page-size and offset controls for paging through results.                                                                                                                          |         |
| Limit         | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |         |
| Offset        | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                               |         |
| Sort          | An FQL sort expression, written as a property name followed by an ordering direction.                                                                                              |         |

### List Host Groups {#listhostgroups}

Search for host groups and return their full records

| Input      | Comments                                                                                                                                                                           | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false   |
| Filter     | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |         |
| Pagination | Page-size and offset controls for paging through results.                                                                                                                          |         |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |         |
| Offset     | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                               |         |
| Sort       | An FQL sort expression, written as a property name followed by an ordering direction.                                                                                              |         |

### List Hosts {#listhosts}

Search for hosts and return their full device records

| Input      | Comments                                                                                                                                                                           | Default         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |                 |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false           |
| Filter     | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |                 |
| Pagination | Cursor and page-size controls for paging through results.                                                                                                                          |                 |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |                 |
| Offset     | The next value from the previous response's pagination metadata. Leave empty to start from the first page.                                                                         |                 |
| Sort       | An FQL sort expression, written as a property name followed by an ordering direction.                                                                                              |                 |
| Fields     | Limits the returned device record to these properties. Omit to return the full record.                                                                                             | <code>[]</code> |

### List RTR Session Files {#listsessionfiles}

List the files that have been extracted from a host during a Real Time Response session

| Input      | Comments                                                                           | Default |
| ---------- | ---------------------------------------------------------------------------------- | ------- |
| Connection | The CrowdStrike Falcon connection to use.                                          |         |
| Session ID | The Real Time Response session to run against, returned by Initialize RTR Session. |         |

### List Vulnerabilities {#listvulnerabilities}

Search Spotlight vulnerability records and return their full details

| Input      | Comments                                                                                                                                                                           | Default         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |                 |
| Filter     | A Falcon Query Language (FQL) expression limiting which vulnerabilities are returned. Spotlight rejects an unfiltered query, so this is required.                                  |                 |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false           |
| Pagination | Cursor and page-size controls for paging through results.                                                                                                                          |                 |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |                 |
| After      | A pagination token returned in the previous response. Leave empty to start from the first page.                                                                                    |                 |
| Sort       | An FQL sort expression, written as a property name and an ordering direction separated by a pipe.                                                                                  |                 |
| Facets     | Additional detail blocks to include with each vulnerability, such as cve, host_info, or remediation.                                                                               | <code>[]</code> |

### Manage Host Group Members {#managehostgroupmembers}

Add hosts to or remove hosts from a static host group

| Input         | Comments                                                                                                                       | Default         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection    | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host Group ID | The host group to operate on. Select one from the list, or enter the group ID returned as the `id` field by List Host Groups.  |                 |
| Action        | Whether to add the hosts to the group or remove them from it.                                                                  | add-hosts       |
| Host IDs      | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Raw Request {#rawrequest}

Send a raw HTTP request to the CrowdStrike Falcon API

| Input                   | Comments                                                                                                                                                                                         | Default         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection              | The CrowdStrike Falcon connection to use.                                                                                                                                                        |                 |
| URL                     | The path only, such as /devices/queries/devices/v1. The regional base URL from the connection is prepended.                                                                                      |                 |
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

### Search Threat Intel Actors {#searchintelactors}

Search CrowdStrike Intelligence for tracked adversaries and their attributes

| Input      | Comments                                                                                                                                                                           | Default         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |                 |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false           |
| Filter     | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |                 |
| Query      | A free text search across the record body. Use alongside or instead of an FQL filter.                                                                                              |                 |
| Pagination | Page-size and offset controls for paging through results.                                                                                                                          |                 |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |                 |
| Offset     | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                               |                 |
| Sort       | An FQL sort expression, written as a property name and an ordering direction separated by a pipe.                                                                                  |                 |
| Fields     | Limits the returned records to these properties. Use **full** for the complete record, or **basic** for a summary.                                                                 | <code>[]</code> |

### Search Threat Intel Indicators {#searchintelindicators}

Search CrowdStrike Intelligence for indicators and their related actors and malware

| Input             | Comments                                                                                                                                                                           | Default |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection        | The CrowdStrike Falcon connection to use.                                                                                                                                          |         |
| Fetch All         | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false   |
| Filter            | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |         |
| Query             | A free text search across the record body. Use alongside or instead of an FQL filter.                                                                                              |         |
| Pagination        | Page-size and offset controls for paging through results.                                                                                                                          |         |
| Limit             | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |         |
| Offset            | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                               |         |
| Sort              | An FQL sort expression, written as a property name and an ordering direction separated by a pipe.                                                                                  |         |
| Include Deleted   | When true, includes indicators that have been retired.                                                                                                                             | false   |
| Include Relations | When true, includes the related actors, malware families, and reports for each indicator.                                                                                          | true    |

### Search Threat Intel Reports {#searchintelreports}

Search CrowdStrike Intelligence for published finished intelligence reports

| Input      | Comments                                                                                                                                                                           | Default         |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                                                                          |                 |
| Fetch All  | When true, automatically fetches all pages of results using pagination. Large Falcon tenants hold hundreds of thousands of records, so leave this off unless the filter is narrow. | false           |
| Filter     | A Falcon Query Language (FQL) expression limiting which records are returned. Omit to return everything the API client can see.                                                    |                 |
| Query      | A free text search across the record body. Use alongside or instead of an FQL filter.                                                                                              |                 |
| Pagination | Page-size and offset controls for paging through results.                                                                                                                          |                 |
| Limit      | The maximum number of records to return per page. The API default applies when omitted, and each resource caps the page size at its own maximum.                                   |                 |
| Offset     | The number of records to skip before returning results. Use with Limit to page through a result set.                                                                               |                 |
| Sort       | An FQL sort expression, written as a property name and an ordering direction separated by a pipe.                                                                                  |                 |
| Fields     | Limits the returned records to these properties. Use **full** for the complete record, or **basic** for a summary.                                                                 | <code>[]</code> |

### Unhide Host {#unhidehost}

Restore previously hidden hosts to the Falcon console

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |

### Update Alerts {#updatealerts}

Change the status, assignee, visibility, or comments on alerts

| Input               | Comments                                                                                                                           | Default         |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection          | The CrowdStrike Falcon connection to use.                                                                                          |                 |
| Alert IDs           | The composite identifiers of the alerts, returned as the `composite_id` field by List Alerts.                                      | <code>[]</code> |
| Status              | The triage status to set on the alerts.                                                                                            |                 |
| Assign To User UUID | The UUID of the Falcon user to assign the alerts to. Ignored when Unassign is true. Leave empty to leave the assignment unchanged. |                 |
| Unassign            | When true, removes the current assignee from the alerts. Takes precedence over Assign To User UUID when both are supplied.         | false           |
| Comment             | A comment to record against the alerts alongside the update.                                                                       |                 |
| Show In UI          | Controls whether the alerts are visible in the Falcon console. Leave empty to keep the current visibility.                         |                 |

### Update Custom Indicators {#updateioc}

Change the action, severity, description, or expiration of custom indicators

| Input                      | Comments                                                                                                                                        | Default         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection                 | The CrowdStrike Falcon connection to use.                                                                                                       |                 |
| Indicator IDs              | The identifiers of the custom indicators to operate on.                                                                                         | <code>[]</code> |
| Action                     | What the sensor does when the indicator matches. Leave empty to keep the current action. Detect, Prevent, and Prevent No UI require a severity. |                 |
| Severity                   | The severity recorded on matches. Required when the action is Detect, Prevent, or Prevent No UI.                                                |                 |
| Description                | A description explaining why the indicator exists.                                                                                              |                 |
| Expiration                 | An RFC 3339 timestamp after which the indicator stops matching. Omit for an indicator that never expires.                                       |                 |
| Request Options            | An audit comment and request-level flags applied alongside the change.                                                                          |                 |
| Comment                    | An audit comment recorded against the change.                                                                                                   |                 |
| Run Retroactive Detections | When true, evaluates the indicator against historical telemetry as well as future activity.                                                     | false           |
| Ignore Warnings            | When true, accepts indicators that the API flags as risky, such as a hash belonging to a common system file.                                    | false           |

### Update Host Group {#updatehostgroup}

Change the name, description, or assignment rule of a host group

| Input           | Comments                                                                                                                      | Default |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection      | The CrowdStrike Falcon connection to use.                                                                                     |         |
| Host Group ID   | The host group to operate on. Select one from the list, or enter the group ID returned as the `id` field by List Host Groups. |         |
| Name            | The display name shown for the group in the Falcon console.                                                                   |         |
| Description     | A description of what the host group contains.                                                                                |         |
| Assignment Rule | An FQL expression defining membership. Required for dynamic groups and ignored for static groups.                             |         |

### Update Host Tags {#updatehosttags}

Add or remove Falcon grouping tags on hosts

| Input      | Comments                                                                                                                       | Default         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------- |
| Connection | The CrowdStrike Falcon connection to use.                                                                                      |                 |
| Host IDs   | The hosts to operate on. Select them from the list, or enter Falcon agent IDs returned as the `device_id` field by List Hosts. | <code>[]</code> |
| Action     | Whether to add the tags to the hosts or remove them.                                                                           | add             |
| Tags       | The grouping tags to apply or remove. The FalconGroupingTags/ prefix is added automatically when omitted.                      | <code>[]</code> |
