---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mountable-io-browser-auth-api-openapi.yml
  format: yaml
  label: mountable.io Browser Auth API
  slug: mountable-io-browser-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mountable-io/openapi/mountable-io-browser-auth-api-openapi.yml
- filename: mountable-io-client-api-openapi.yml
  format: yaml
  label: mountable.io Client API
  slug: mountable-io-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mountable-io/openapi/mountable-io-client-api-openapi.yml
- filename: mountable-io-console-api-openapi.yml
  format: yaml
  label: mountable.io Console API
  slug: mountable-io-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mountable-io/openapi/mountable-io-console-api-openapi.yml
- filename: mountable-io-diagnostics-api-openapi.yml
  format: yaml
  label: mountable.io Diagnostics API
  slug: mountable-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mountable-io/openapi/mountable-io-diagnostics-api-openapi.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: mountable.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: mountable.io secures its APIs with http and apiKey across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: mountable.io
provider_slug: mountable-io
scheme_count: 6
schemes:
- bearerFormat: mtblat_<JWT>
  description: Human CLI access token from the device login flow; include the mtblat_ prefix.
  name: CliAccessToken
  scheme: bearer
  type: http
- bearerFormat: mtblm_<opaque>
  description: Organisation management key for provisioning services. Only operations advertising this scheme accept it; it works while its creator is an owner or admin.
  name: ManagementKey
  scheme: bearer
  type: http
- description: Secure HttpOnly browser session. Browsers send it with credentials included; cookie-authenticated writes require Origin equal to the public origin. Not an MCP credential.
  in: cookie
  name: ConsoleSession
  parameter: __Host-fsit_session
  type: apiKey
- bearerFormat: mtbl_<opaque>
  description: Organisation API key. Only operations advertising this scheme accept keys; filesystem grants and creator authority still apply.
  name: ApiKey
  scheme: bearer
  type: http
- bearerFormat: mtblst_…
  description: 'Bearer credential of the files API, returned once by POST /api/v1/mount-sessions with "credential": "token". Not in the OpenAPI document.'
  docs: https://mountable.io/docs/api#session-tokens
  name: SessionToken
  scheme: bearer
  type: http
- description: Per-filesystem S3 access key pair for https://s3.mountable.io (region auto).
  docs: https://mountable.io/docs/s3
  name: S3Key
  type: aws-sigv4
slug: mountable-io-authentication
source_filename: mountable-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mountable.io/docs/api\ndocs: https://mountable.io/docs/permissions\nsummary:\n  types:\n  - http\n  - apiKey\n  key_prefixes:\n    mtbl_: API key (backend; tickets, sessions, files, webhooks)\n    mtblm_: 'management key (provisioning: filesystems, keys, grants)'\n    mtblat_: CLI access token (device login)\n    mtblst_: session token for the files API\n    whsec_: webhook signing secret\nschemes:\n- name: CliAccessToken\n  type: http\n  scheme: bearer\n  bearerFormat: mtblat_<JWT>\n  description: Human CLI access token from the device login flow; include the mtblat_ prefix.\n- name: ManagementKey\n  type: http\n  scheme: bearer\n  bearerFormat: mtblm_<opaque>\n  description: Organisation management key for provisioning services. Only operations advertising this scheme accept it; it works while its creator is an owner or admin.\n- name: ConsoleSession\n  type: apiKey\n  in: cookie\n  parameter: __Host-fsit_session\n\
  \  description: Secure HttpOnly browser session. Browsers send it with credentials included; cookie-authenticated writes require Origin equal to the public origin. Not an MCP credential.\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: mtbl_<opaque>\n  description: Organisation API key. Only operations advertising this scheme accept keys; filesystem grants and creator authority still apply.\n- name: SessionToken\n  type: http\n  scheme: bearer\n  bearerFormat: mtblst_…\n  description: 'Bearer credential of the files API, returned once by POST /api/v1/mount-sessions with \"credential\": \"token\". Not in the OpenAPI document.'\n  docs: https://mountable.io/docs/api#session-tokens\n- name: S3Key\n  type: aws-sigv4\n  description: Per-filesystem S3 access key pair for https://s3.mountable.io (region auto).\n  docs: https://mountable.io/docs/s3\nflows:\n  cli_login: OAuth device authorization flow via POST /auth/device/code and /auth/device/token (form encoding); a code valid\
  \ for ten minutes; a CLI login lasts up to thirty days with short-lived access tokens renewed automatically.\n  console: email link (single-use, 15 minutes) or Google sign-in\nerrors:\n  '401': unauthenticated (revoked/expired key)\n  '403':\n  - management_key_required\n  - api_key_required\n  - api_key_forbidden\n"
source_yaml_url: https://artifacts.apis.io/mountable-io/authentication/mountable-io-authentication.yml
summary_line: http/apiKey · 6 schemes
tags:
- Company
- Filesystem
- Storage
- AI Agents
- Sandbox
- MCP
- S3
- Developer Tools
---
