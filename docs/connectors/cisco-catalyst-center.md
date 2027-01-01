---
title: Cisco Catalyst Center (Beta) Connector
sidebar_label: Cisco Catalyst Center (Beta)
description: Manage network devices, sites, tags, and configuration templates in Cisco Catalyst Center, receive event notifications with a webhook trigger, and detect new assurance issues with a polling trigger.
---

![Cisco Catalyst Center (Beta)](./assets/cisco-catalyst-center.png#connector-icon)
:::note[Beta Component]
This component is a work in progress and has not yet been verified against a live Cisco Catalyst Center account. It was built to current component standards and tested against mocked API responses to deliver the highest quality possible without live access. Beta components may receive changes that are not backwards compatible, so review the component changelog before upgrading to a new version. Feedback on functionality, and confirmation that actions work against a live account, is encouraged.
:::

[Cisco Catalyst Center](https://developer.cisco.com/docs/catalyst-center/) (formerly Cisco DNA Center) is a network management and automation platform for enterprise networks, providing device inventory, site hierarchy, configuration templates, and assurance monitoring.
This component allows managing the device inventory, site hierarchy, tags, discovery jobs, and configuration templates, and reading client, network, and assurance health through the Catalyst Center Intent API.

## API Documentation

This component was built using the following API references:

- [Catalyst Center Platform APIs](https://developer.cisco.com/docs/catalyst-center/) for the Intent API surface
- [Authentication](https://developer.cisco.com/docs/catalyst-center/authentication/) for the token exchange flow
- [Asynchronous APIs](https://developer.cisco.com/docs/catalyst-center/asynchronous-api/) for the task-based response pattern

## Working With Asynchronous Operations

Most write operations in Catalyst Center are asynchronous. Cisco is explicit that an accepted request does not mean the work succeeded, so a flow that treats the write action's response as the outcome will report success for operations that actually failed.

Resolve the outcome with the matching status action:

| Operation                                                                                                           | Returns            | Resolve with                       |
| ------------------------------------------------------------------------------------------------------------------- | ------------------ | ---------------------------------- |
| Add, delete, or resync a device; start or delete a discovery; create a tag; add tag members; run read-only commands | A task ID          | **Get Task**                       |
| Create a site, delete a site, assign devices to a site                                                              | An execution ID    | **Get Execution Status**           |
| Deploy a template                                                                                                   | A deployment ID    | **Get Template Deployment Status** |
| Initiate a path trace                                                                                               | A flow analysis ID | **Get Path Trace**                 |

A task is finished once `endTime` is present. `isError` then reports whether it succeeded, and `failureReason` carries the cause when it did not.

## Pagination

List actions expose **Fetch All** alongside **Offset** and **Limit**. Catalyst Center numbers records from 1 rather than 0, so the first record sits at offset 1. Most inventory endpoints accept a limit up to 500, but **Get Site Health** caps its limit at 50 and accepts only page-boundary offsets, meaning a multiple of the limit plus one.

## Connections

### Basic Authentication {#ciscocatalystcenterbasicauth}

Authenticate to a Catalyst Center appliance with a username and password, directly or through an on-premise agent.

To authenticate with Cisco Catalyst Center, a username, a password, and the appliance's base URL are required. The component exchanges those credentials for a session token that is valid for one hour, and refreshes it automatically.

#### Prerequisites

- A reachable Cisco Catalyst Center (formerly Cisco DNA Center) appliance
- A Catalyst Center user account whose role grants API access. `OBSERVER-ROLE` is sufficient for the read actions; write actions such as adding a device, creating a site, or deploying a template require `NETWORK-ADMIN-ROLE` or `SUPER-ADMIN-ROLE`
- Network access from the platform to the appliance over HTTPS, or an on-prem agent inside the appliance's private network (see On-Prem Connections below)

#### Setup Steps

1. Log in to the Catalyst Center web UI and confirm the intended account can sign in
2. Note the address used to reach the UI. That same address is the API base URL, for example `https://catalyst.example.com`
3. Confirm the account's role under **System > Users & Roles**. Choose the least privileged role that covers the actions the integration uses
4. Check whether the appliance presents a certificate the environment trusts. Catalyst Center appliances commonly ship with a self-signed certificate

#### Configure the Connection

- Enter the **Base URL** of the appliance, without a trailing path
- Enter the **Username** and **Password** of the Catalyst Center account
- Turn on **Ignore SSL Errors** only if the appliance presents a certificate that cannot be verified. Leaving it off is strongly preferred, because disabling verification removes protection against an intercepted connection. The better fix is to install a trusted certificate on the appliance

### On-Prem Connections

To reach a Catalyst Center appliance on a private network, route this connection through the on-prem agent. The agent runs inside the network and makes only outbound connections (ports 22 and 443), so no inbound firewall ports need to be opened and the appliance does not need to be exposed to the internet.

1. Install the on-prem agent on a machine with Docker inside the private network that can reach the appliance. Set **APP_HOST** to the appliance's hostname or IP address and **APP_PORT** to its HTTPS port (usually `443`). `localhost` and `127.0.0.1` refer to the agent's own container, so for a service on the same machine use `host.docker.internal`
2. In the integration's config wizard, open this connection and select **Allow On-Prem Connections**
3. When configuring the instance, turn on **Use On-Prem Connection** and select the on-prem agent's connection
4. Enter the appliance's own address in **Base URL**, such as `https://catalyst.internal.example.com`, not the agent's address. Requests travel through the agent, but the TLS certificate is validated against this URL's hostname
5. If the appliance's certificate cannot be verified, for example because it is self-signed, turn on **Ignore SSL Errors**. It applies through the agent exactly as it does on a direct connection

| Input             | Comments                                                                                                                                                                                                                                                                                    | Default |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Base URL          | The HTTPS address of the Catalyst Center appliance, without a trailing path. This is the same address used to reach the web UI.                                                                                                                                                             |         |
| Username          | The Catalyst Center username. The account needs a role with API access, such as NETWORK-ADMIN-ROLE or OBSERVER-ROLE.                                                                                                                                                                        |         |
| Password          | The password for the Catalyst Center username. It is exchanged for a session token that is valid for one hour, as described in [Catalyst Center authentication](https://developer.cisco.com/docs/catalyst-center/authentication/).                                                          |         |
| Ignore SSL Errors | When true, skips TLS certificate verification. Catalyst Center appliances often ship with a self-signed certificate. Leave this off unless the appliance presents a certificate that cannot be verified, since disabling verification removes protection against an intercepted connection. | false   |

## Triggers

### New Assurance Issues {#pollissues}

Retrieves existing and new assurance issues for a specified Catalyst Center site (or all sites, if omitted). Load history once, check for new issues on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                           | Default |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Cisco Catalyst Center connection to use.                                                                                                                                                                                                       |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each issue that first occurred on or after this date once. |         |
| Site ID        | Emit only issues raised at this site UUID.                                                                                                                                                                                                         |         |
| Priority       | Emit only issues at this priority.                                                                                                                                                                                                                 |         |
| Issue Status   | Emit only issues in this state.                                                                                                                                                                                                                    | active  |

### Webhook {#catalystcenterwebhook}

Receive events pushed from Catalyst Center. Catalyst Center does not sign webhook payloads, so authenticity is established with a shared secret sent on a custom header, configured on the webhook destination in Catalyst Center.

| Input              | Comments                                                                                                                                                                                                                                                                                                                           | Default         |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Secret Header Name | The name of the custom header Catalyst Center sends with each webhook. Configure the same header on the webhook destination in Catalyst Center under Platform, Developer Toolkit, Event Notifications.                                                                                                                             | X-Webhook-Token |
| Secret Value       | The value the secret header must carry for the request to be accepted. Catalyst Center does not sign webhook payloads, so this shared secret is the only way to confirm a request came from the appliance. Leave both fields blank to accept every request, which is appropriate only when the webhook URL is otherwise protected. |                 |

## Actions

### Add Members to Tag {#addmemberstotag}

Add devices or interfaces to a tag. Catalyst Center runs this asynchronously and returns a task ID.

| Input       | Comments                                                                                                          | Default         |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection  | The Cisco Catalyst Center connection to use.                                                                      |                 |
| Tag ID      | The UUID of the tag.                                                                                              |                 |
| Member Type | The kind of entity the tag members are. Catalyst Center requires this on both reading and writing tag membership. |                 |
| Member IDs  | The UUIDs of the entities to add to the tag. Every ID must be of the selected member type.                        | <code>[]</code> |

### Add Network Device {#addnetworkdevice}

Add a device to the Catalyst Center inventory. Catalyst Center runs this asynchronously and returns a task ID; poll Get Task with that ID to learn whether the device was onboarded.

| Input                     | Comments                                                                                                                             | Default        |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| Connection                | The Cisco Catalyst Center connection to use.                                                                                         |                |
| IP Address                | The management IP address of the network device.                                                                                     |                |
| Device Type               | The category of device being added. Defaults to Network Device, which covers routers, switches, and wireless controllers.            | NETWORK_DEVICE |
| CLI Credentials           | Credentials used to reach the device's command line. Required when the device type is Network Device or Compute Device.              |                |
| Username                  | The username Catalyst Center uses to log in to the device CLI.                                                                       |                |
| Password                  | The password for the CLI username.                                                                                                   |                |
| Enable Password           | The privileged EXEC (enable) password, when the device requires one to reach configuration mode.                                     |                |
| Transport                 | The protocol used to reach the device CLI. Must be SSH when a Netconf port is set.                                                   |                |
| SNMP Credentials          | SNMP settings used to poll the device. Provide the community strings for SNMPv2, or the user, protocols, and passphrases for SNMPv3. |                |
| SNMPv2                    | Poll with SNMPv2 community strings. Supply at least one community string.                                                            |                |
| Read Community            | The SNMP read-only community string.                                                                                                 |                |
| Write Community           | The SNMP read-write community string.                                                                                                |                |
| Retries                   | The number of times to retry a failed SNMP poll.                                                                                     |                |
| Timeout                   | How long to wait for an SNMP response, in seconds.                                                                                   |                |
| SNMPv3                    | Poll with an SNMPv3 user. The security level decides which protocol and passphrase fields apply.                                     |                |
| Mode                      | The SNMPv3 security level.                                                                                                           |                |
| SNMPv3 Username           | The SNMPv3 user configured on the device, which Catalyst Center authenticates as.                                                    |                |
| SNMPv3 Auth Protocol      | The SNMPv3 authentication protocol, such as SHA. Required when the SNMP mode is Auth, No Priv or Auth, Priv.                         |                |
| SNMPv3 Auth Passphrase    | The SNMPv3 authentication passphrase. Required when the SNMP mode is Auth, No Priv or Auth, Priv.                                    |                |
| SNMPv3 Privacy Protocol   | The SNMPv3 privacy protocol, such as AES128. Required when the SNMP mode is Auth, Priv.                                              |                |
| SNMPv3 Privacy Passphrase | The SNMPv3 privacy passphrase. Required when the SNMP mode is Auth, Priv.                                                            |                |
| Retries                   | The number of times to retry a failed SNMP poll.                                                                                     |                |
| Timeout                   | How long to wait for an SNMP response, in seconds.                                                                                   |                |
| HTTP Credentials          | HTTP settings used to reach the device's management interface. Required when the device type is Compute Device.                      |                |
| Username                  | The username for the device's HTTP management interface.                                                                             |                |
| Password                  | The password for the HTTP username.                                                                                                  |                |
| Port                      | The port the device's HTTP management interface listens on.                                                                          |                |
| Use HTTPS                 | When true, reaches the management interface over HTTPS.                                                                              | true           |
| Netconf Port              | The Netconf port on the device. When set, the CLI transport must be SSH.                                                             |                |

### Assign Devices to Site {#assigndevicestosite}

Assign one or more devices to a site by management IP address. Catalyst Center runs this asynchronously and returns an execution ID; poll Get Execution Status with that ID to learn whether the assignment completed.

| Input               | Comments                                                          | Default         |
| ------------------- | ----------------------------------------------------------------- | --------------- |
| Connection          | The Cisco Catalyst Center connection to use.                      |                 |
| Site ID             | The UUID of the site.                                             |                 |
| Device IP Addresses | The management IP addresses of the devices to assign to the site. | <code>[]</code> |

### Count Network Devices {#countnetworkdevices}

Return how many devices in the inventory match the supplied filters, without retrieving the devices themselves.

| Input                     | Comments                                                                                                                | Default |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                | The Cisco Catalyst Center connection to use.                                                                            |         |
| Filters                   | Optional filters applied to the query. Every field is matched exactly, and fields left blank are not sent.              |         |
| Hostname                  | Return only devices with this hostname.                                                                                 |         |
| Management IP Address     | Return only the device with this management IP address.                                                                 |         |
| MAC Address               | Return only the device with this MAC address.                                                                           |         |
| Serial Number             | Return only the device with this serial number.                                                                         |         |
| Family                    | Return only devices in this product family.                                                                             |         |
| Series                    | Return only devices in this product series.                                                                             |         |
| Type                      | Return only devices of this model type.                                                                                 |         |
| Role                      | Return only devices assigned this topology role, such as ACCESS, DISTRIBUTION, CORE, or BORDER ROUTER.                  |         |
| Reachability Status       | Return only devices in this reachability state.                                                                         |         |
| Collection Status         | Return only devices whose last inventory collection ended in this state, such as Managed or Partial Collection Failure. |         |
| Software Version          | Return only devices running this software version.                                                                      |         |
| Software Type             | Return only devices running this software type.                                                                         |         |
| Platform ID               | Return only devices with this platform identifier.                                                                      |         |
| Location Name             | Return only devices assigned to this location.                                                                          |         |
| Associated WLC IP Address | Return only access points associated with the wireless controller at this IP address.                                   |         |
| Not Synced For Minutes    | Return only devices whose inventory has not been collected for at least this many minutes.                              |         |

### Create Site {#createsite}

Create an area, building, or floor in the Catalyst Center site hierarchy. Catalyst Center runs this asynchronously and returns an execution ID rather than a task ID; poll Get Execution Status with that ID to learn whether the site was created.

| Input                 | Comments                                                                                                                 | Default |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection            | The Cisco Catalyst Center connection to use.                                                                             |         |
| Site Details          | The type of site to create and the details that type requires.                                                           |         |
| Area                  | A logical grouping such as a region, campus, or city. Areas may contain other areas and buildings.                       |         |
| Area Name             | The name for the new area, which becomes the last segment of its hierarchy path.                                         |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| Building              | A physical building within an area. Buildings carry a street address and coordinates so they can be placed on a map.     |         |
| Building Name         | The name for the new building, which becomes the last segment of its hierarchy path.                                     |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| Address               | The street address of the building.                                                                                      |         |
| Latitude              | The latitude of the building, in decimal degrees.                                                                        |         |
| Longitude             | The longitude of the building, in decimal degrees.                                                                       |         |
| Country               | The country the building is located in.                                                                                  |         |
| Floor                 | A floor within a building. Floors carry dimensions and an RF model used to model wireless coverage.                      |         |
| Floor Name            | The name for the new floor, which becomes the last segment of its hierarchy path.                                        |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| RF Model              | The radio frequency model describing the floor's construction, which Catalyst Center uses to predict signal attenuation. |         |
| Width                 | The width of the floor, in feet.                                                                                         |         |
| Length                | The length of the floor, in feet.                                                                                        |         |
| Height                | The ceiling height of the floor, in feet.                                                                                |         |
| Floor Number          | The floor's number within the building.                                                                                  |         |

### Create Tag {#createtag}

Create a tag that devices and interfaces can be grouped under. Catalyst Center runs this asynchronously and returns a task ID.

| Input       | Comments                                                                                   | Default |
| ----------- | ------------------------------------------------------------------------------------------ | ------- |
| Connection  | The Cisco Catalyst Center connection to use.                                               |         |
| Name        | The name to give the tag, shown wherever the tag appears in the Catalyst Center inventory. |         |
| Description | A description of what the tag identifies.                                                  |         |

### Delete Discovery {#deletediscovery}

Delete a discovery job. Catalyst Center runs this asynchronously and returns a task ID.

| Input        | Comments                                                                                                                                                    | Default |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use.                                                                                                                |         |
| Discovery ID | The numeric identifier of the discovery job, returned when the job is started. Unlike most Catalyst Center identifiers this is a number rather than a UUID. |         |

### Delete Network Device {#deletenetworkdevice}

Remove a device from the Catalyst Center inventory. Catalyst Center runs this asynchronously and returns a task ID; poll Get Task with that ID to learn whether the device was removed.

| Input               | Comments                                                                                                                                           | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection          | The Cisco Catalyst Center connection to use.                                                                                                       |         |
| Device ID           | The UUID of the network device.                                                                                                                    |         |
| Clean Configuration | When true, Catalyst Center removes the provisioning configuration it pushed to the device before deleting it. Requires the device to be reachable. | false   |

### Delete Site {#deletesite}

Delete an area, building, or floor from the site hierarchy. Catalyst Center runs this asynchronously and returns an execution ID; poll Get Execution Status with that ID to learn whether the site was deleted.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| Site ID    | The UUID of the site.                        |         |

### Deploy Template {#deploytemplate}

Push a configuration template to one or more devices. Catalyst Center runs this asynchronously and returns a deployment ID; poll Get Template Deployment Status with that ID to learn whether the push succeeded.

| Input               | Comments                                                                                                                                                                   | Default |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection          | The Cisco Catalyst Center connection to use.                                                                                                                               |         |
| Template ID         | The UUID of the configuration template.                                                                                                                                    |         |
| Target Info         | The devices to deploy the template to, as an array of target objects. Each entry names the device by id and type and supplies the template's variable values under params. |         |
| Deployment Options  | Options that control composite-template handling and push behavior.                                                                                                        |         |
| Is Composite        | When true, deploys the template as a composite template that bundles member templates.                                                                                     | false   |
| Main Template ID    | The UUID of the parent versioned template, when deploying a specific version of a composite template.                                                                      |         |
| Force Push Template | When true, pushes the template even when Catalyst Center determines the device already carries the resulting configuration.                                                | false   |

### Get Client Detail {#getclientdetail}

Retrieve connection details, health scores, and onboarding history for a single client device.

| Input       | Comments                                                                                            | Default |
| ----------- | --------------------------------------------------------------------------------------------------- | ------- |
| Connection  | The Cisco Catalyst Center connection to use.                                                        |         |
| MAC Address | The MAC address of the client device, in xx:xx:xx:xx:xx:xx form.                                    |         |
| Timestamp   | The point in time to report on, as epoch milliseconds. Omit to report on the latest available data. |         |

### Get Client Enrichment Details {#getclientenrichmentdetails}

Retrieve a client's user details, the devices it is connected to, and the assurance issues affecting it.

| Input          | Comments                                                                                                                                       | Default |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Cisco Catalyst Center connection to use.                                                                                                   |         |
| Entity Type    | The kind of identifier supplied in Entity Value. Catalyst Center reads this from the entity_type request header rather than a query parameter. |         |
| Entity Value   | The identifier to look the client up by, matching the selected entity type. Catalyst Center reads this from the entity_value request header.   |         |
| Issue Category | When set, restricts the enrichment response to issues in this category.                                                                        |         |

### Get Client Health {#getclienthealth}

Retrieve overall client health scores, broken down by wired and wireless clients.

| Input      | Comments                                                                                            | Default |
| ---------- | --------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                        |         |
| Timestamp  | The point in time to report on, as epoch milliseconds. Omit to report on the latest available data. |         |

### Get Discovery {#getdiscovery}

Retrieve a discovery job's configuration and its current progress.

| Input        | Comments                                                                                                                                                    | Default |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use.                                                                                                                |         |
| Discovery ID | The numeric identifier of the discovery job, returned when the job is started. Unlike most Catalyst Center identifiers this is a number rather than a UUID. |         |

### Get Execution Status {#getexecutionstatus}

Retrieve the status of an asynchronous operation by its execution ID. Site create, site delete, and device-to-site assignment return an execution ID rather than a task ID, and must be resolved here rather than with Get Task.

| Input        | Comments                                                                                        | Default |
| ------------ | ----------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use.                                                    |         |
| Execution ID | The execution UUID Catalyst Center returned from a site or device-to-site assignment operation. |         |

### Get Interface {#getinterface}

Retrieve a single interface by its UUID.

| Input        | Comments                                     | Default |
| ------------ | -------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use. |         |
| Interface ID | The UUID of the interface.                   |         |

### Get Interface by IP Address {#getinterfacebyip}

Retrieve the interfaces that carry a given IP address.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| IP Address | The IP address assigned to the interface.    |         |

### Get Issue Enrichment Details {#getissueenrichmentdetails}

Retrieve the full details of an issue, including its impacted hosts and the actions Catalyst Center suggests to resolve it.

| Input        | Comments                                                                                                                                       | Default |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use.                                                                                                   |         |
| Entity Type  | The kind of identifier supplied in Entity Value. Catalyst Center reads this from the entity_type request header rather than a query parameter. |         |
| Entity Value | The identifier to look the issue up by, matching the selected entity type. Catalyst Center reads this from the entity_value request header.    |         |

### Get Network Device {#getnetworkdevice}

Retrieve a single device from the Catalyst Center inventory by its UUID.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| Device ID  | The UUID of the network device.              |         |

### Get Network Device by IP Address {#getnetworkdevicebyip}

Retrieve a device from the Catalyst Center inventory by its management IP address.

| Input      | Comments                                         | Default |
| ---------- | ------------------------------------------------ | ------- |
| Connection | The Cisco Catalyst Center connection to use.     |         |
| IP Address | The management IP address of the network device. |         |

### Get Network Device by Serial Number {#getnetworkdevicebyserialnumber}

Retrieve a device from the Catalyst Center inventory by its serial number.

| Input         | Comments                                                                                        | Default |
| ------------- | ----------------------------------------------------------------------------------------------- | ------- |
| Connection    | The Cisco Catalyst Center connection to use.                                                    |         |
| Serial Number | The chassis serial number to look the device up by. Catalyst Center matches the serial exactly. |         |

### Get Network Device Configuration {#getnetworkdeviceconfig}

Retrieve the running configuration Catalyst Center last collected from a device, as text.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| Device ID  | The UUID of the network device.              |         |

### Get Network Health {#getnetworkhealth}

Retrieve overall network health at a point in time, broken down by device category such as access, distribution, core, router, and wireless.

| Input      | Comments                                                                                            | Default |
| ---------- | --------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                        |         |
| Timestamp  | The point in time to report on, as epoch milliseconds. Omit to report on the latest available data. |         |

### Get Path Trace {#getpathtrace}

Retrieve the result of a path trace, including each hop along the path and any statistics that were requested.

| Input         | Comments                                                                                                                                            | Default |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection    | The Cisco Catalyst Center connection to use.                                                                                                        |         |
| Path Trace ID | The flow analysis ID returned by Initiate Path Trace. Path traces run asynchronously, so retrieve the result with this ID once the trace completes. |         |

### Get Site Health {#getsitehealth}

Retrieve overall health scores for sites, covering network device health, client health, and connectivity.

| Input      | Comments                                                                                                                                                   | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                                               |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                                             | false   |
| Pagination | Offset and page-size controls.                                                                                                                             |         |
| Offset     | The record to start from. This endpoint accepts only page boundaries, meaning a multiple of the limit plus one, such as 1, 26, or 51 when the limit is 25. |         |
| Limit      | The maximum number of sites to return per page. This endpoint caps the limit at 50 and defaults to 25, unlike the inventory endpoints which allow 500.     |         |
| Site Type  | Return health only for sites of this type. The site health endpoint reports on areas and buildings only.                                                   |         |
| Timestamp  | The point in time to report on, as epoch milliseconds. Omit to report on the latest available data.                                                        |         |

### Get Site Membership {#getsitemembership}

List the devices assigned to a site and to every site beneath it in the hierarchy.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| Site ID    | The UUID of the site.                        |         |

### Get Tag Members {#gettagmembers}

List the devices or interfaces that carry a given tag.

| Input       | Comments                                                                                                                                 | Default |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection  | The Cisco Catalyst Center connection to use.                                                                                             |         |
| Tag ID      | The UUID of the tag.                                                                                                                     |         |
| Member Type | The kind of entity the tag members are. Catalyst Center requires this on both reading and writing tag membership.                        |         |
| Fetch All   | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                           | false   |
| Pagination  | Offset and page-size controls.                                                                                                           |         |
| Offset      | The record to start from. Catalyst Center uses a one-based offset, so the first record is 1. Defaults to 1.                              |         |
| Limit       | The maximum number of records to return per page. Defaults to 500, which is the largest page most Catalyst Center list endpoints accept. |         |

### Get Task {#gettask}

Retrieve the status of an asynchronous operation by its task ID. A task is finished once endTime is present; isError then reports whether it succeeded, and failureReason carries the cause when it did not.

| Input      | Comments                                                                                                                                     | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                                 |         |
| Task ID    | The UUID of the task. Catalyst Center returns a task ID from operations that run asynchronously, such as adding a device or creating a site. |         |

### Get Task Tree {#gettasktree}

Retrieve a task and every subtask beneath it, which is where the specific failure of a multi-step operation is usually recorded.

| Input      | Comments                                                                                                                                     | Default |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                                 |         |
| Task ID    | The UUID of the task. Catalyst Center returns a task ID from operations that run asynchronously, such as adding a device or creating a site. |         |

### Get Template Deployment Status {#gettemplatedeploymentstatus}

Retrieve the progress and per-device outcome of a template deployment.

| Input         | Comments                                                                                 | Default |
| ------------- | ---------------------------------------------------------------------------------------- | ------- |
| Connection    | The Cisco Catalyst Center connection to use.                                             |         |
| Deployment ID | The deployment UUID returned by Deploy Template, used to poll the deployment's progress. |         |

### Get Template Details {#gettemplatedetails}

Retrieve a configuration template's body and the variables it expects, which is what Deploy Template needs values for.

| Input       | Comments                                     | Default |
| ----------- | -------------------------------------------- | ------- |
| Connection  | The Cisco Catalyst Center connection to use. |         |
| Template ID | The UUID of the configuration template.      |         |

### Initiate Path Trace {#initiatepathtrace}

Start a path trace between two IP addresses to map the hops a flow takes across the network. Catalyst Center runs this asynchronously and returns a flow analysis ID; retrieve the result with Get Path Trace.

| Input                  | Comments                                                                                                                                              | Default         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection             | The Cisco Catalyst Center connection to use.                                                                                                          |                 |
| Source IP Address      | The IP address the traced flow starts from.                                                                                                           |                 |
| Destination IP Address | The IP address the traced flow is sent to.                                                                                                            |                 |
| Flow Details           | Optional port and protocol details that narrow the traced flow. The source and destination addresses stay above, since they identify the flow itself. |                 |
| Source Port            | The source port of the traced flow.                                                                                                                   |                 |
| Destination Port       | The destination port of the traced flow.                                                                                                              |                 |
| Protocol               | The transport protocol of the traced flow.                                                                                                            |                 |
| Trace Options          | Options that control how the trace runs and what additional data is collected.                                                                        |                 |
| Inclusions             | Extra data to collect along the path, such as INTERFACE-STATS, QOS-STATS, DEVICE-STATS, PERFORMANCE-STATS, or ACL-TRACE.                              | <code>[]</code> |
| Control Path           | When true, traces the control plane path rather than the data plane path.                                                                             | false           |
| Periodic Refresh       | When true, Catalyst Center reruns the trace on a schedule and keeps the result current.                                                               | false           |

### List Discovered Devices {#listdiscoverydevices}

List the devices a discovery job found.

| Input        | Comments                                                                                                                                                    | Default |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection   | The Cisco Catalyst Center connection to use.                                                                                                                |         |
| Discovery ID | The numeric identifier of the discovery job, returned when the job is started. Unlike most Catalyst Center identifiers this is a number rather than a UUID. |         |

### List Interfaces {#listinterfaces}

List the interfaces Catalyst Center has collected across the device inventory.

| Input      | Comments                                                                                                                                 | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                             |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                           | false   |
| Pagination | Offset and page-size controls.                                                                                                           |         |
| Offset     | The record to start from. Catalyst Center uses a one-based offset, so the first record is 1. Defaults to 1.                              |         |
| Limit      | The maximum number of records to return per page. Defaults to 500, which is the largest page most Catalyst Center list endpoints accept. |         |

### List Interfaces by Device {#listinterfacesbydevice}

List every interface on a single network device.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |
| Device ID  | The UUID of the network device.              |         |

### List Issues {#listissues}

List assurance issues across the network, or narrow them to one site, device, or client. Priority and AI Driven filters are accepted only when neither a device ID nor a client MAC address is supplied.

| Input              | Comments                                                                                                                                                              | Default |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection         | The Cisco Catalyst Center connection to use.                                                                                                                          |         |
| Site ID            | Return only issues raised at this site UUID.                                                                                                                          |         |
| Device ID          | Return only issues raised against this device UUID.                                                                                                                   |         |
| Filters            | Optional filters applied to the query. Fields left blank are not sent.                                                                                                |         |
| Start Time         | The start of the query window, as epoch milliseconds. Omit to use the Catalyst Center default window.                                                                 |         |
| End Time           | The end of the query window, as epoch milliseconds. Omit to use the Catalyst Center default window.                                                                   |         |
| Client MAC Address | Return only issues raised against this client device, in xx:xx:xx:xx:xx:xx form.                                                                                      |         |
| Priority           | Return only issues at this priority. Catalyst Center accepts this only when neither a device ID nor a client MAC address is supplied.                                 |         |
| Issue Status       | Return only issues in this state.                                                                                                                                     |         |
| AI Driven          | Return only AI driven issues, or only issues that are not AI driven. Catalyst Center accepts this only when neither a device ID nor a client MAC address is supplied. |         |

### List Legal Commands {#listlegalcommands}

List the read-only CLI commands this Catalyst Center appliance permits Command Runner to execute.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |

### List Network Devices {#listnetworkdevices}

List the devices in the Catalyst Center inventory, optionally narrowed by hostname, address, family, role, reachability, or software.

| Input                     | Comments                                                                                                                                 | Default |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                | The Cisco Catalyst Center connection to use.                                                                                             |         |
| Fetch All                 | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                           | false   |
| Pagination                | Offset and page-size controls.                                                                                                           |         |
| Offset                    | The record to start from. Catalyst Center uses a one-based offset, so the first record is 1. Defaults to 1.                              |         |
| Limit                     | The maximum number of records to return per page. Defaults to 500, which is the largest page most Catalyst Center list endpoints accept. |         |
| Filters                   | Optional filters applied to the query. Every field is matched exactly, and fields left blank are not sent.                               |         |
| Hostname                  | Return only devices with this hostname.                                                                                                  |         |
| Management IP Address     | Return only the device with this management IP address.                                                                                  |         |
| MAC Address               | Return only the device with this MAC address.                                                                                            |         |
| Serial Number             | Return only the device with this serial number.                                                                                          |         |
| Family                    | Return only devices in this product family.                                                                                              |         |
| Series                    | Return only devices in this product series.                                                                                              |         |
| Type                      | Return only devices of this model type.                                                                                                  |         |
| Role                      | Return only devices assigned this topology role, such as ACCESS, DISTRIBUTION, CORE, or BORDER ROUTER.                                   |         |
| Reachability Status       | Return only devices in this reachability state.                                                                                          |         |
| Collection Status         | Return only devices whose last inventory collection ended in this state, such as Managed or Partial Collection Failure.                  |         |
| Software Version          | Return only devices running this software version.                                                                                       |         |
| Software Type             | Return only devices running this software type.                                                                                          |         |
| Platform ID               | Return only devices with this platform identifier.                                                                                       |         |
| Location Name             | Return only devices assigned to this location.                                                                                           |         |
| Associated WLC IP Address | Return only access points associated with the wireless controller at this IP address.                                                    |         |
| Not Synced For Minutes    | Return only devices whose inventory has not been collected for at least this many minutes.                                               |         |

### List Sites {#listsites}

List the areas, buildings, and floors in the Catalyst Center site hierarchy, optionally narrowed to one site or one site type.

| Input               | Comments                                                                                                                                 | Default |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection          | The Cisco Catalyst Center connection to use.                                                                                             |         |
| Fetch All           | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                           | false   |
| Pagination          | Offset and page-size controls.                                                                                                           |         |
| Offset              | The record to start from. Catalyst Center uses a one-based offset, so the first record is 1. Defaults to 1.                              |         |
| Limit               | The maximum number of records to return per page. Defaults to 500, which is the largest page most Catalyst Center list endpoints accept. |         |
| Site Name Hierarchy | Return only the site at this full hierarchy path, written as Global/Area/Building.                                                       |         |
| Site ID             | Return only the site with this UUID.                                                                                                     |         |
| Site Type           | Return only sites of this type.                                                                                                          |         |

### List Tags {#listtags}

List the tags defined in Catalyst Center, optionally narrowed by name.

| Input      | Comments                                                                                                                                 | Default |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                             |         |
| Fetch All  | When true, automatically fetches all pages of results using pagination. When false, a single page is returned.                           | false   |
| Pagination | Offset and page-size controls.                                                                                                           |         |
| Offset     | The record to start from. Catalyst Center uses a one-based offset, so the first record is 1. Defaults to 1.                              |         |
| Limit      | The maximum number of records to return per page. Defaults to 500, which is the largest page most Catalyst Center list endpoints accept. |         |
| Name       | Return only tags with this name.                                                                                                         |         |
| Sort By    | The field name to sort the results on.                                                                                                   |         |
| Sort Order | The direction to sort results in.                                                                                                        |         |

### List Template Projects {#listtemplateprojects}

List the projects that group configuration templates in Template Editor.

| Input      | Comments                                     | Default |
| ---------- | -------------------------------------------- | ------- |
| Connection | The Cisco Catalyst Center connection to use. |         |

### List Templates {#listtemplates}

List the configuration templates available to deploy, optionally narrowed by project, software type, or device family.

| Input               | Comments                                                                                | Default         |
| ------------------- | --------------------------------------------------------------------------------------- | --------------- |
| Connection          | The Cisco Catalyst Center connection to use.                                            |                 |
| Project ID          | Return only templates belonging to this project UUID.                                   |                 |
| Filters             | Optional filters applied to the query. Fields left blank are not sent.                  |                 |
| Project Names       | Return only templates belonging to these project names.                                 | <code>[]</code> |
| Software Type       | Return only templates that target this device software type.                            |                 |
| Product Family      | Return only templates that target this device family.                                   |                 |
| Include Uncommitted | When true, includes templates that have been edited but not yet committed to a version. | false           |

### Raw Request {#rawrequest}

Send a raw HTTP request to the Catalyst Center API. Use this to reach endpoints this component does not implement as a dedicated action.

| Input                   | Comments                                                                                                                                                                                                  | Default         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              | The Cisco Catalyst Center connection to use.                                                                                                                                                              |                 |
| URL                     | Input the path only, starting with a slash (e.g. /dna/intent/api/v1/network-device). The appliance address and the session token are supplied by the connection.                                          |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                   |                 |
| Data                    | The HTTP body payload to send to the URL. A JSON body needs a Content-Type: application/json header; without one, a text body sent with POST, PUT or PATCH goes out as application/x-www-form-urlencoded. |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                      | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                          | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                    | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                       | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                               | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                  | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                       |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                       | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.          | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                       | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                             | false           |

### Resync Network Devices {#resyncnetworkdevices}

Ask Catalyst Center to recollect configuration and inventory data from the given devices. Catalyst Center runs this asynchronously and returns a task ID.

| Input      | Comments                                                                                                                                                                      | Default         |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The Cisco Catalyst Center connection to use.                                                                                                                                  |                 |
| Device IDs | The UUIDs of the network devices to resynchronize. Catalyst Center rereads each device's configuration and inventory data.                                                    | <code>[]</code> |
| Force Sync | When true, resynchronizes the devices even if a collection is already in progress. Forcing a sync puts the request at the front of the queue and can delay other collections. | false           |

### Run Read-Only Commands {#runreadonlycommands}

Run read-only CLI commands against one or more devices. Catalyst Center runs this asynchronously and returns a task ID; the command output is retrieved through the file referenced by the completed task.

| Input       | Comments                                                                                                                                     | Default         |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection  | The Cisco Catalyst Center connection to use.                                                                                                 |                 |
| Commands    | The CLI commands to run. Catalyst Center accepts read-only commands only; run List Legal Commands to see the commands the appliance permits. | <code>[]</code> |
| Device IDs  | The UUIDs of the devices to run the commands on.                                                                                             | <code>[]</code> |
| Name        | A name for the command request, shown in the Catalyst Center UI.                                                                             |                 |
| Description | A description of why the commands are being run.                                                                                             |                 |
| Timeout     | How long to wait for the commands to complete, in seconds. Catalyst Center applies its own default when omitted.                             |                 |

### Start Discovery {#startdiscovery}

Start a discovery job to find devices on the network. Catalyst Center runs this asynchronously and returns a task ID; poll Get Task with that ID, since a queued discovery can still fail, for example when the name duplicates an existing job.

| Input                          | Comments                                                                                                                                                                                     | Default         |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection                     | The Cisco Catalyst Center connection to use.                                                                                                                                                 |                 |
| Name                           | A name for the discovery job, shown in the Catalyst Center UI.                                                                                                                               |                 |
| Discovery Type                 | How Catalyst Center scans for devices. Single scans one address, Range and CIDR scan a span of addresses, and CDP and LLDP walk outward from a seed device using neighbor discovery.         |                 |
| IP Address List                | The addresses to scan. Supply a single address for Single, CDP, and LLDP discovery, a hyphenated span such as 10.10.20.1-10.10.20.50 for Range, or a network such as 10.10.20.0/24 for CIDR. |                 |
| Global Credential IDs          | The UUIDs of credentials already saved in Catalyst Center to attempt against discovered devices. Using saved credentials avoids sending device passwords with the request.                   | <code>[]</code> |
| IP Filter List                 | Addresses to exclude from the scan.                                                                                                                                                          | <code>[]</code> |
| CLI Credentials                | CLI credentials to attempt against discovered devices. Each list is tried in order. Leave blank when the scan uses global credential IDs instead.                                            |                 |
| Usernames                      | Usernames to attempt, in order.                                                                                                                                                              | <code>[]</code> |
| Passwords                      | Passwords to attempt, paired with the usernames above.                                                                                                                                       | <code>[]</code> |
| Enable Passwords               | Privileged EXEC (enable) passwords to attempt on devices that require one.                                                                                                                   | <code>[]</code> |
| SNMP Credentials               | SNMP settings to attempt against discovered devices. Leave blank when the scan uses global credential IDs instead.                                                                           |                 |
| SNMPv2                         | Poll with SNMPv2 community strings. Supply at least one community string.                                                                                                                    |                 |
| Read Community                 | The SNMP read-only community string to attempt.                                                                                                                                              |                 |
| Write Community                | The SNMP read-write community string to attempt.                                                                                                                                             |                 |
| SNMPv3                         | Poll with an SNMPv3 user. The security level decides which protocol and passphrase fields apply.                                                                                             |                 |
| Mode                           | The SNMPv3 security level.                                                                                                                                                                   |                 |
| SNMPv3 Username                | The SNMPv3 user configured on the device, which Catalyst Center authenticates as.                                                                                                            |                 |
| SNMPv3 Auth Protocol           | The SNMPv3 authentication protocol, such as SHA.                                                                                                                                             |                 |
| SNMPv3 Auth Passphrase         | The SNMPv3 authentication passphrase to attempt. Required when the mode is Auth, No Priv or Auth, Priv.                                                                                      |                 |
| SNMPv3 Privacy Protocol        | The SNMPv3 privacy protocol, such as AES128.                                                                                                                                                 |                 |
| SNMPv3 Privacy Passphrase      | The SNMPv3 privacy passphrase to attempt. Required when the mode is Auth, Priv.                                                                                                              |                 |
| Discovery Options              | Optional settings that control how far the scan walks and how devices are contacted.                                                                                                         |                 |
| CDP Level                      | How many CDP neighbor hops out from the seed device to discover. Only used for CDP discovery.                                                                                                |                 |
| LLDP Level                     | How many LLDP neighbor hops out from the seed device to discover. Only used for LLDP discovery.                                                                                              |                 |
| Preferred Management IP Method | Which address Catalyst Center adopts as the device's management IP.                                                                                                                          |                 |
| Protocol Order                 | The order to attempt CLI protocols in, as a comma separated list such as ssh,telnet.                                                                                                         |                 |
| Netconf Port                   | The Netconf port to try on discovered devices. Requires SSH to be in the protocol order.                                                                                                     |                 |
| Retries                        | How many times to retry contacting a device before giving up.                                                                                                                                |                 |
| Timeout                        | How long to wait for a device to respond, in seconds.                                                                                                                                        |                 |

### Update Site {#updatesite}

Update an existing area, building, or floor. Catalyst Center runs this asynchronously and returns a result envelope rather than the updated site.

| Input                 | Comments                                                                                                                 | Default |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection            | The Cisco Catalyst Center connection to use.                                                                             |         |
| Site ID               | The UUID of the site.                                                                                                    |         |
| Site Details          | The type of the site being updated and the details that type accepts. This must match the site's existing type.          |         |
| Area                  | A logical grouping such as a region, campus, or city. Areas may contain other areas and buildings.                       |         |
| Area Name             | The new name for the area, which becomes the last segment of its hierarchy path.                                         |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| Building              | A physical building within an area. Buildings carry a street address and coordinates so they can be placed on a map.     |         |
| Building Name         | The new name for the building, which becomes the last segment of its hierarchy path.                                     |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| Address               | The street address of the building.                                                                                      |         |
| Latitude              | The latitude of the building, in decimal degrees.                                                                        |         |
| Longitude             | The longitude of the building, in decimal degrees.                                                                       |         |
| Country               | The country the building is located in.                                                                                  |         |
| Floor                 | A floor within a building. Floors carry dimensions and an RF model used to model wireless coverage.                      |         |
| Floor Name            | The new name for the floor, which becomes the last segment of its hierarchy path.                                        |         |
| Parent Name Hierarchy | The full hierarchy path of the parent this site is created under. The root of every hierarchy is Global.                 |         |
| RF Model              | The radio frequency model describing the floor's construction, which Catalyst Center uses to predict signal attenuation. |         |
| Width                 | The width of the floor, in feet.                                                                                         |         |
| Length                | The length of the floor, in feet.                                                                                        |         |
| Height                | The ceiling height of the floor, in feet.                                                                                |         |
| Floor Number          | The floor's number within the building.                                                                                  |         |
