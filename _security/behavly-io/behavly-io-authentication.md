---
anonymous_access: false
api_key_in: []
api_specs:
- filename: behavly-io-charts-api-openapi.yml
  format: yaml
  label: Behavly Charts API
  slug: behavly-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-charts-api-openapi.yml
- filename: behavly-io-contacts-patterns-api-openapi.yml
  format: yaml
  label: Behavly Contacts & patterns API
  slug: behavly-io-contacts-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-contacts-patterns-api-openapi.yml
- filename: behavly-io-insights-tracking-api-openapi.yml
  format: yaml
  label: Behavly Insights & tracking API
  slug: behavly-io-insights-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-insights-tracking-api-openapi.yml
- filename: behavly-io-one-time-campaigns-api-openapi.yml
  format: yaml
  label: Behavly One-time campaigns API
  slug: behavly-io-one-time-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-one-time-campaigns-api-openapi.yml
- filename: behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
  format: yaml
  label: Behavly Pattern & Trigger Campaigns, triggers API
  slug: behavly-io-pattern-trigger-campaigns-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
- filename: behavly-io-senders-api-openapi.yml
  format: yaml
  label: Behavly Senders API
  slug: behavly-io-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-senders-api-openapi.yml
- filename: behavly-io-team-settings-api-openapi.yml
  format: yaml
  label: Behavly Team & settings API
  slug: behavly-io-team-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-team-settings-api-openapi.yml
- filename: behavly-io-templates-brand-api-openapi.yml
  format: yaml
  label: Behavly Templates & brand API
  slug: behavly-io-templates-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-templates-brand-api-openapi.yml
- filename: behavly-io-unibox-api-openapi.yml
  format: yaml
  label: Behavly Unibox API
  slug: behavly-io-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-unibox-api-openapi.yml
- filename: behavly-io-workspace-api-openapi.yml
  format: yaml
  label: Behavly Workspace API
  slug: behavly-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Behavly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Behavly secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Behavly
provider_slug: behavly-io
scheme_count: 2
schemes:
- description: A Behavly API key from Settings → API.
  format: Bearer YOUR_API_KEY
  header: Authorization
  key_management: Created under Settings → API; shown once; revocable; Workspace access switch disables all keys.
  key_types:
  - Read & write
  - Read only
  - Send events only
  name: bearerAuth
  scheme: bearer
  server_side_only: send_event and send_events refuse browser calls (browser_not_allowed).
  sources:
  - openapi/behavly-io-openapi.yml
  type: http
- applies_to: https://behavly.io/api/mcp
  discovery: https://behavly.io/.well-known/oauth-authorization-server
  dynamic_client_registration: https://behavly.io/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://behavly.io/oauth/authorize
      scopes:
        mcp: MCP server access
      tokenUrl: https://behavly.io/api/oauth/token
  name: mcpOAuth
  pkce: S256
  sources:
  - https://behavly.io/.well-known/oauth-authorization-server
  - https://behavly.io/.well-known/oauth-protected-resource
  type: oauth2
slug: behavly-io-authentication
source_filename: behavly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://behavly.io/api/v1/docs ; https://behavly.io/help-center/agent/connect-ai-apps-mcp\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A Behavly API key from Settings → API.\n  sources:\n  - openapi/behavly-io-openapi.yml\n  header: Authorization\n  format: Bearer YOUR_API_KEY\n  key_types:\n  - Read & write\n  - Read only\n  - Send events only\n  key_management: Created under Settings → API; shown once; revocable; Workspace access switch disables all keys.\n  server_side_only: send_event and send_events refuse browser calls (browser_not_allowed).\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://behavly.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://behavly.io/oauth/authorize\n      tokenUrl: https://behavly.io/api/oauth/token\n      scopes:\n        mcp: MCP server access\n  pkce: S256\n  dynamic_client_registration:\
  \ https://behavly.io/api/oauth/register\n  discovery: https://behavly.io/.well-known/oauth-authorization-server\n  sources:\n  - https://behavly.io/.well-known/oauth-authorization-server\n  - https://behavly.io/.well-known/oauth-protected-resource\ndocs: https://behavly.io/api/v1/docs\n"
source_yaml_url: https://artifacts.apis.io/behavly-io/authentication/behavly-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Product Analytics
- Email Marketing
- Lifecycle Email
- Heatmaps
- Software-as-a-Service
- MCP
- AI Agents
---
