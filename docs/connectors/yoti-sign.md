---
title: Yoti Sign Connector
sidebar_label: Yoti Sign
description: Retrieve Yoti Sign identity verification session results and media, and react to new signature envelopes with a polling trigger.
---

![Yoti Sign](./assets/yoti-sign.png#connector-icon)
[Yoti Sign](https://www.yotisign.com/) is a digital identity and e-signature solution that allows users to verify their identity and sign documents electronically and securely.

Use the Yoti Sign component to send, sign, track, and manage the signature process.

API Documentation:
[Yoti eSignatures](https://developers.yoti.com/eSignatures/overview)

## Connections

### API Key Connection {#apikey}

The connection to the Yoti API

Before you start, request your API keys. Please notify Yoti Client Support and specify if you want to use sandbox or production.
[Get your API Keys here](https://www.yotisign.com/app/contact-us/)

Yoti Sign uses an HTTP authentication scheme called ‘bearer authentication’. This involves security tokens called ‘bearer tokens’. They are the predominant type of access token used with OAuth 2.0. A resource should interpret a bearer token as "Give the bearer of this token access". The client must send this token in the Authorization header when making requests to protected resources.

It is important that your API Key remains strictly confidential. It must be stored securely. We advise that you never commit any code containing your API Key, and never share it beyond the authorized party.

If you believe your API key has been compromised, please contact Yoti Client Support as soon as possible. This can be done through your account manager or via our support channel by emailing clientsupport@yoti.com.

| Input       | Comments                                     | Default |
| ----------- | -------------------------------------------- | ------- |
| Environment | The environment to use for the Yoti Sign API |         |
| API Key     | The Yoti API Key                             |         |

## Triggers

### New Envelopes {#pollchangestrigger}

Retrieves existing and ongoing envelopes from Yoti Sign. Load history once, check for new envelopes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                | Default |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection     |                                                                                                                                                                                                                                         |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync seeds each record created on or after this date once. |         |

## Actions

### Archive Envelope {#archiveenvelope}

Archiving an envelope stops all other signers from signing and leaves the envelope in the state it was archived in.

| Input       | Comments               | Default |
| ----------- | ---------------------- | ------- |
| Connection  |                        |         |
| Envelope ID | The ID of the envelope |         |

### Create Embedded Envelope {#createembeddedenvelope}

Create an envelope for Yoti Sign

| Input                       | Comments                                                                                                                                                                | Default                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connection                  |                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Files                       | The files to be used for the envelope                                                                                                                                   | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| PDF File Name               | The name of the file to be used for the envelope                                                                                                                        | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Recipients                  | The recipients to send the envelope to                                                                                                                                  | <code>[<br /> {<br /> "name": "User 1",<br /> "email": "user1@gtest.com",<br /> "role": "Signee",<br /> "auth_type": "no-auth",<br /> "sign_group": 1,<br /> "tags": [<br /> {<br /> "page_number": 1,<br /> "x": 0.1,<br /> "y": 0.1,<br /> "type": "signature",<br /> "optional": false,<br /> "file_name": "myfile.pdf"<br /> }<br /> ],<br /> "event_notifications": [<br /> "signer_invitation",<br /> "signer_invitation_sms",<br /> "envelope_completion"<br /> ],<br /> "rules": [<br /> {<br /> "action": "show",<br /> "conditions": [<br /> {<br /> "trigger_tag_name": "sign-here",<br /> "criteria": "has_value"<br /> }<br /> ],<br /> "affected_tag_names": [<br /> "signee-name"<br /> ]<br /> }<br /> ],<br /> "witness": {<br /> "tags": []<br /> }<br /> }<br />]</code> |
| Envelope Name               | The name of the envelope                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Emails                      | The emails to be used for the envelope                                                                                                                                  | <code>{<br /> "invitation": {<br /> "body": {<br /> "message": "Please sign this document"<br /> }<br /> },<br /> "reminders": {<br /> "frequency": 1<br /> }<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Notification Destination    | The destination for the notifications                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Notifications Subscriptions | The notifications subscriptions to be used for the envelope                                                                                                             | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Branding                    | The branding to be used for the envelope                                                                                                                                | <code>{<br /> "logo_options": {<br /> "logo_choice": "brand_powered_by_yoti",<br /> "logo_base64": "base64-encoded-PNG-image"<br /> },<br /> "primary_color": "#000",<br /> "primary_color_hover": "#c0c0c0",<br /> "on_primary_color": "#fff",<br /> "secondary_color": "#00ffff",<br /> "secondary_color_hover": "#d2691e"<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Parent Redirect URLs        | The parent redirect URLs to be used for the envelope                                                                                                                    | <code>{<br /> "success": "https://someurl.com/success",<br /> "failure": "https://someurl.com/failure"<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Autotagging                 | Auto-tagging is an optional property and is used to automatically place fields in documents which have been set up for Auto-tagging. This is an extension of templates. |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

### Create Envelope {#createenvelope}

Create an envelope for Yoti Sign

| Input                       | Comments                                                                                                                                                                | Default                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connection                  |                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Files                       | The files to be used for the envelope                                                                                                                                   | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| PDF File Name               | The name of the file to be used for the envelope                                                                                                                        | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Envelope Name               | The name of the envelope                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Recipients                  | The recipients to send the envelope to                                                                                                                                  | <code>[<br /> {<br /> "name": "User 1",<br /> "email": "user1@gtest.com",<br /> "role": "Signee",<br /> "auth_type": "no-auth",<br /> "sign_group": 1,<br /> "tags": [<br /> {<br /> "page_number": 1,<br /> "x": 0.1,<br /> "y": 0.1,<br /> "type": "signature",<br /> "optional": false,<br /> "file_name": "myfile.pdf"<br /> }<br /> ],<br /> "event_notifications": [<br /> "signer_invitation",<br /> "signer_invitation_sms",<br /> "envelope_completion"<br /> ],<br /> "rules": [<br /> {<br /> "action": "show",<br /> "conditions": [<br /> {<br /> "trigger_tag_name": "sign-here",<br /> "criteria": "has_value"<br /> }<br /> ],<br /> "affected_tag_names": [<br /> "signee-name"<br /> ]<br /> }<br /> ],<br /> "witness": {<br /> "tags": []<br /> }<br /> }<br />]</code> |
| Has Envelope OTPs           | Boolean, to determine if the envelope access requires OTP verification                                                                                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Emails                      | The emails to be used for the envelope                                                                                                                                  | <code>{<br /> "invitation": {<br /> "body": {<br /> "message": "Please sign this document"<br /> }<br /> },<br /> "reminders": {<br /> "frequency": 1<br /> }<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Notification Destination    | The destination for the notifications                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Notifications Subscriptions | The notifications subscriptions to be used for the envelope                                                                                                             | <code>[]</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Branding                    | The branding to be used for the envelope                                                                                                                                | <code>{<br /> "logo_options": {<br /> "logo_choice": "brand_powered_by_yoti",<br /> "logo_base64": "base64-encoded-PNG-image"<br /> },<br /> "primary_color": "#000",<br /> "primary_color_hover": "#c0c0c0",<br /> "on_primary_color": "#fff",<br /> "secondary_color": "#00ffff",<br /> "secondary_color_hover": "#d2691e"<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Parent Redirect URLs        | The parent redirect URLs to be used for the envelope                                                                                                                    | <code>{<br /> "success": "https://someurl.com/success",<br /> "failure": "https://someurl.com/failure"<br />}</code>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Autotagging                 | Auto-tagging is an optional property and is used to automatically place fields in documents which have been set up for Auto-tagging. This is an extension of templates. |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

### Edit Recipient {#editrecipient}

Change the recipient of your envelope.

| Input          | Comments                          | Default                                                                                                                                              |
| -------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connection     |                                   |                                                                                                                                                      |
| Envelope ID    | The ID of the envelope            |                                                                                                                                                      |
| Recipient ID   | The ID of the recipient           |                                                                                                                                                      |
| Recipient Info | The recipient info to be modified | <code>{<br /> "name": "foobar",<br /> "email": "test@example.com",<br /> "iso_country_code": "US",<br /> "mobile_number": "2136210002"<br />}</code> |

### Envelope Status {#getenvelopestatus}

Get the status of a single envelope

| Input       | Comments               | Default |
| ----------- | ---------------------- | ------- |
| Connection  |                        |         |
| Envelope ID | The ID of the envelope |         |

### Find Envelopes {#findenvelopes}

This allows you to find the envelope details for specified envelopes.

| Input        | Comments                 | Default         |
| ------------ | ------------------------ | --------------- |
| Connection   |                          |                 |
| Envelope IDs | The IDs of the envelopes | <code>[]</code> |

### Get Documents {#getdocuments}

Get Documents from a specific envelope based on Envelope ID

| Input       | Comments               | Default |
| ----------- | ---------------------- | ------- |
| Connection  |                        |         |
| Envelope ID | The ID of the envelope |         |

### Get Envelope {#getenvelope}

Get Envelope details based on Envelope ID

| Input       | Comments               | Default |
| ----------- | ---------------------- | ------- |
| Connection  |                        |         |
| Envelope ID | The ID of the envelope |         |

### Get IDV session media {#getidvsessionmedia}

This action will allow you to obtain the individual media generated in the identity verification session submitted in signing e.g. the image of a document.

| Input        | Comments                | Default |
| ------------ | ----------------------- | ------- |
| Connection   |                         |         |
| Recipient ID | The ID of the recipient |         |
| Media ID     | The ID of the media     |         |

### Get IDV Session Result {#getidvsessionresult}

This will return the result of the Identity verification session in JSON format

| Input        | Comments                | Default |
| ------------ | ----------------------- | ------- |
| Connection   |                         |         |
| Recipient ID | The ID of the recipient |         |

### List Envelopes {#listenvelopes}

List Envelopes based on the search criteria. If no search criteria are provided, it will return all envelopes.

| Input            | Comments                                                 | Default         |
| ---------------- | -------------------------------------------------------- | --------------- |
| Connection       |                                                          |                 |
| Fetch All        | Boolean to determine if all records should be fetched    | false           |
| Offset           | The number of envelopes to skip before returning results |                 |
| Limit            | The number of envelopes to return                        |                 |
| Key Value Params | Key value pairs to be used as query parameters           | <code>[]</code> |

### Send Reminder {#sendenvelopereminder}

Send a reminder to a recipient to sign the envelope.

| Input        | Comments                | Default |
| ------------ | ----------------------- | ------- |
| Connection   |                         |         |
| Envelope ID  | The ID of the envelope  |         |
| Recipient ID | The ID of the recipient |         |
