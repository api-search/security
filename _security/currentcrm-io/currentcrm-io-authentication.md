---
anonymous_access: false
api_key_in: []
api_specs:
- filename: currentcrm-io-activity-api-openapi.yml
  format: yaml
  label: Current Activity API
  slug: currentcrm-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-activity-api-openapi.yml
- filename: currentcrm-io-calls-api-openapi.yml
  format: yaml
  label: Current Calls API
  slug: currentcrm-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-calls-api-openapi.yml
- filename: currentcrm-io-me-api-openapi.yml
  format: yaml
  label: Current Me API
  slug: currentcrm-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-me-api-openapi.yml
- filename: currentcrm-io-numbers-api-openapi.yml
  format: yaml
  label: Current Numbers API
  slug: currentcrm-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-numbers-api-openapi.yml
- filename: currentcrm-io-people-api-openapi.yml
  format: yaml
  label: Current People API
  slug: currentcrm-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-people-api-openapi.yml
- filename: currentcrm-io-prospects-api-openapi.yml
  format: yaml
  label: Current Prospects API
  slug: currentcrm-io-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-prospects-api-openapi.yml
- filename: currentcrm-io-webhooks-api-openapi.yml
  format: yaml
  label: Current Webhooks API
  slug: currentcrm-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Current Authentication
name_suffix: Authentication
oauth_flows: []
overview: Current secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Current
provider_slug: currentcrm-io
scheme_count: 2
schemes:
- access_levels:
  - read only
  - read and write
  description: A Current API key, cur_live_..., from Settings → API.
  issued_at: Settings → API (owners and admins)
  key_prefix: cur_live_
  name: apiKey
  scheme: bearer
  scope: one workspace; acts as the person who made it
  sources:
  - openapi/currentcrm-io-openapi.yml
  - https://currentcrm.io/developers.md
  storage: Current stores only a hash
  type: http
- applies_to: https://currentcrm.io/mcp
  authorization_endpoint: https://currentcrm.io/api/oauth/authorize
  dynamic_client_registration: https://currentcrm.io/api/oauth/register
  flows:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  pkce: S256
  scopes:
  - current
  sources:
  - https://currentcrm.io/.well-known/oauth-authorization-server
  - https://currentcrm.io/help/claude
  token_endpoint: https://currentcrm.io/api/oauth/token
  type: oauth2
slug: currentcrm-io-authentication
source_filename: currentcrm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://currentcrm.io/developers.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Current API key, cur_live_..., from Settings → API.\n  sources:\n  - openapi/currentcrm-io-openapi.yml\n  - https://currentcrm.io/developers.md\n  key_prefix: cur_live_\n  access_levels:\n  - read only\n  - read and write\n  issued_at: Settings → API (owners and admins)\n  scope: one workspace; acts as the person who made it\n  storage: Current stores only a hash\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://currentcrm.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: https://currentcrm.io/api/oauth/register\n  authorization_endpoint: https://currentcrm.io/api/oauth/authorize\n  token_endpoint: https://currentcrm.io/api/oauth/token\n  scopes:\n  - current\n  sources:\n  - https://currentcrm.io/.well-known/oauth-authorization-server\n\
  \  - https://currentcrm.io/help/claude\ndocs: https://currentcrm.io/developers\ndocs_mcp: https://currentcrm.io/help/claude\n"
source_yaml_url: https://artifacts.apis.io/currentcrm-io/authentication/currentcrm-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- CRM
- Sales
- Power Dialer
- Cold-Calling
- Telephony
- MCP
- Webhook
---
