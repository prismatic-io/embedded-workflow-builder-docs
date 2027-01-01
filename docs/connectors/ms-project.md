---
title: Microsoft Project Connector
sidebar_label: Microsoft Project
description: Manage projects, tasks, assignments, and resources in Microsoft Project Web App, including checking out, updating, and publishing draft projects.
---

![Microsoft Project](./assets/ms-project.png#connector-icon)
:::warning[Deprecated]
Microsoft retired Project Online, including Project Web App, on September 30, 2026, and this component works only while its Project Web App site remains available under a Microsoft-approved extension.
Use the **Microsoft Planner** component instead, and move existing integrations by following [Migrating to Microsoft Planner](#migrating-to-microsoft-planner).
:::

[Microsoft Project](https://project.microsoft.com/en-US/) is a project management software product, developed and sold by Microsoft.
This component allows interacting with projects, tasks, and assignments by making queries to reporting data from a Project Web App instance.

### Migrating to Microsoft Planner

Microsoft lists Planner as one destination for Project Online work, alongside Project desktop, Project Server Subscription Edition, and Dynamics 365 Project Operations.
See [Prepare for Project Online retirement](https://learn.microsoft.com/en-us/planner/prepare-for-project-online-retirement) for Microsoft's full transition guidance.

To move an integration from this component to the **Microsoft Planner** component:

1. **Confirm Planner fits the workload.** The **Microsoft Planner** component works with basic plans only, because the Microsoft Graph Planner API cannot reach premium plans. Basic plans have no equivalent for baselines, dependencies, enterprise resources, timesheets, or custom fields, so workloads that depend on them belong in one of the other destinations listed above.
2. **Copy the Project data that still exists.** Project Online data is no longer accessible after retirement. A tenant still under a Microsoft-approved extension can run an integration that reads each project with **List Projects**, **List Tasks**, and **List Assignments**, and writes it to Planner with **Create Plan**, **Create Bucket**, **Create Task**, and **Assign Task**, before the extension ends.
3. **Prepare a Microsoft 365 group for each plan.** Every Planner plan belongs to a Microsoft 365 group, and the user behind the connection must be a member of the group to create a plan in it.
4. **Create a Microsoft Planner connection.** The **Microsoft Planner** component authenticates to Microsoft Graph rather than to a Project Web App site, so the existing connection cannot be reused.
5. **Replace each step** using the mapping below. Planner applies every change immediately, so steps that check out, verify, publish, or check in a draft project are removed rather than replaced.
6. **Replace the New and Updated Projects trigger.** Planner publishes no change notifications, so the **New Tasks** trigger detects new tasks only. Flows that must react to edited or completed tasks poll with **List Tasks in Plan** and compare against their own records.
7. **Remove the Microsoft Project steps and connection** once the flows run against Planner.

| Microsoft Project                                                                                                          | Microsoft Planner                                                                    |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **List Projects**, **Get Project**                                                                                         | **List Plans in Group**, **List Plans for User**, **Get Plan**                       |
| **Create Project**                                                                                                         | **Create Plan**                                                                      |
| **Delete Project**, **Remove Project**                                                                                     | **Delete Plan**                                                                      |
| **List Tasks**, **Get Task**, **List Draft Tasks**, **Get Draft Task**                                                     | **List Tasks in Plan**, **List Tasks in Bucket**, **Get Task**, **Get Task Details** |
| **Create Draft Task**                                                                                                      | **Create Task**                                                                      |
| **Update Draft**                                                                                                           | **Update Task**, **Update Task Details**, **Update Plan**                            |
| **Delete Draft Task**                                                                                                      | **Delete Task**                                                                      |
| **Create Draft Assignment**, **List Assignments**, **Get Assignment**, **List Draft Assignments**                          | **Assign Task**, **List Tasks for User**                                             |
| **Checkout Project**, **Verify Draft**, **Publish Draft Project**, **Check In Draft Project**                              | No equivalent; Planner applies changes immediately                                   |
| **Submit Project To Workflow**                                                                                             | No equivalent                                                                        |
| **List Project Resources**, **Get Project Resource**, **List Draft Project Resources**, **Create Draft Project Resources** | No equivalent; Planner assigns tasks to Microsoft 365 users                          |
| **New and Updated Projects**                                                                                               | **New Tasks**                                                                        |
| **Raw Request**                                                                                                            | **Raw Request**, against the Microsoft Graph API                                     |

## Connections

### OAuth 2.0 {#oauth}

OAuth 2.0 Connectivity for Microsoft Project

<Vimeo video="907604023" />

To create an new Microsoft Project App Registration:

1. Navigate to the [Microsoft Entra](https://entra.microsoft.com/) **Identity** > **Applications** > **App registrations** and select **New registration**.

- Set the Supported Account types to **Accounts in any organizational directory (Any Azure AD directory - Multitenant)** so that users outside of your organization (i.e. your customers) can authenticate.
- Set the Redirect URI dropdown as a "Web" platform. In that section add the OAuth callback URL `https://oauth2.%WHITE_LABEL_BASE_URL%/callback` - as a **Redirect URI**.
- Select Register to complete.

2. From the App menu navigate to **Certificates & Secrets** for the app and add a new **Client Secret**. Save the **Value** for the **Client Secret** in the connection configuration.

3. Navigate to the **Overview** page and save the value listed as the **Application (client) ID**. This will be your **Client ID** for the connection configuration.

4. Navigate to **API Permissions** and select **Add Permission**, select the square labeled **SharePoint**, and then **Delegated permissions**. Under the **Project** section select **Project.Read, Project.Write** in addition to any other permissions that will be required by your integration. You can use `ProjectWebApp.FullControl` to get started building and choose a more refined set at a later time.

5. Finally, retrieve the **Project Web App Site** value (also referred to as the **PWA site**). This can be found by navigating to [Microsoft Project 365](https://project.microsoft.com/), clicking the gear settings icon in the top right, and clicking on "PWA Site". You will need to copy the value from the `https://` protocol through to the first slash (do _not_ include the trailing slash or the path portion).

6. Additionally, depending on your PWA site's configuration, users attempting to authenticate may need to be added as members of the site before authentication.

To configure the OAuth 2.0 connection:

7. Add an MS Project OAuth 2.0 connection config var:

- Use the **Application (client) ID** value for the **Client ID** field.
- Use the **Client Secret** for the same named field.
- Use the default **Authorize URL**.
- Replace `<pwaSite>` in the **Token URL** with the **PWA Site** value.
- Use the same **PWA Site** value for that field.

Save your integration and you should be able to authenticate a user through MS Project Online with OAuth 2.0.

#### App Verification and Admin Consent

Microsoft requires Azure AD app registrations used in multi-tenant deployments to complete a publisher verification process. This review confirms the app developer's identity, giving end users confidence that they are authorizing a legitimate, verified application.

Azure AD app registrations have two distinct verification concepts that affect how users experience the authentication flow.

#### Publisher Verification

**Complete publisher verification before deploying to end users.** Without it, the Microsoft consent screen displays **"Unverified"** next to the app name. This reduces user trust and may prevent users in organizations with strict Azure AD policies from being able to authorize the app at all.

To verify the publisher:

1. Ensure the organization has a [Microsoft Partner Network (MPN) account](https://partner.microsoft.com/)
2. In the [Microsoft Entra Admin Center](https://entra.microsoft.com/), open the app registration
3. Under **Branding & properties**, click **Add a verified publisher**
4. Enter the MPN ID and confirm

Once verified, the consent screen displays the organization name with a verified badge instead of "Unverified."

#### Admin Consent

Apps requesting **application permissions** (permissions that act without a signed-in user) or high-privilege **delegated permissions** require admin consent before any user in a Microsoft 365 tenant can authenticate. Without admin consent, users see a **"Need admin approval"** error.

A tenant administrator can grant consent using either method:

**Method 1 — Admin Consent URL:**

Navigate to the following URL, replacing `{tenant}` with the Directory tenant ID and `{client_id}` with the Application client ID:

    https://login.microsoftonline.com/{tenant}/adminconsent?client_id={client_id}

**Method 2 — Microsoft Entra Admin Center:**

1. Navigate to [Microsoft Entra Admin Center](https://entra.microsoft.com/) → **Enterprise applications**
2. Select the app registration
3. Under **Permissions**, click **Grant admin consent for [organization name]**

:::note[Delegated vs. Application Permissions]
Delegated permissions (user-level) typically do not require admin consent unless they are classified as high privilege. Application permissions always require admin consent. Review the [Microsoft Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference) to identify which permissions require consent.
:::

<Vimeo video="907604023" />

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                                 | Default                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Authorize URL | The OAuth 2.0 Authorization URL for Microsoft Project                                                                                                    | https://login.microsoftonline.com/common/oauth2/authorize |
| Token URL     | The OAuth 2.0 Token URL for Microsoft Project; replace `<pwaSite>` with the protocol and domain of the PWA Site. Example: https://example.sharepoint.com |                                                           |
| Client ID     | This value is obtained by creating a new app in Active Directory with the same tenant as your user with a Microsoft Project license                      |                                                           |
| Client Secret | This value can be generated inside your Active Directory application.                                                                                    |                                                           |
| PWA Site      | The Project Web App SharePoint Site domain. This is the same value that is supplied for the resource argument of the Token URL.                          |                                                           |

## Triggers

### New and Updated Projects {#pollchangestrigger}

Retrieves existing and ongoing projects from Microsoft Project. Load history once, check for changes on a schedule, or both.

| Input                | Comments                                                                                                                                                                                                                                                                            | Default |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           |                                                                                                                                                                                                                                                                                     |         |
| Look-back Date       | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once, ignoring the field and visibility filters. |         |
| Show New Records     | When true, newly created records are included in the trigger output.                                                                                                                                                                                                                | true    |
| Show Updated Records | When true, records updated after the last poll are included in the trigger output.                                                                                                                                                                                                  | true    |

## Actions

### Check In Draft Project {#checkindraftproject}

Mark the status of an existing project to 'Checked In'

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Checkout Project {#checkoutproject}

Mark an existing project's status as 'Checked Out'

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Create Draft Assignment {#createdraftassignment}

Create a new assignment in a given draft project

| Input                  | Comments                                                              | Default |
| ---------------------- | --------------------------------------------------------------------- | ------- |
| Connection             |                                                                       |         |
| Project GUID           | Provide a string value for the GUID                                   |         |
| Draft Task Id          | Provide a unique identifier for the draft task.                       |         |
| Resource Id            | Provide the unique identifier for the resource.                       |         |
| Assignment Start Date  | Provide a valid date time value for the start date of the assignment  |         |
| Assignment Finish Date | Provide a valid date time value for the finish date of the assignment |         |
| Notes                  | Provide a string value for notes.                                     |         |

### Create Draft Project Resources {#createdraftprojectresources}

Create a new Resource in an existing draft project

| Input        | Comments                                             | Default |
| ------------ | ---------------------------------------------------- | ------- |
| Connection   |                                                      |         |
| Project GUID | Provide a string value for the GUID                  |         |
| Notes        | Provide a string value for notes.                    |         |
| Email        | Provide a valid email address.                       |         |
| Account      | Provide the unique identifier of the account.        |         |
| Name         | Provide a string value for the name of the resource. |         |

### Create Draft Task {#createdrafttask}

Create a new task in a draft project

| Input           | Comments                                                        | Default |
| --------------- | --------------------------------------------------------------- | ------- |
| Connection      |                                                                 |         |
| Project GUID    | Provide a string value for the GUID                             |         |
| Task Name       | Provide a string value for the name of the task.                |         |
| Notes           | Provide a string value for notes.                               |         |
| Task Start Date | Provide a valid datetime value for the start date of a task.    |         |
| Parent Id       | Provide the unique identifier of the parent object.             |         |
| Finish Date     | Provide a valid datetime value for the finish date of the task. |         |

### Create Project {#createproject}

Create a new project

| Input               | Comments                                                                                             | Default |
| ------------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| Connection          |                                                                                                      |         |
| Project Name        | Provide a string value for the name of the project. The name can NOT contain any special characters. |         |
| Project Description | Provide a string value for the description of the project.                                           |         |
| Project Start Date  | Provide a valid datetime value for the start date of the project.                                    |         |

### Delete Draft Task {#deletedrafttask}

Delete an existing task from a draft project

| Input         | Comments                                        | Default |
| ------------- | ----------------------------------------------- | ------- |
| Connection    |                                                 |         |
| Project GUID  | Provide a string value for the GUID             |         |
| Draft Task Id | Provide a unique identifier for the draft task. |         |

### Delete Project {#deleteproject}

Delete the contents and metadata of an existing project by Id

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Get Assignment {#getassignments}

Get the information and metadata of an assignment by Id

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Get Draft Task {#getdrafttask}

Get the information or metadata of a task inside a draft project

| Input         | Comments                                        | Default |
| ------------- | ----------------------------------------------- | ------- |
| Connection    |                                                 |         |
| Project GUID  | Provide a string value for the GUID             |         |
| Draft Task Id | Provide a unique identifier for the draft task. |         |

### Get Project {#getproject}

Get the information and metadata of a project by Id

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Get Project Resource {#getprojectresources}

Get the information and metadata of an existing Project Resource by Id

| Input        | Comments                                        | Default |
| ------------ | ----------------------------------------------- | ------- |
| Connection   |                                                 |         |
| Project GUID | Provide a string value for the GUID             |         |
| Resource Id  | Provide the unique identifier for the resource. |         |

### Get Task {#gettask}

Get the information and metadata of a task by Id

| Input        | Comments                                  | Default |
| ------------ | ----------------------------------------- | ------- |
| Connection   |                                           |         |
| Project GUID | Provide a string value for the GUID       |         |
| Task Id      | Provide a unique identifier for the task. |         |

### List Assignments {#listassignments}

List all the assignments in a given project

| Input        | Comments                                                                                    | Default |
| ------------ | ------------------------------------------------------------------------------------------- | ------- |
| Connection   |                                                                                             |         |
| Project GUID | Provide a string value for the GUID                                                         |         |
| Page Size    | Provide an integer value for the maximum results returned per page when paginating results. |         |
| Page Number  | Provide an integer value for which page to return when paginating results.                  |         |

### List Draft Assignments {#listdraftassignments}

List all the assignments in a given draft project

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### List Draft Project Resources {#listdraftprojectresources}

List all resources in a draft project

| Input        | Comments                                                                                    | Default |
| ------------ | ------------------------------------------------------------------------------------------- | ------- |
| Connection   |                                                                                             |         |
| Project GUID | Provide a string value for the GUID                                                         |         |
| Page Size    | Provide an integer value for the maximum results returned per page when paginating results. |         |
| Page Number  | Provide an integer value for which page to return when paginating results.                  |         |

### List Draft Tasks {#listdrafttasks}

List all tasks in a draft project

| Input        | Comments                                                                                    | Default |
| ------------ | ------------------------------------------------------------------------------------------- | ------- |
| Connection   |                                                                                             |         |
| Project GUID | Provide a string value for the GUID                                                         |         |
| Page Size    | Provide an integer value for the maximum results returned per page when paginating results. |         |
| Page Number  | Provide an integer value for which page to return when paginating results.                  |         |

### List Project Resources {#listprojectresources}

List all resources in an existing project

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### List Projects {#listprojects}

List all the projects in a given SharePoint site

| Input        | Comments                                                                                    | Default |
| ------------ | ------------------------------------------------------------------------------------------- | ------- |
| Connection   |                                                                                             |         |
| Query String | Provide a string value to query for a specific property.                                    |         |
| Page Size    | Provide an integer value for the maximum results returned per page when paginating results. |         |
| Page Number  | Provide an integer value for which page to return when paginating results.                  |         |

### List Tasks {#listtasks}

List all the tasks in a given project

| Input        | Comments                                                                                    | Default |
| ------------ | ------------------------------------------------------------------------------------------- | ------- |
| Connection   |                                                                                             |         |
| Project GUID | Provide a string value for the GUID                                                         |         |
| Page Size    | Provide an integer value for the maximum results returned per page when paginating results. |         |
| Page Number  | Provide an integer value for which page to return when paginating results.                  |         |

### Publish Draft Project {#publishdraftproject}

Publish the draft of an existing project

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Raw Request {#rawrequest}

Send raw HTTP request to Microsoft Project

| Input                   | Comments                                                                                                                                                                                                                                                                                                                                                                           | Default         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              |                                                                                                                                                                                                                                                                                                                                                                                    |                 |
| URL                     | Input the path only (/ProjectServer/Projects(guid'9840c3b6-ac3d-ec11-bea0-00155d788e0a')), The base URL is already included ({pwaSite}/sites/pwa/_api). For example, to connect to {pwaSite}/sites/pwa/_api/ProjectServer/Projects(guid'9840c3b6-ac3d-ec11-bea0-00155d788e0a'), only /ProjectServer/Projects(guid'9840c3b6-ac3d-ec11-bea0-00155d788e0a') is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                                                                                                                                                                            |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                                                                                                                                                                          |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                                                                                                                                                                               | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                                                                                                                                                                                   | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                                                                                                                                                                             | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                                                                                                                                                                                | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                                                                                                                                                                        | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                                                                                                                                                                           | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                                                                                                                                                                                |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                                                                                                                                                                                | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                                                                                                                                                                                   | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                                                                                                                                                                                | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                                                                                                                                                                                      | false           |

### Remove Project {#removeproject}

Remove the contents and metadata of an existing project by Id

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Submit Project To Workflow {#submitproject}

Submit an existing project to a given workflow

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Update Draft {#updatedraft}

Update the draft of an existing project

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |

### Verify Draft {#verifydraft}

Verify the draft of an existing project

| Input        | Comments                            | Default |
| ------------ | ----------------------------------- | ------- |
| Connection   |                                     |         |
| Project GUID | Provide a string value for the GUID |         |
