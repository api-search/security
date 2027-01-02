---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getfurnace-io-api-keys-api-openapi.yml
  format: yaml
  label: Furnace API keys API
  slug: getfurnace-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-api-keys-api-openapi.yml
- filename: getfurnace-io-block-list-api-openapi.yml
  format: yaml
  label: Furnace Block list API
  slug: getfurnace-io-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-block-list-api-openapi.yml
- filename: getfurnace-io-campaigns-api-openapi.yml
  format: yaml
  label: Furnace Campaigns API
  slug: getfurnace-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-campaigns-api-openapi.yml
- filename: getfurnace-io-feedback-api-openapi.yml
  format: yaml
  label: Furnace Feedback API
  slug: getfurnace-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-feedback-api-openapi.yml
- filename: getfurnace-io-flow-api-openapi.yml
  format: yaml
  label: Furnace Flow API
  slug: getfurnace-io-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-flow-api-openapi.yml
- filename: getfurnace-io-inbox-api-openapi.yml
  format: yaml
  label: Furnace Inbox API
  slug: getfurnace-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-inbox-api-openapi.yml
- filename: getfurnace-io-jobs-api-openapi.yml
  format: yaml
  label: Furnace Jobs API
  slug: getfurnace-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-jobs-api-openapi.yml
- filename: getfurnace-io-lead-fields-api-openapi.yml
  format: yaml
  label: Furnace Lead fields API
  slug: getfurnace-io-lead-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-lead-fields-api-openapi.yml
- filename: getfurnace-io-lead-lists-api-openapi.yml
  format: yaml
  label: Furnace Lead Lists API
  slug: getfurnace-io-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-lead-lists-api-openapi.yml
- filename: getfurnace-io-leads-api-openapi.yml
  format: yaml
  label: Furnace Leads API
  slug: getfurnace-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-leads-api-openapi.yml
- filename: getfurnace-io-mailboxes-api-openapi.yml
  format: yaml
  label: Furnace Mailboxes API
  slug: getfurnace-io-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-mailboxes-api-openapi.yml
- filename: getfurnace-io-meta-api-openapi.yml
  format: yaml
  label: Furnace Meta API
  slug: getfurnace-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-meta-api-openapi.yml
- filename: getfurnace-io-people-api-openapi.yml
  format: yaml
  label: Furnace People API
  slug: getfurnace-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-people-api-openapi.yml
- filename: getfurnace-io-stats-api-openapi.yml
  format: yaml
  label: Furnace Stats API
  slug: getfurnace-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-stats-api-openapi.yml
- filename: getfurnace-io-webhooks-api-openapi.yml
  format: yaml
  label: Furnace Webhooks API
  slug: getfurnace-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Furnace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Furnace secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Furnace
provider_slug: getfurnace-io
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'Use an account API key in the Authorization header: `Authorization: Bearer f_...`.'
  failure: A missing, revoked, expired, or unknown key returns 401 with an authentication_error.
  key_prefix: f_
  name: bearerAuth
  obtain: Create an API key in Furnace under Settings → Developers → API keys.
  scheme: bearer
  sources:
  - openapi/getfurnace-io-openapi.yml
  type: http
- authorization_endpoint: https://mcp.getfurnace.io/oauth/authorize
  flows:
  - authorization_code
  metadata: https://mcp.getfurnace.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://mcp.getfurnace.io/oauth/register
  scopes:
  - furnace.mcp
  sources:
  - https://mcp.getfurnace.io/.well-known/oauth-authorization-server
  - https://api.getfurnace.io/docs/guides/mcp/
  surface: https://mcp.getfurnace.io/mcp
  token_endpoint: https://mcp.getfurnace.io/oauth/token
  type: oauth2
slug: getfurnace-io-authentication
source_filename: getfurnace-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/getfurnace-io-openapi.yml\n- https://api.getfurnace.io/docs/guides/authentication/\n- https://api.getfurnace.io/docs/guides/mcp/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'Use an account API key in the Authorization header: `Authorization:\n    Bearer f_...`.'\n  sources:\n  - openapi/getfurnace-io-openapi.yml\n  key_prefix: f_\n  obtain: Create an API key in Furnace under Settings → Developers → API keys.\n  failure: A missing, revoked, expired, or unknown key returns 401 with an authentication_error.\n- name: mcpOAuth\n  type: oauth2\n  surface: https://mcp.getfurnace.io/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  scopes:\n  - furnace.mcp\n  authorization_endpoint: https://mcp.getfurnace.io/oauth/authorize\n  token_endpoint: https://mcp.getfurnace.io/oauth/token\n  registration_endpoint: https://mcp.getfurnace.io/oauth/register\n\
  \  metadata: https://mcp.getfurnace.io/.well-known/oauth-authorization-server\n  sources:\n  - https://mcp.getfurnace.io/.well-known/oauth-authorization-server\n  - https://api.getfurnace.io/docs/guides/mcp/\ndocs: https://api.getfurnace.io/docs/guides/authentication/\n"
source_yaml_url: https://artifacts.apis.io/getfurnace-io/authentication/getfurnace-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Cold Email
- Email Deliverability
- Sales Engagement
- Outbound Sales
- Lead Generation
- MCP
- Webhook
---
