---
anonymous_access: false
api_key_in: []
api_specs:
- filename: popl-events-api-openapi.yml
  format: yaml
  label: Popl Events API
  slug: popl-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-events-api-openapi.yml
- filename: popl-pub-api-openapi.yml
  format: yaml
  label: Popl Pub API
  slug: popl-pub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-pub-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Popl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Popl secures its APIs with http, apiKey, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Popl
provider_slug: popl
scheme_count: 4
schemes:
- api: Target
  description: 'Your Target API key (tgt_…), as `Authorization: Bearer tgt_…`.'
  key_prefix: tgt_
  name: apiKey
  onboarding: Request a key at https://target.popl.co/docs#get-a-key; Popl emails it.
  scheme: bearer
  sources:
  - openapi/popl-target-openapi.yml
  type: http
- api: Popl API
  description: 'Per-account API key generated in the Popl dashboard (Admin > API Keys) by a Full Team Admin, passed as "Authorization: {your_api_key}".'
  header: Authorization
  in: header
  name: poplApiKey
  sources:
  - https://docs.popl.co/introduction/popl-documentation-and-integrations.md#authentication
  type: apiKey
- api: Popl Enrichment MCP
  dynamic_client_registration: https://mcp.popl.co/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.popl.co/authorize
      scopes:
        popl:enrich: Popl enrichment MCP access
      tokenUrl: https://mcp.popl.co/token
  name: poplMcpOAuth
  pkce: S256
  sources:
  - https://mcp.popl.co/.well-known/oauth-authorization-server
  type: oauth2
- api: Target MCP
  dynamic_client_registration: https://target.popl.co/api/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://target.popl.co/oauth/authorize
      scopes:
        events: Target events access
      tokenUrl: https://target.popl.co/api/oauth/token
  name: targetMcpOAuth
  pkce: S256
  sources:
  - https://target.popl.co/.well-known/oauth-authorization-server
  type: oauth2
slug: popl-authentication
source_filename: popl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.popl.co/introduction/popl-documentation-and-integrations.md#authentication; https://target.popl.co/docs; https://mcp.popl.co/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Your Target API key (tgt_…), as `Authorization: Bearer tgt_…`.'\n  sources:\n  - openapi/popl-target-openapi.yml\n  api: Target\n  key_prefix: tgt_\n  onboarding: Request a key at https://target.popl.co/docs#get-a-key; Popl emails it.\n- name: poplApiKey\n  type: apiKey\n  in: header\n  header: Authorization\n  api: Popl API\n  description: 'Per-account API key generated in the Popl dashboard (Admin > API Keys) by a Full Team Admin, passed as \"Authorization: {your_api_key}\".'\n  sources:\n  - https://docs.popl.co/introduction/popl-documentation-and-integrations.md#authentication\n- name: poplMcpOAuth\n  type: oauth2\n  api:\
  \ Popl Enrichment MCP\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.popl.co/authorize\n      tokenUrl: https://mcp.popl.co/token\n      scopes:\n        popl:enrich: Popl enrichment MCP access\n  pkce: S256\n  dynamic_client_registration: https://mcp.popl.co/register\n  sources:\n  - https://mcp.popl.co/.well-known/oauth-authorization-server\n- name: targetMcpOAuth\n  type: oauth2\n  api: Target MCP\n  flows:\n    authorizationCode:\n      authorizationUrl: https://target.popl.co/oauth/authorize\n      tokenUrl: https://target.popl.co/api/oauth/token\n      scopes:\n        events: Target events access\n  pkce: S256\n  dynamic_client_registration: https://target.popl.co/api/oauth/register\n  sources:\n  - https://target.popl.co/.well-known/oauth-authorization-server\ndocs: https://docs.popl.co/introduction/popl-documentation-and-integrations.md#authentication\n"
source_yaml_url: https://artifacts.apis.io/popl/authentication/popl-authentication.yml
summary_line: http/apiKey/oauth2 · 4 schemes
tags:
- Company
- Event Lead Capture
- Trade Shows
- Lead Generation
- Digital Business Cards
- CRM Integration
- Data Enrichment
- MCP
- Sales Prospecting
---
