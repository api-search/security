---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phone-harness-account-api-openapi.yml
  format: yaml
  label: Phone Harness Account API
  slug: phone-harness-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-account-api-openapi.yml
- filename: phone-harness-adb-api-openapi.yml
  format: yaml
  label: Phone Harness ADB API
  slug: phone-harness-adb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-adb-api-openapi.yml
- filename: phone-harness-history-api-openapi.yml
  format: yaml
  label: Phone Harness History API
  slug: phone-harness-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-history-api-openapi.yml
- filename: phone-harness-imessage-api-openapi.yml
  format: yaml
  label: Phone Harness I Message API
  slug: phone-harness-imessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-imessage-api-openapi.yml
- filename: phone-harness-phone-api-openapi.yml
  format: yaml
  label: Phone Harness Phone API
  slug: phone-harness-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-phone-api-openapi.yml
- filename: phone-harness-service-api-openapi.yml
  format: yaml
  label: Phone Harness Service API
  slug: phone-harness-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-service-api-openapi.yml
- filename: phone-harness-sessions-api-openapi.yml
  format: yaml
  label: Phone Harness Sessions API
  slug: phone-harness-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-sessions-api-openapi.yml
auth_types: []
description: Phone Harness uses a Bearer token API key passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Phone Harness Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phone Harness declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Phone Harness
provider_slug: phone-harness
scheme_count: 4
schemes:
- evidence: 'Authorization: Bearer $PHONE_HARNESS_API_KEY'
  header: Authorization
  how_to_obtain: API key from Dashboard → API keys
  key_prefix: pck_
  location: header
  name: Authorization
  scope: A key acts as your account. ... Keys are not scoped to individual phones and do not have separate read-only permissions.
  spec_scheme: ApiKey
  type: http-bearer
- description: Limited view grant carried in a session watch_url; reads only its one session (metadata, snapshots, view-only live view).
  docs: https://phone-harness.com/docs/authentication
  location: query
  name: token
  spec_scheme: ViewGrant
  type: apiKey
- applies_to: https://mcp.phone-harness.com/mcp
  authorization_server: https://clerk.phone-harness.com
  docs: https://phone-harness.com/docs/guides/mcp-server
  name: MCP OAuth sign-in
  note: Sign-in can start, use and stop phones and read the account; account management answers 403 scope_limited.
  protected_resource_metadata: https://mcp.phone-harness.com/.well-known/oauth-protected-resource/mcp
  scopes:
  - phone:drive
  type: oauth2
- docs: https://phone-harness.com/docs/authentication
  location: header
  name: Clerk session JWT
  note: Dashboard uses a Clerk session token with the same bearer header; use an API key for server integrations.
  type: http-bearer
slug: phone-harness-authentication
source_filename: phone-harness-authentication.yml
source_heading: Authentication Profile
source_url: https://phone-harness.com/docs/api-reference/imessage/run-imessage-setup
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://phone-harness.com/docs/authentication\nsources:\n- https://phone-harness.com/docs/api-reference/imessage/run-imessage-setup\n- https://phone-harness.com/docs/authentication\n- https://phone-harness.com/docs/guides/mcp-server\n- https://phone-harness.com/docs/openapi.json\n- https://phone-harness.com/docs/quickstart\ndescription: Phone Harness uses a Bearer token API key passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization: Bearer $PHONE_HARNESS_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: API key from Dashboard → API keys\n  key_prefix: pck_\n  spec_scheme: ApiKey\n  scope: A key acts as your account. ... Keys are not scoped to individual phones and do not have separate read-only permissions.\n- type: apiKey\n  name: token\n  location: query\n  spec_scheme: ViewGrant\n  description:\
  \ Limited view grant carried in a session watch_url; reads only its one session (metadata, snapshots, view-only live view).\n  docs: https://phone-harness.com/docs/authentication\n- type: oauth2\n  name: MCP OAuth sign-in\n  scopes:\n  - phone:drive\n  authorization_server: https://clerk.phone-harness.com\n  protected_resource_metadata: https://mcp.phone-harness.com/.well-known/oauth-protected-resource/mcp\n  applies_to: https://mcp.phone-harness.com/mcp\n  note: Sign-in can start, use and stop phones and read the account; account management answers 403 scope_limited.\n  docs: https://phone-harness.com/docs/guides/mcp-server\n- type: http-bearer\n  name: Clerk session JWT\n  location: header\n  note: Dashboard uses a Clerk session token with the same bearer header; use an API key for server integrations.\n  docs: https://phone-harness.com/docs/authentication\ndocs: https://phone-harness.com/docs/authentication\nname: Phone Harness authentication\n"
source_yaml_url: https://artifacts.apis.io/phone-harness/authentication/phone-harness-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Mobile Devices
- Cloud Phones
- Android
- I Phone
- I Message
- AI Agents
- Device Automation
- MCP
---
