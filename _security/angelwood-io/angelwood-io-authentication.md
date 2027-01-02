---
anonymous_access: false
api_key_in: []
api_specs:
- filename: angelwood-io-clients-api-openapi.yml
  format: yaml
  label: Angelwood Clients API
  slug: angelwood-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-clients-api-openapi.yml
- filename: angelwood-io-invoices-api-openapi.yml
  format: yaml
  label: Angelwood Invoices API
  slug: angelwood-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-invoices-api-openapi.yml
- filename: angelwood-io-me-api-openapi.yml
  format: yaml
  label: Angelwood Me API
  slug: angelwood-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-me-api-openapi.yml
- filename: angelwood-io-projects-api-openapi.yml
  format: yaml
  label: Angelwood Projects API
  slug: angelwood-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-projects-api-openapi.yml
- filename: angelwood-io-tasks-api-openapi.yml
  format: yaml
  label: Angelwood Tasks API
  slug: angelwood-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-tasks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Angelwood Authentication
name_suffix: Authentication
oauth_flows: []
overview: Angelwood secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Angelwood
provider_slug: angelwood-io
scheme_count: 2
schemes:
- description: 'An Angelwood API key, sent as "Authorization: Bearer sk_live_...".'
  issued: Created in Angelwood under Settings, with Read, Write or Admin permission.
  key_prefix: sk_live_
  lifetime: It stops working when it is revoked, when it expires, or when the person who created it is no longer an active member of the organization.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/angelwood-io-openapi.yml
  - https://angelwood.io/docs/api.md
  surface: REST API and CLI
  tenancy: A key acts inside the one organization it was created in.
  type: http
- authorization_endpoint: https://clerk.angelwood.io/oauth/authorize
  authorization_server: https://clerk.angelwood.io
  description: OAuth sign-in with your own Angelwood account. API keys are not accepted.
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  name: mcpOAuth
  protected_resource_metadata: https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - profile
  - email
  sources:
  - https://angelwood.io/docs/mcp.md
  - https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp
  - https://clerk.angelwood.io/.well-known/oauth-authorization-server
  surface: MCP server (https://mcp.angelwood.io/mcp)
  token_endpoint: https://clerk.angelwood.io/oauth/token
  type: oauth2
slug: angelwood-io-authentication
source_filename: angelwood-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Angelwood authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/angelwood-io-openapi.yml\n- https://angelwood.io/docs/api.md\n- https://angelwood.io/docs/mcp.md\n- https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp\ndocs: https://angelwood.io/docs/api.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  surface: REST API and CLI\n  description: 'An Angelwood API key, sent as \"Authorization: Bearer sk_live_...\".'\n  key_prefix: sk_live_\n  issued: Created in Angelwood under Settings, with Read, Write or Admin permission.\n  lifetime: It stops working when it is revoked, when it expires, or when the person who created it is no longer an active member of the organization.\n  tenancy: A key acts inside the one organization it was created in.\n  sources:\n  - openapi/angelwood-io-openapi.yml\n  - https://angelwood.io/docs/api.md\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server\
  \ (https://mcp.angelwood.io/mcp)\n  description: OAuth sign-in with your own Angelwood account. API keys are not accepted.\n  authorization_server: https://clerk.angelwood.io\n  authorization_endpoint: https://clerk.angelwood.io/oauth/authorize\n  token_endpoint: https://clerk.angelwood.io/oauth/token\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  protected_resource_metadata: https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp\n  scopes: [profile, email]\n  sources:\n  - https://angelwood.io/docs/mcp.md\n  - https://mcp.angelwood.io/.well-known/oauth-protected-resource/mcp\n  - https://clerk.angelwood.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/angelwood-io/authentication/angelwood-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Client Portals
- Professional Services
- Project Management
- Invoicing
- Time Tracking
- MCP
- Agencies
---
