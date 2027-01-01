---
title: SFTP Connector
sidebar_label: SFTP
description: Read, write, move and delete files on an SFTP server, and detect new or modified files with a polling trigger.
---

![SFTP](./assets/sftp.png#connector-icon)
[SFTP (SSH File Transfer Protocol)](https://www.ssh.com/academy/ssh/sftp-ssh-file-transfer-protocol) is a secure file transfer protocol that operates over SSH.
The SFTP component allows uploading, downloading, moving, and deleting files on an SFTP server.

## Connections

### Basic Authentication {#basic}

Authenticate using username and password.

The **Basic Authentication** connection is used to connect to SFTP servers that support username / password login.

#### Prerequisites

- An SFTP server with username/password authentication enabled
- Valid credentials (username and password)

#### Configure the Connection

- **Username**: Enter the SFTP account username
- **Password**: Enter the SFTP account password
- **Host**: Enter the SFTP server hostname or IP address
- **Port**: Enter the SFTP server port (default: 22)

#### Advanced Settings (Optional)

- **Timeout**: Connection timeout in milliseconds (default: 3000)
- **Enable Unsecure Server Host Key Algorithms**: Enable deprecated host key algorithms for legacy servers
- **Enable Unsecure Ciphers**: Enable CBC ciphers for legacy servers
- **Custom Server Host Key Algorithms**: Comma-separated list of custom host key algorithms (overrides defaults)
- **Custom Ciphers**: Comma-separated list of custom ciphers (overrides defaults)
- **Custom KEX Algorithms**: Comma-separated list of custom key exchange algorithms (overrides defaults)

### On-Prem Connections

The on-prem agent runs inside the network and makes only outbound connections on ports 22 and 443. No inbound ports are required.

Install the agent with **APP_HOST** set to the SFTP server's hostname or IP address and **APP_PORT** set to its port (usually `22`). `localhost` and `127.0.0.1` refer to the agent's own container, so for a service on the same machine use `host.docker.internal`.

When building the integration:

1. Select **Allow On-Prem Connections** on the connection step.

When deploying:

1. Turn on **Use On-Prem Connection** and select the agent's connection. The agent supplies **Host** and **Port**, so those fields are hidden.

Consult the SFTP server administrator to determine which login method the server supports.

| Input                                      | Comments                                                                                                                                                  | Default |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Username                                   | The username for SFTP authentication.                                                                                                                     |         |
| Password                                   | The password for SFTP authentication.                                                                                                                     |         |
| Host                                       | The address of the SFTP server. This should be either an IP address or hostname.                                                                          |         |
| Port                                       | The port of the SFTP server.                                                                                                                              | 22      |
| Timeout                                    | How long the client will await a request.                                                                                                                 | 3000    |
| Enable Unsecure Server Host Key Algorithms | When true, unsecure server host key algorithms will be added to the connection.                                                                           | false   |
| Enable Unsecure Ciphers                    | When true, CBC ciphers will be added to the connection.                                                                                                   | false   |
| Custom Server Host Key Algorithms          | A comma-separated list of custom server host key algorithms. Overrides the default server host key algorithms. Algorithm order matters. Advanced setting. |         |
| Custom Ciphers                             | A comma-separated list of custom ciphers. Overrides the default ciphers. Cipher order matters. Advanced setting.                                          |         |
| Custom KEX Algorithms                      | A comma-separated list of custom key exchange algorithms. Algorithm order matters. Advanced setting.                                                      |         |

### Private Key {#privatekey}

Authenticate using SSH private key.

The **Private Key** connection allows access to an SFTP server via SSH [public/private key authentication](https://www.ssh.com/academy/ssh/public-key-authentication).

#### Prerequisites

- An SFTP server with public key authentication enabled
- A generated public/private SSH key pair
- The public key must be stored on the SFTP server

#### Setup Steps

1. Generate a public/private SSH key pair if not already available
2. Copy the public key to the SFTP server (usually to `~/.ssh/authorized_keys`)
3. Verify the key is properly configured with the SFTP server administrator

#### Configure the Connection

- **Username**: Enter the SFTP account username
- **Private Key**: Enter the complete private key (including headers and footers)
- **Key Passphrase**: Enter the passphrase for the private key (if applicable)
- **Password**: Enter the password if the server requires both private key and password authentication (uncommon)
- **Host**: Enter the SFTP server hostname or IP address
- **Port**: Enter the SFTP server port (default: 22)

#### Advanced Settings (Optional)

- **Timeout**: Connection timeout in milliseconds (default: 3000)
- **Enable Unsecure Server Host Key Algorithms**: Enable deprecated host key algorithms for legacy servers
- **Enable Unsecure Ciphers**: Enable CBC ciphers for legacy servers
- **Custom Server Host Key Algorithms**: Comma-separated list of custom host key algorithms (overrides defaults)
- **Custom Ciphers**: Comma-separated list of custom ciphers (overrides defaults)
- **Custom KEX Algorithms**: Comma-separated list of custom key exchange algorithms (overrides defaults)

### On-Prem Connections

The on-prem agent runs inside the network and makes only outbound connections on ports 22 and 443. No inbound ports are required.

Install the agent with **APP_HOST** set to the SFTP server's hostname or IP address and **APP_PORT** set to its port (usually `22`). `localhost` and `127.0.0.1` refer to the agent's own container, so for a service on the same machine use `host.docker.internal`.

When building the integration:

1. Select **Allow On-Prem Connections** on the connection step.

When deploying:

1. Turn on **Use On-Prem Connection** and select the agent's connection. The agent supplies **Host** and **Port**, so those fields are hidden.

Authentication is performed using the username and corresponding private key.

| Input                                      | Comments                                                                                                                                                  | Default |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Username                                   | The username for SFTP authentication.                                                                                                                     |         |
| Private Key                                | The SSH private key for authentication.                                                                                                                   |         |
| Key Passphrase                             | The passphrase for the private key. Leave blank if none.                                                                                                  |         |
| Password                                   | Though uncommon, some SFTP servers that use private keys may also require a password. Leave blank if none.                                                |         |
| Host                                       | The address of the SFTP server. This should be either an IP address or hostname.                                                                          |         |
| Port                                       | The port of the SFTP server.                                                                                                                              | 22      |
| Timeout                                    | How long the client will await a request.                                                                                                                 | 3000    |
| Enable Unsecure Server Host Key Algorithms | When true, unsecure server host key algorithms will be added to the connection.                                                                           | false   |
| Enable Unsecure Ciphers                    | When true, CBC ciphers will be added to the connection.                                                                                                   | false   |
| Custom Server Host Key Algorithms          | A comma-separated list of custom server host key algorithms. Overrides the default server host key algorithms. Algorithm order matters. Advanced setting. |         |
| Custom Ciphers                             | A comma-separated list of custom ciphers. Overrides the default ciphers. Cipher order matters. Advanced setting.                                          |         |
| Custom KEX Algorithms                      | A comma-separated list of custom key exchange algorithms. Algorithm order matters. Advanced setting.                                                      |         |

## Triggers

### New or Modified Files {#newormodifiedfiles}

Checks for new and modified files in a directory on an SFTP server on a configured schedule.

| Input                  | Comments                                                                                                                 | Default |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection             | The SFTP connection to use.                                                                                              |         |
| Path                   | The path of the directory on the SFTP server to list files from.                                                         |         |
| Pattern                | The glob-style pattern for filtering files (e.g., *.txt).                                                                | \*      |
| Include Subdirectories | When true, recursively monitors files in all subdirectories. When false, only monitors files in the specified directory. | false   |

## Actions

### Append File {#appendfile}

Appends data to an existing file on an SFTP server.

| Input      | Comments                                                 | Default |
| ---------- | -------------------------------------------------------- | ------- |
| Connection | The SFTP connection to use.                              |         |
| Path       | The path on the SFTP server where data will be appended. |         |
| Data       | The text or data to append to the file.                  |         |

### Create Directory {#createdirectory}

Creates a new directory. When Include Subfolders is enabled, recursively creates any missing directories in the path.

| Input              | Comments                                                            | Default |
| ------------------ | ------------------------------------------------------------------- | ------- |
| Connection         | The SFTP connection to use.                                         |         |
| Path               | The path of the directory on the SFTP server to list files from.    |         |
| Include Subfolders | When true, recursively creates any missing directories in the path. | true    |

### Delete File {#deletefile}

Deletes a file from an SFTP server.

| Input      | Comments                                                | Default |
| ---------- | ------------------------------------------------------- | ------- |
| Connection | The SFTP connection to use.                             |         |
| Path       | The full path to the file on the SFTP server to delete. |         |

### Fast Get {#fastget}

Reads a file from an SFTP server using parallel reads for faster transfers.

| Input                      | Comments                                                                                                                                                                                                                                       | Default |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection                 | The SFTP connection to use.                                                                                                                                                                                                                    |         |
| Path                       | The full path to the file on the SFTP server.                                                                                                                                                                                                  |         |
| Return Buffer (Deprecated) | Deprecated: use Detect Content Type instead. When true, returns 'application/octet-stream' even if Detect Content Type is true. Has no effect otherwise, since Fast Get returns 'application/octet-stream' unless Detect Content Type is true. | false   |
| Detect Content Type        | When true, returns the file's MIME type based on its extension (for example, 'text/csv') instead of 'application/octet-stream'. The runner decodes text types as UTF-8, so leave this off for non-UTF-8 text files.                            | false   |

### List Directory {#listdirectory}

Lists files and directories in a directory on an SFTP server. Optionally lists files in subdirectories.

| Input                  | Comments                                                                                                                 | Default |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------- |
| Connection             | The SFTP connection to use.                                                                                              |         |
| Path                   | The path of the directory on the SFTP server to list files from.                                                         |         |
| Pattern                | The glob-style pattern for filtering files (e.g., *.txt).                                                                | \*      |
| Include Subdirectories | When true, recursively monitors files in all subdirectories. When false, only monitors files in the specified directory. | false   |
| Include Directories    | When true, lists directories in addition to files. When false, only lists files.                                         | false   |

### Move File {#movefile}

Moves a file on an SFTP server.

| Input            | Comments                                                      | Default |
| ---------------- | ------------------------------------------------------------- | ------- |
| Connection       | The SFTP connection to use.                                   |         |
| Source Path      | The current path of the file on the SFTP server.              |         |
| Destination Path | The new path where the file will be moved on the SFTP server. |         |

### Read File {#readfile}

Reads a file from an SFTP server.

| Input         | Comments                                                                                                                                                                                                                     | Default |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Connection    | The SFTP connection to use.                                                                                                                                                                                                  |         |
| Path          | The full path to the file on the SFTP server.                                                                                                                                                                                |         |
| Return Buffer | When true, treats the file as a binary file with content type 'application/octet-stream', even if it is a text file. This is helpful if you are processing non-UTF-8 text files, as the runner assumes text files are UTF-8. | false   |

### Stat File {#statfile}

Retrieves statistics about a file on an SFTP server.

| Input      | Comments                                      | Default |
| ---------- | --------------------------------------------- | ------- |
| Connection | The SFTP connection to use.                   |         |
| Path       | The full path to the file on the SFTP server. |         |

### Write File {#writefile}

Writes a file to an SFTP server.

| Input      | Comments                                 | Default |
| ---------- | ---------------------------------------- | ------- |
| Connection | The SFTP connection to use.              |         |
| Path       | The path to the file on the SFTP server. |         |
| Data       | The text or data to write into the file. |         |
