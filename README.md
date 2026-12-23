# Data Security – Access Control (ACL and RBAC)

A C++ client-server project developed for the Data Security course (Fall 2023). It demonstrates how authentication and authorization can be combined to protect remote services, using two access-control models:

- **Access Control Lists (ACL):** permissions are assigned directly to individual users.
- **Role-Based Access Control (RBAC):** permissions are assigned to roles, and users are mapped to those roles.

Both implementations use a simulated print-server service exposed through remote procedure calls (RPC). Authenticated clients can request print operations, inspect queues and printer status, and read or change server configuration, subject to their permissions.

## Project Contents

The source code and accompanying report are in the `Data Security-Access Control/` directory.

| File | Description |
| --- | --- |
| `ACL_client.cc` | Command-line client for the ACL implementation |
| `ACL_server.cc` | RPC server implementing per-user access permissions |
| `RBAC_client.cc` | Command-line client for the RBAC implementation |
| `RBAC_server.cc` | RPC server implementing role-based permissions and user-role mapping |
| `Data Security-Access Control.pdf` | Project report and supporting documentation |

The ACL and RBAC programs are alternative implementations. Build and run one client/server pair at a time; both use the same localhost endpoint and port.

## Key Concepts

### Authentication and session management

Both server implementations:

1. Receive a username and password from the client through the `authenticate` RPC method.
2. Read account information from a local `pass` file.
3. Compute a SHA-256 digest using the supplied password and the account's stored salt, then compare it with the stored Base64-encoded digest.
4. Issue a session token after successful authentication.
5. Associate the active token with the authenticated username.
6. Require the token on protected service calls and remove it when the client exits.

### ACL: per-user permissions

In the ACL implementation, the server reads `permissionlist.acl` as pairs of usernames and permission strings. When a client invokes a protected operation, the server uses the session token to identify the user and checks whether that user's permission string contains the operation code.

Conceptual format:

```text
username permission_codes
another_user permission_codes
```

### RBAC: role-based permissions

In the RBAC implementation, authorization uses two files:

- `permissionlist.acl` maps each role to its permissions and can express role inheritance.
- `identities` maps roles to the usernames belonging to them.

The server resolves the authenticated username to a role, then checks the permissions assigned to that role. This separates user identity from permission assignment and makes it easier to manage permissions for groups of users.

Conceptual formats:

`permissionlist.acl`:

```text
role_name parent_role permission_codes
```

Use `-` as the parent for a root role, as expected by the implementation.

`identities`:

```text
role_name username1,username2
another_role username3
```

The exact file syntax must match the parsing logic in the corresponding server source.

## Permission Codes

The same permission codes are used by both implementations:

| Code | Protected operation |
| --- | --- |
| `p` | Submit a print job (`print`) |
| `q` | View a printer queue (`queue`) |
| `t` | Change job priority (`topqueue`) |
| `r` | Restart the print server (`restart`) |
| `s` | Start or stop the print server (`start`, `stop`) |
| `c` | Change server configuration (`setconfig`) |
| `v` | Read server configuration (`readconfig`) |
| `x` | Read printer status (`status`) |
| `-` | No permissions |

A user's effective access is determined by the permission string loaded by the selected authorization model.

## Simulated Print-Server Operations

After authentication, the clients provide a simple command-line prompt. Available commands include:

| Command | Example | Description |
| --- | --- | --- |
| `start` | `start` | Starts the simulated print service |
| `stop` | `stop` | Stops the service |
| `restart` | `restart` | Restarts the service, clears queues, and resets printer statuses |
| `print` | `print report.pdf printer1` | Adds a print-job label to a printer queue |
| `queue` | `queue printer1` | Displays queued jobs |
| `topqueue` | `topqueue printer1 0` | Moves a selected job to the front of the queue |
| `status` | `status p1` | Displays a printer's status |
| `readconfig` | `readconfig quality` | Reads a configuration parameter |
| `setconfig` | `setconfig quality high` | Changes a configuration parameter |
| `exit` | `exit` | Ends the client session |

The server initializes example printer queues and configuration values in memory. The `print` operation simulates queuing a job; it does not send a document to a physical printer.

## Technology Stack

- **C++** — client and server applications
- **rpclib** — remote procedure call communication
- **Crypto++** — SHA-256 hashing and Base64 encoding
- **Standard C++ libraries** — containers, strings, streams, and time utilities

The repository does not include a CMake project or other build configuration. Install the rpclib and Crypto++ development packages and configure compiler include/library paths for your environment.

## Build and Run

### Requirements

- A C++ compiler with support for the language features used in the source.
- rpclib (RPC client and server headers/libraries).
- Crypto++ development headers and library.
- A terminal for running the server and client in separate processes.

### 1. Clone the repository

```bash
git clone https://github.com/Ren2212/Data-Security-Access-Control.git
cd Data-Security-Access-Control
```

### 2. Enter the source directory

```bash
cd "Data Security-Access Control"
```

### 3. Compile the ACL pair

Example GCC commands (adjust include and library paths to match your installation):

```bash
g++ -std=c++17 ACL_server.cc -o acl_server -lrpc -lcryptopp
g++ -std=c++17 ACL_client.cc -o acl_client -lrpc
```

### 4. Compile the RBAC pair

```bash
g++ -std=c++17 RBAC_server.cc -o rbac_server -lrpc -lcryptopp
g++ -std=c++17 RBAC_client.cc -o rbac_client -lrpc
```

Depending on how rpclib was installed, you may need additional linker flags or a different RPC library name. These commands are starting points, not a tested cross-platform build configuration.

### 5. Prepare runtime data files

The server expects a `pass` file containing account records in the format:

```text
username salt base64_password_digest
```

The ACL server also expects `permissionlist.acl`. The RBAC server expects both `permissionlist.acl` and `identities`.

These runtime files are not included in the repository root. The source contains commented-out sample account-generation code; it is not automatically executed. Prepare valid test data before starting the server. Keep credentials and permission files in the server's working directory.

### 6. Start the server and client

For ACL, open two terminals in the source directory.

Terminal 1:

```bash
./acl_server
```

Terminal 2:

```bash
./acl_client
```

For RBAC, use `./rbac_server` and `./rbac_client` instead.

Both clients connect to `localhost` on port `55555`. The server and client must be able to reach each other at that address and port.

## How the Authorization Flow Works

```text
Client
  |
  | username + password
  v
Authentication RPC
  |
  | validate password digest
  v
Session token issued
  |
  | protected request + token
  v
Token validation
  |
  +--> ACL: username -> user permissions
  |
  +--> RBAC: username -> role -> role permissions
  |
  v
Allow or deny requested operation
```

The server returns status values to indicate the result of a request:

| Return value | Meaning |
| --- | --- |
| `0` | Success |
| `-1` | Server is not running |
| `-2` | Client is not authenticated |
| `-3` | User does not have permission |
| `1` | Operation failed or requested item was not found (depending on operation) |

## Security Notes and Limitations

This is an educational demonstration of authentication and access-control concepts, not a production-ready security system. The source comments explicitly note that input sanitization and some error checks are outside the project's main focus.

Important limitations to consider:

- **Password hashing:** a single SHA-256 hash with a salt is not suitable for production password storage. Use a password-hashing KDF such as Argon2id, scrypt, or bcrypt.
- **Predictable randomness:** the servers seed the C pseudo-random generator with a fixed value for reproducible testing. This is unsuitable for generating security-sensitive salts or session tokens.
- **Transport security:** the RPC connection is not configured with TLS. Credentials and session tokens should not be sent over an untrusted network in this form.
- **Runtime credentials:** account-file creation code is commented out, so the required `pass` file must be provisioned separately.
- **File parsing:** permission and identity files are read with simple stream parsing. Malformed or missing files are not handled robustly.
- **Authorization checks:** access-control logic should validate both token existence and permission lookup without creating implicit map entries for unknown users or roles.
- **Input validation:** printer names, job identifiers, and configuration parameters are not comprehensively validated.
- **Concurrency:** shared in-memory maps and session state need synchronization and careful handling if multiple RPC requests are processed concurrently.
- **In-memory state:** printer queues, statuses, configuration, and active sessions are not persisted across server restarts.

Do not deploy this implementation to protect real accounts, documents, printers, or services without a substantial security redesign and review.

## Possible Improvements

- Add a reproducible CMake build and dependency setup guide.
- Provide safe account provisioning and secure credential storage.
- Replace SHA-256 password hashing with a modern password KDF and cryptographically secure salt generation.
- Generate session tokens using a cryptographically secure random-number generator.
- Protect RPC traffic with TLS and add session expiration/revocation policies.
- Validate permission-file syntax and fail safely when configuration files are missing or malformed.
- Add tests for allowed and denied operations in both ACL and RBAC modes.
- Add audit logs for authentication attempts and authorization decisions.
- Improve input validation, error handling, and thread safety.
- Compare ACL and RBAC behavior using the same users, roles, and test scenarios.

## License

No license is currently specified in the repository. Unless a license is added, the project remains subject to the applicable default copyright rules.
