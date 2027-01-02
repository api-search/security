---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Synnax Authentication
name_suffix: Authentication
oauth_flows: []
overview: Synnax declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Synnax
provider_slug: synnax
scheme_count: 4
schemes:
- description: 'An API key lets a script log in with no password; the client gets the permissions of the user that owns the key. Keys are created in the Console (Manage sign-in), by sy login, or shown by Synnax Desktop. Example placeholder in docs: syk_...'
  env_var: SYNNAX_API_KEY
  name: API key
  type: apiKey
- description: The client logs in with the username and password of a user on the Core and receives a session token. Give an API key or a username and password, not both.
  name: Username and password
  scheme: basic-login
  type: http
- description: In Node.js, Deno, and Bun, the client sends its session token in the Authorization header of each stream connection. A browser client sends the token in the Sec-WebSocket-Protocol header. The client never puts the token in the URL.
  name: Session token
  type: session-token
- description: secure / ca_cert options (SYNNAX_SECURE, SYNNAX_CA_CERT) turn on TLS to a Core that serves a certificate; Enterprise Cores can serve self-signed CA certificates.
  docs: https://docs.synnaxlabs.com/reference/enterprise/tls
  name: TLS
  type: mutualTLS-optional
slug: synnax-authentication
source_filename: synnax-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.synnaxlabs.com/reference/client/connect.md\ndocs: https://docs.synnaxlabs.com/reference/client/connect\nschemes:\n- type: apiKey\n  name: API key\n  description: 'An API key lets a script log in with no password; the client gets the permissions of the user that owns the key. Keys are created in the Console (Manage sign-in), by sy login, or shown by Synnax Desktop. Example placeholder in docs: syk_...'\n  env_var: SYNNAX_API_KEY\n- type: http\n  scheme: basic-login\n  name: Username and password\n  description: The client logs in with the username and password of a user on the Core and receives a session token. Give an API key or a username and password, not both.\n- type: session-token\n  name: Session token\n  description: In Node.js, Deno, and Bun, the client sends its session token in the Authorization header of each stream connection. A browser client sends the token in the Sec-WebSocket-Protocol header. The\
  \ client never puts the token in the URL.\n- type: mutualTLS-optional\n  name: TLS\n  description: secure / ca_cert options (SYNNAX_SECURE, SYNNAX_CA_CERT) turn on TLS to a Core that serves a certificate; Enterprise Cores can serve self-signed CA certificates.\n  docs: https://docs.synnaxlabs.com/reference/enterprise/tls\nroles:\n  docs: https://docs.synnaxlabs.com/reference/enterprise/users\n  roles:\n  - Owner\n  - Engineer\n  - Operator\n  - Driver\n  - Viewer\n  note: Role permissions table on the Users page; not OAuth scopes.\ngrpc_services:\n- AuthSessionCreateService\n- AuthSessionDeleteService\n- AuthAPIKeyCreateService\n- AuthAPIKeyRetrieveService\n- AuthAPIKeyDeleteService\n- AuthAPIKeyRotateService\nnote: Self-hosted Core; no hosted OAuth authorization server. Service names from grpc/synnax-auth.proto (synnaxlabs/synnax core/pkg/transport/grpc/auth/auth.proto).\n"
source_yaml_url: https://artifacts.apis.io/synnax/authentication/synnax-authentication.yml
summary_line: 4 schemes
tags:
- Data Acquisition
- Industrial Automation
- Real-Time Monitoring
- Device Integration
- SDK
- Control Systems
- Test Automation
---
