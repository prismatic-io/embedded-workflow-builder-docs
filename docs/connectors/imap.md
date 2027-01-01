---
title: IMAP Connector
sidebar_label: IMAP
description: Search, read, and manage messages and mailboxes on an IMAP email server, and react to new emails.
---

![IMAP](./assets/imap.png#connector-icon)
[IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol) (Internet Message Access Protocol) is an Internet standard protocol used by email clients to retrieve email messages from a mail server over a TCP/IP connection.
This component enables listing mailboxes, searching and fetching emails, managing message flags, and copying or moving messages on any IMAP server.

## API Documentation

This component was built using the [ImapFlow Node.js library](https://imapflow.com/docs/).

## Connections

### IMAP Connection {#imap}

Authenticate using an IMAP username and password.

To configure a connection to an IMAP server, the server's host address, port, login credentials, and TLS settings are required.

The setup can vary widely depending on the email service in use. Context for some popular services is provided below.

#### Prerequisites

- Access to an IMAP-enabled email account
- The IMAP server host address and port
- Valid login credentials (username and password or app password)

#### Setup Steps

#### Gmail

To set up an IMAP connection to a Gmail account, create a [Google App Password](https://support.google.com/accounts/answer/185833?hl=en):

1. Navigate to the [Google Account](https://myaccount.google.com/) page and select **Security**.
2. Under **Signing in to Google**, select **App Passwords**. Sign-in may be required.
3. If the **App Passwords** option is not available, possible reasons include:
   - 2-Step Verification is not set up for the account
   - 2-Step Verification is only set up for security keys
   - The account is through work, school, or another organization
   - Advanced Protection is enabled
4. At the bottom, click **Select App** and choose **Mail**, then click **Select device** and choose **Other (Custom name)**.
5. Click **GENERATE**.
6. A 16-character code will be generated. This is the **app password**. Copy it to a safe location.

If authentication problems occur, ensure the account has [IMAP enabled](https://support.google.com/mail/answer/7126229).

#### Microsoft Office 365

If the Office 365 domain does not use multi-factor authentication (this is rare), the username and password can be used to authenticate directly.

If MFA is enabled, an **app password** is required to authenticate. To create an app password:

1. Log in to the [Microsoft Security Center](https://mysignins.microsoft.com/security-info) and open the **Security info** tab.
2. Click **+Add method** and choose **App password**.
3. Enter a name for the app password, and copy the password that is generated.

If the **App password** option is unavailable, contact the Office 365 administrator to [enable it](https://support.microsoft.com/en-us/account-billing/manage-app-passwords-for-two-step-verification-d6dc8c6d-4bf7-4851-ad95-6d07799387e9).

#### Configure the Connection

Create a connection of type **IMAP Connection** and enter the following values:

| Input                   | Description                                                                                         | Default   |
| ----------------------- | --------------------------------------------------------------------------------------------------- | --------- |
| **Host**                | The IMAP server hostname (e.g., `imap.gmail.com` for Gmail, `outlook.office365.com` for Office 365) | None      |
| **Port**                | The IMAP server port                                                                                | `993`     |
| **Secure**              | Whether to use a secure (TLS) connection                                                            | `true`    |
| **Username**            | The email address or username for the IMAP account                                                  | None      |
| **Password**            | The account password or app password                                                                | None      |
| **Minimum TLS Version** | The minimum TLS version accepted by the connection                                                  | `TLSv1.1` |
| **Maximum TLS Version** | The maximum TLS version accepted by the connection                                                  | `TLSv1.3` |
| **Min DH Size**         | Minimum key size (in bits) to accept in a TLS connection                                            | `1024`    |

| Input               | Comments                                                                                                                                                                     | Default |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Host                | The hostname of the IMAP server, without a protocol, such as imap.gmail.com. The email provider lists it in its IMAP settings.                                               |         |
| Port                | The port of the IMAP server: usually 993 for a secure connection, or 143 otherwise. The email provider lists it in its IMAP settings.                                        | 993     |
| Secure              | Determines if the connection is secure.                                                                                                                                      | true    |
| Username            | Provide a valid username or email.                                                                                                                                           |         |
| Password            | Provide the password for the given user, or an app password if the server requires one. Leave it blank only for a server that authenticates the connection itself (PREAUTH). |         |
| Minimum TLS Version | Provide a valid TLS version to be used in the connection.                                                                                                                    | TLSv1.1 |
| Maximum TLS Version | Provide a valid TLS version to be used in the connection.                                                                                                                    | TLSv1.3 |
| Min DH Size         | Minimum size of bits to accept in a TLS connection                                                                                                                           | 1024    |

## Triggers

### New Emails {#newemailspollingtrigger}

Retrieves existing and new emails for a specified IMAP mailbox. Load history once, check for changes on a schedule, or both.

| Input          | Comments                                                                                                                                                                                                                                   | Default |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection     | The IMAP connection to use.                                                                                                                                                                                                                |         |
| Mailbox        | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                                                                                                                                       |         |
| Look-back Date | The date the initial sync starts from, in YYYY-MM-DD format. Cannot be a future date. Leave empty to start from the first recurrence with no backfill. When set, the initial sync delivers each email received on or after this date once. |         |
| Fetch Content  | When enabled, downloads and parses the full message body for each new email.                                                                                                                                                               | false   |
| Mark as Read   | When enabled, sets the Seen flag on new emails after polling.                                                                                                                                                                              | false   |

## Actions

### Add Flags {#addflags}

Add new flags to an existing message.

| Input      | Comments                                                                                                                          | Default         |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The IMAP connection to use.                                                                                                       |                 |
| Mailbox    | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                              |                 |
| Range      | The UIDs of the messages to act on, as a comma-separated list or UID ranges (for example, 1,2,4:6). Use * for the latest message. |                 |
| Flags      | Each item is one IMAP flag: a system flag such as \Seen or \Flagged, or a custom keyword.                                         | <code>[]</code> |

### Append Message {#appendmessage}

Appends a new message to an existing mailbox.

| Input           | Comments                                                                 | Default |
| --------------- | ------------------------------------------------------------------------ | ------- |
| Connection      | The IMAP connection to use.                                              |         |
| Mailbox         | Not used by this action: the message is appended to the mailbox in Path. |         |
| Path            | The path of the mailbox to append the message to.                        |         |
| Message Content | The raw RFC 822 formatted message content to append.                     |         |

### Copy Message {#copymessage}

Copies a message from one mailbox to another.

| Input      | Comments                                                                                                                          | Default |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection | The IMAP connection to use.                                                                                                       |         |
| Mailbox    | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                              |         |
| Range      | The UIDs of the messages to act on, as a comma-separated list or UID ranges (for example, 1,2,4:6). Use * for the latest message. |         |
| New Path   | The path of the destination mailbox the messages are copied to.                                                                   |         |

### Create Mailbox {#createmailbox}

Creates a new mailbox folder and sets up subscription for the created mailbox.

| Input      | Comments                                | Default |
| ---------- | --------------------------------------- | ------- |
| Connection | The IMAP connection to use.             |         |
| Path       | The full path of the mailbox to create. |         |

### Delete Message {#deletemessage}

Delete an existing message.

| Input       | Comments                                                                                                                                                                                                                                                                                                        | Default |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection  | The IMAP connection to use.                                                                                                                                                                                                                                                                                     |         |
| Mailbox     | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                                                                                                                                                                                                            |         |
| Message UID | The UID of the message to delete, as returned by Search / List Mailbox Messages. A list or range of UIDs, such as 12,13 or 4:6, deletes each of them; a value with * is refused. On a server without the UIDPLUS extension, the delete also removes every other message in the mailbox already marked \Deleted. |         |

### Download Message {#downloadmessage}

Download a message by UID and return its parsed headers, text, HTML, and attachments.

| Input       | Comments                                                                             | Default |
| ----------- | ------------------------------------------------------------------------------------ | ------- |
| Connection  | The IMAP connection to use.                                                          |         |
| Mailbox     | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive. |         |
| Message UID | The UID of the message to download, as returned by Search / List Mailbox Messages.   |         |

### Get Mailbox Status {#getstatus}

Returns the status of a mailbox's properties.

| Input      | Comments                                                                             | Default |
| ---------- | ------------------------------------------------------------------------------------ | ------- |
| Connection | The IMAP connection to use.                                                          |         |
| Mailbox    | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive. |         |

### List Mailboxes {#listmailboxes}

Returns a list of available mailboxes.

| Input      | Comments                    | Default |
| ---------- | --------------------------- | ------- |
| Connection | The IMAP connection to use. |         |

### Remove Flags From Message {#removeflags}

Remove existing flags from an existing message.

| Input      | Comments                                                                                                                          | Default         |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The IMAP connection to use.                                                                                                       |                 |
| Mailbox    | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                              |                 |
| Range      | The UIDs of the messages to act on, as a comma-separated list or UID ranges (for example, 1,2,4:6). Use * for the latest message. |                 |
| Flags      | Each item is one IMAP flag: a system flag such as \Seen or \Flagged, or a custom keyword.                                         | <code>[]</code> |

### Rename Mailbox {#renamemailbox}

Change the name of an existing mailbox.

| Input      | Comments                                                                                 | Default |
| ---------- | ---------------------------------------------------------------------------------------- | ------- |
| Connection | The IMAP connection to use.                                                              |         |
| Path       | The current path of the mailbox to rename.                                               |         |
| New Path   | The new full path for the mailbox, including any parent mailboxes, such as Archive/2024. |         |

### Search / List Mailbox Messages {#searchmailbox}

Returns the UIDs of messages in a mailbox that match the given search filters.

| Input                | Comments                                                                                                                        | Default |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection           | The IMAP connection to use.                                                                                                     |         |
| Mailbox              | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                            |         |
| Read / Unread Filter | Limits results to unread messages, read messages, or all messages, based on the Seen flag.                                      | all     |
| From                 | Filter email messages by sender.                                                                                                |         |
| To                   | Filter email messages by recipient.                                                                                             |         |
| Filter Options       | A JSON object of additional IMAP search criteria, such as since, before, subject or recent. Keys set here override From and To. |         |

### Set Flags {#setflags}

Replace the flags on messages in a UID range with the given flags.

| Input      | Comments                                                                                                                          | Default         |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Connection | The IMAP connection to use.                                                                                                       |                 |
| Mailbox    | The mailbox to operate on, such as INBOX or a nested folder path like INBOX/Archive.                                              |                 |
| Range      | The UIDs of the messages to act on, as a comma-separated list or UID ranges (for example, 1,2,4:6). Use * for the latest message. |                 |
| Flags      | Each item is one IMAP flag: a system flag such as \Seen or \Flagged, or a custom keyword.                                         | <code>[]</code> |
