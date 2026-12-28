---
title: Google Calendar Connector
sidebar_label: Google Calendar
description: Manage calendars and events in Google Calendar
---

![Google Calendar](./assets/google-calendar.png#connector-icon)
[Google Calendar](https://calendar.google.com/calendar/) is a time-management and scheduling calendar service developed by Google.
This component allows you to create, read, update and delete events and calendars connected to your Google account.

## Connections

### OAuth 2.0 {#oauth2}

OAuth 2.0 connection for Google Calendar

The Google Calendar component authenticates requests through the Google Cloud Platform (GCP) OAuth 2.0 service.
A GCP OAuth 2.0 app is required for the integration to authenticate and perform Google Calendar tasks on behalf of users.

#### Prerequisites

- A Google Developer account (sign up at [https://console.cloud.google.com/](https://console.cloud.google.com/))

#### Setup Steps

To create a Google Calendar OAuth 2.0 app:

1. Open the Google Calendar API console at [https://console.cloud.google.com/apis/api/calendar-json.googleapis.com](https://console.cloud.google.com/apis/api/calendar-json.googleapis.com)
1. Click **CREATE PROJECT** to create a new GCP project, or select an existing project.
1. Enable the **Google Calendar API** for the project by clicking **ENABLE**.
1. On the sidebar, select **Credentials**.
1. Configure the OAuth 2.0 Consent Screen (the page that asks "Do you want to allow (Your Company) to access Google Calendar on your behalf?"). Click **CONFIGURE CONSENT SCREEN**.
   1. Choose a **User Type** of **External** so the app will be available to customers.
   1. Fill out the OAuth consent screen with an app name (company or product name), support email, app logo, domain, etc.
   1. Domains can be ignored for now.
   1. On the next page, add the scope `https://www.googleapis.com/auth/calendar`.
   1. Enter some **test users** for testing purposes.
      The app will only work for those testing users until it is "verified" by Google.
      When ready for verification (Google verifies privacy policy statement, etc), click **PUBLISH APP** on the **OAuth consent screen**.
      This will allow customers to authorize the integration to access their Google Calendar.
1. Once the "Consent Screen" is configured, open the **Credentials** page from the sidebar again.
1. Click **+CREATE CREDENTIALS** and select **OAuth client ID**.
   1. Under **Application type** select **Web application**.
   1. Under **Authorized redirect URIs** enter the OAuth 2.0 callback URL: `https://oauth2.%WHITE_LABEL_BASE_URL%/callback`
   1. Click **CREATE**.
1. Copy the **Client ID** and **Client Secret** that are generated.

#### Configure the Connection

- Enter the **Client ID** and **Client Secret** from the OAuth app credentials.
- For **Scopes**, use the default [Google Calendar scope](https://developers.google.com/identity/protocols/oauth2/scopes#calendar):
  ```
  https://www.googleapis.com/auth/calendar
  ```
  - Refer to [Google Calendar API scopes](https://developers.google.com/calendar/api/auth) for additional scope information.

#### App Verification

Google requires OAuth apps that request access to user data to pass a verification review before being deployed at scale. This process ensures the app complies with Google's API Services User Data Policy, accurately represents its functionality, and handles user data responsibly.

Google OAuth apps pass through three stages before they are ready for production use.

**Testing (unpublished):** The app is only accessible to users manually added as test users in the OAuth consent screen. Up to 100 test users are allowed — all other users receive an error. This is the expected state during initial development.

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
3. Submit for review — Google typically responds within several weeks

Refer to [Google's OAuth consent screen documentation](https://support.google.com/cloud/answer/10311615) for the full verification requirements.

This connection uses OAuth 2.0, a common authentication mechanism for integrations.
Read about how OAuth 2.0 works [here](../oauth2.md).

| Input         | Comments                                                                                                                                           | Default                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Scopes        | Space-delimited list of OAuth 2.0 scopes. See [Google Calendar API scopes](https://developers.google.com/calendar/api/auth) for available options. | https://www.googleapis.com/auth/calendar |
| Client ID     | Client ID from your Google Cloud Platform OAuth 2.0 credentials.                                                                                   |                                          |
| Client Secret | Client Secret from your Google Cloud Platform OAuth 2.0 credentials.                                                                               |                                          |

## Triggers

### Calendar Change Events {#calendarchangeevents}

Receive change notifications for a Google Calendar. Automatically creates and manages a Google Calendar push notification subscription when the instance is deployed, and removes the subscription when the instance is deleted.

> **Creates webhook:** This trigger configures a webhook in Google Calendar when your %WORKFLOW% is enabled.

| Input       | Comments                               | Default |
| ----------- | -------------------------------------- | ------- |
| Connection  | The Google Calendar connection to use. |         |
| Calendar ID | The calendar to monitor for changes.   |         |

### New and Updated Events {#polleventstrigger}

Retrieves existing and ongoing events in a specified Google Calendar. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                 | Default |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     | The Google Calendar connection to use.                                                                                                                                                                                                   |         |
| Calendar ID    | The calendar to poll for event changes.                                                                                                                                                                                                  |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record modified on or after this date once. |         |

## Actions

### Create Calendar {#createcalendar}

Create a new calendar

| Input       | Comments                                                                                                                | Default |
| ----------- | ----------------------------------------------------------------------------------------------------------------------- | ------- |
| Summary     | The title or summary of the event.                                                                                      |         |
| Description | A detailed description of the event.                                                                                    |         |
| Time Zone   | The timezone of the event in IANA Time Zone Database format. See [IANA timezone list](https://www.iana.org/time-zones). |         |
| Connection  | The Google Calendar connection to use.                                                                                  |         |

### Create Event {#createevent}

Create a new event in a given calendar

| Input                   | Comments                                                                                                                                                                                    | Default                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Calendar ID             | The unique identifier of the calendar. Use 'primary' for the user's primary calendar.                                                                                                       |                                                                                                                                                                                       |
| Summary                 | The title or summary of the event.                                                                                                                                                          |                                                                                                                                                                                       |
| Description             | A detailed description of the event.                                                                                                                                                        |                                                                                                                                                                                       |
| Time Zone               | The timezone of the event in IANA Time Zone Database format. See [IANA timezone list](https://www.iana.org/time-zones).                                                                     |                                                                                                                                                                                       |
| Start Time              | The start time of the event in ISO 8601 format with timezone offset.                                                                                                                        |                                                                                                                                                                                       |
| End Time                | The end time of the event in ISO 8601 format with timezone offset.                                                                                                                          |                                                                                                                                                                                       |
| Event Location          | The physical or virtual location of the event.                                                                                                                                              |                                                                                                                                                                                       |
| Attendees               | Array of attendee objects with email addresses and optional flags. See [Google Calendar Events API](https://developers.google.com/calendar/api/v3/reference/events/insert) for full schema. | <code>[<br /> {<br /> "email": "john.doe@example.com",<br /> "optional": false<br /> },<br /> {<br /> "email": "jane.smith@example.com",<br /> "optional": true<br /> }<br />]</code> |
| Remind Method           | How to send the event reminder. Only used when 'Default Reminder' is false.                                                                                                                 |                                                                                                                                                                                       |
| Default Reminder        | When true, the event uses the default reminder settings from the calendar.                                                                                                                  | false                                                                                                                                                                                 |
| Remind Before (minutes) | Number of minutes before the event to send the reminder. Only used when 'Default Reminder' is false.                                                                                        |                                                                                                                                                                                       |
| Add Conference Event    | When true, creates a Google Meet conference link for the event.                                                                                                                             | false                                                                                                                                                                                 |
| Connection              | The Google Calendar connection to use.                                                                                                                                                      |                                                                                                                                                                                       |
| Send Updates            | Whether to send notifications about the creation of the new event. Note that some emails might still be sent. The default is false.                                                         |                                                                                                                                                                                       |

### Delete Calendar {#deletecalendar}

Delete an existing calendar by Id

| Input       | Comments                                                                              | Default |
| ----------- | ------------------------------------------------------------------------------------- | ------- |
| Calendar ID | The unique identifier of the calendar. Use 'primary' for the user's primary calendar. |         |
| Connection  | The Google Calendar connection to use.                                                |         |

### Delete Event {#deleteevent}

Delete an event by an Id

| Input        | Comments                                                                              | Default |
| ------------ | ------------------------------------------------------------------------------------- | ------- |
| Calendar ID  | The unique identifier of the calendar. Use 'primary' for the user's primary calendar. |         |
| Event ID     | The unique identifier of the event.                                                   |         |
| Connection   | The Google Calendar connection to use.                                                |         |
| Send Updates | Guests who should receive notifications about the deletion of the event.              |         |

### Get Calendar {#getcalendar}

Get the information and metadata of a calendar by Id

| Input       | Comments                                                                              | Default |
| ----------- | ------------------------------------------------------------------------------------- | ------- |
| Connection  | The Google Calendar connection to use.                                                |         |
| Calendar ID | The unique identifier of the calendar. Use 'primary' for the user's primary calendar. |         |

### Get Event {#getevent}

Get the information and metadata of an event by Id

| Input       | Comments                                                                              | Default |
| ----------- | ------------------------------------------------------------------------------------- | ------- |
| Calendar ID | The unique identifier of the calendar. Use 'primary' for the user's primary calendar. |         |
| Event ID    | The unique identifier of the event.                                                   |         |
| Connection  | The Google Calendar connection to use.                                                |         |

### List Calendars {#listcalendar}

List all calendars

| Input       | Comments                                                                                     | Default |
| ----------- | -------------------------------------------------------------------------------------------- | ------- |
| Page Token  | Pagination token returned from a previous request to retrieve the next page of results.      |         |
| Max Results | Maximum number of results to return (1-250).                                                 |         |
| Connection  | The Google Calendar connection to use.                                                       |         |
| Fetch All   | When true, fetches all pages of results, ignoring the 'Max Results' and 'Page Token' inputs. | false   |

### List Events {#listevents}

List all events in a given calendar

| Input                   | Comments                                                                                                                                                         | Default |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection              | The Google Calendar connection to use.                                                                                                                           |         |
| Calendar ID             | The unique identifier of the calendar. Use 'primary' for the user's primary calendar.                                                                            |         |
| Fetch All               | When true, fetches all pages of results, ignoring the 'Max Results' and 'Page Token' inputs.                                                                     | false   |
| Max Results             | Maximum number of results to return (1-250).                                                                                                                     |         |
| Page Token              | Pagination token returned from a previous request to retrieve the next page of results.                                                                          |         |
| Sync Token              | Token for retrieving only resources modified since the last sync request.                                                                                        |         |
| Max Attendees           | Maximum number of attendees to include in the response. If there are more attendees, only the participant is returned.                                           |         |
| Order By                | The order of events returned in the result. Default is an unspecified, stable order.                                                                             |         |
| Query                   | Free text search terms to find events matching in summary, description, location, or attendee fields.                                                            |         |
| Show Deleted            | When true, includes deleted events in the response.                                                                                                              | false   |
| Show Hidden Invitations | When true, includes hidden invitations in the response.                                                                                                          | false   |
| Single Events           | When true, expands recurring events into instances and returns only single one-off events and instances, not the underlying recurring events.                    | false   |
| Time Min                | Lower bound for filtering events by end time. Must be in ISO 8601 format with timezone offset.                                                                   |         |
| Time Max                | Upper bound for filtering events by start time. Must be in ISO 8601 format with timezone offset.                                                                 |         |
| Updated Min             | Lower bound for filtering by last modification time (RFC 3339 format). Deleted entries since this time are always included regardless of 'Show Deleted' setting. |         |
| Time Zone               | Time zone used in the response.                                                                                                                                  |         |

### Raw Request {#rawrequest}

Send raw HTTP request to Google Calendar

| Input                   | Comments                                                                                                                                                                                                                   | Default         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection              | The Google Calendar connection to use.                                                                                                                                                                                     |                 |
| URL                     | Input the path only (/colors), The base URL is already included (https://www.googleapis.com/calendar/v3). For example, to connect to https://www.googleapis.com/calendar/v3/colors, only /colors is entered in this field. |                 |
| Method                  | The HTTP method to use.                                                                                                                                                                                                    |                 |
| Data                    | The HTTP body payload to send to the URL.                                                                                                                                                                                  |                 |
| Form Data               | The Form Data to be sent as a multipart form upload.                                                                                                                                                                       | <code>[]</code> |
| File Data               | File Data to be sent as a multipart form upload.                                                                                                                                                                           | <code>[]</code> |
| File Data File Names    | File names to apply to the file data inputs. Keys must match the file data keys above.                                                                                                                                     | <code>[]</code> |
| Query Parameter         | A list of query parameters to send with the request. This is the portion at the end of the URL similar to ?key1=value1&key2=value2.                                                                                        | <code>[]</code> |
| Header                  | A list of headers to send with the request.                                                                                                                                                                                | <code>[]</code> |
| Response Type           | The type of data you expect in the response. You can request json, text, or binary data.                                                                                                                                   | json            |
| Timeout                 | The maximum time that a client will await a response to its request                                                                                                                                                        |                 |
| Retry Delay (ms)        | The delay in milliseconds between retries. This is used when 'Use Exponential Backoff' is disabled.                                                                                                                        | 0               |
| Retry On All Errors     | If true, retries on all erroneous responses regardless of type. This is helpful when retrying after HTTP 429 or other 3xx or 4xx errors. Otherwise, only retries on HTTP 5xx and network errors.                           | false           |
| Max Retry Count         | The maximum number of retries to attempt. Specify 0 for no retries.                                                                                                                                                        | 0               |
| Use Exponential Backoff | Specifies whether to use a pre-defined exponential backoff strategy for retries. When enabled, 'Retry Delay (ms)' is ignored.                                                                                              | false           |

### Update Event {#updateevent}

Update the information and metadata of an existing event

| Input                   | Comments                                                                                                                                                                                    | Default                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Calendar ID             | The unique identifier of the calendar. Use 'primary' for the user's primary calendar.                                                                                                       |                                                                                                                                                                                       |
| Event ID                | The unique identifier of the event.                                                                                                                                                         |                                                                                                                                                                                       |
| Summary                 | The title or summary of the event.                                                                                                                                                          |                                                                                                                                                                                       |
| Description             | A detailed description of the event.                                                                                                                                                        |                                                                                                                                                                                       |
| Time Zone               | The timezone of the event in IANA Time Zone Database format. See [IANA timezone list](https://www.iana.org/time-zones).                                                                     |                                                                                                                                                                                       |
| Start Time              | The start time of the event in ISO 8601 format with timezone offset.                                                                                                                        |                                                                                                                                                                                       |
| End Time                | The end time of the event in ISO 8601 format with timezone offset.                                                                                                                          |                                                                                                                                                                                       |
| Event Location          | The physical or virtual location of the event.                                                                                                                                              |                                                                                                                                                                                       |
| Attendees               | Array of attendee objects with email addresses and optional flags. See [Google Calendar Events API](https://developers.google.com/calendar/api/v3/reference/events/insert) for full schema. | <code>[<br /> {<br /> "email": "john.doe@example.com",<br /> "optional": false<br /> },<br /> {<br /> "email": "jane.smith@example.com",<br /> "optional": true<br /> }<br />]</code> |
| Default Reminder        | When true, the event uses the default reminder settings from the calendar.                                                                                                                  | false                                                                                                                                                                                 |
| Remind Method           | How to send the event reminder. Only used when 'Default Reminder' is false.                                                                                                                 |                                                                                                                                                                                       |
| Remind Before (minutes) | Number of minutes before the event to send the reminder. Only used when 'Default Reminder' is false.                                                                                        |                                                                                                                                                                                       |
| Connection              | The Google Calendar connection to use.                                                                                                                                                      |                                                                                                                                                                                       |
| Send Updates            | Guests who should receive notifications about the event update (for example, title changes, etc.).                                                                                          |                                                                                                                                                                                       |
