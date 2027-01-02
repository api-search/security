---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blujay-io-attachments-api-openapi.yml
  format: yaml
  label: Blujay Attachments API
  slug: blujay-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-attachments-api-openapi.yml
- filename: blujay-io-auth-api-openapi.yml
  format: yaml
  label: Blujay Auth API
  slug: blujay-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-auth-api-openapi.yml
- filename: blujay-io-calls-api-openapi.yml
  format: yaml
  label: Blujay Calls API
  slug: blujay-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-calls-api-openapi.yml
- filename: blujay-io-capability-api-openapi.yml
  format: yaml
  label: Blujay Capability API
  slug: blujay-io-capability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-capability-api-openapi.yml
- filename: blujay-io-chats-api-openapi.yml
  format: yaml
  label: Blujay Chats API
  slug: blujay-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-chats-api-openapi.yml
- filename: blujay-io-contacts-api-openapi.yml
  format: yaml
  label: Blujay Contacts API
  slug: blujay-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-contacts-api-openapi.yml
- filename: blujay-io-messages-api-openapi.yml
  format: yaml
  label: Blujay Messages API
  slug: blujay-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-messages-api-openapi.yml
- filename: blujay-io-partners-api-openapi.yml
  format: yaml
  label: Blujay Partners API
  slug: blujay-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-partners-api-openapi.yml
- filename: blujay-io-phone-numbers-api-openapi.yml
  format: yaml
  label: Blujay Phone Numbers API
  slug: blujay-io-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-phone-numbers-api-openapi.yml
- filename: blujay-io-team-members-api-openapi.yml
  format: yaml
  label: Blujay Team Members API
  slug: blujay-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-team-members-api-openapi.yml
- filename: blujay-io-vcards-api-openapi.yml
  format: yaml
  label: Blujay V Cards API
  slug: blujay-io-vcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-vcards-api-openapi.yml
- filename: blujay-io-webhooks-api-openapi.yml
  format: yaml
  label: Blujay Webhooks API
  slug: blujay-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-webhooks-api-openapi.yml
- filename: blujay-io-workflows-api-openapi.yml
  format: yaml
  label: Blujay Workflows API
  slug: blujay-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blujay-io/openapi/blujay-io-workflows-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Blujay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blujay secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Blujay
provider_slug: blujay-io
scheme_count: 2
schemes:
- bearerFormat: blu_...
  description: 'Your workspace API key, sent as `Authorization: Bearer blu_...`. Workspace admins can find it in the Blujay app under **API**.


    An API key has full access to your workspace and works on every endpoint. There is no test mode: every key sends real messages and changes real data, so keep it secret and use it only from your server.


    Each API key can make 600 read requests and 120 write requests per mi'
  name: PublicApiKey
  scheme: bearer
  sources:
  - openapi/blujay-io-openapi.yml
  type: http
- applies_to: https://api.blujay.io/mcp
  authorization_server_metadata: https://api.blujay.io/.well-known/oauth-authorization-server
  dynamic_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: MCP OAuth
  pkce: S256
  scopes:
  - workspace:read
  - phone_numbers:read
  - messages:read
  - messages:send
  - contacts:read
  - contacts:write
  sources:
  - https://api.blujay.io/.well-known/oauth-protected-resource
  - https://docs.blujay.io/mcp-server.md
  type: oauth2
slug: blujay-io-authentication
source_filename: blujay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.blujay.io/authentication.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: PublicApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: blu_...\n  description: 'Your workspace API key, sent as `Authorization: Bearer blu_...`. Workspace admins can find it in the Blujay app under **API**.\n\n\n    An API key has full access to your workspace and works on every endpoint. There is no test mode: every key sends real messages and changes real data, so keep it secret and use it only from your server.\n\n\n    Each API key can make 600 read requests and 120 write requests per mi'\n  sources:\n  - openapi/blujay-io-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://api.blujay.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_registration: true\n  authorization_server_metadata: https://api.blujay.io/.well-known/oauth-authorization-server\n  scopes:\n  -\
  \ workspace:read\n  - phone_numbers:read\n  - messages:read\n  - messages:send\n  - contacts:read\n  - contacts:write\n  sources:\n  - https://api.blujay.io/.well-known/oauth-protected-resource\n  - https://docs.blujay.io/mcp-server.md\ndocs: https://docs.blujay.io/authentication\nkey_management:\n  per_workspace: One API key per workspace, always live; only owners and admins can view it under app.blujay.io/developer-tools\n  rotation: Email support@blujay.io to replace a leaked key\n  env_var: BLUJAY_API_KEY\n  browser: Server only; browsers cannot call the API\n  failed_auth_limit: 60 per minute per IP address\n  errors:\n  - UNAUTHORIZED\n  - API_KEY_REVOKED\n  - API_KEY_EXPIRED\npartner_keys:\n  header: Blujay-Workspace\n  roles:\n  - admin\n  - messaging\n  docs: https://docs.blujay.io/partners/overview\n"
source_yaml_url: https://artifacts.apis.io/blujay-io/authentication/blujay-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Messaging
- I Message
- SMS
- RCS
- Sales
- CRM
- Webhook
- MCP
---
