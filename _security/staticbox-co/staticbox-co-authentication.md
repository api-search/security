---
anonymous_access: false
api_key_in: []
api_specs:
- filename: staticbox-co-billing-api-openapi.yml
  format: yaml
  label: StaticBox Billing API
  slug: staticbox-co-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-billing-api-openapi.yml
- filename: staticbox-co-browser-api-openapi.yml
  format: yaml
  label: StaticBox Browser API
  slug: staticbox-co-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-browser-api-openapi.yml
- filename: staticbox-co-start-api-openapi.yml
  format: yaml
  label: StaticBox Start API
  slug: staticbox-co-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-start-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: StaticBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: StaticBox secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StaticBox
provider_slug: staticbox-co
scheme_count: 3
schemes:
- description: A StaticBox key (sb_...) from POST /api/start or GET /api/billing/topup
  name: bearer
  scheme: bearer
  sources:
  - openapi/_original/staticbox-co-openapi.json
  type: http
- description: The same key as ?key=<key> on any URL. Documented, not declared in the OpenAPI.
  in: query
  name: key
  parameter: key
  sources:
  - https://staticbox.co/agents.md
  type: apiKey
- applies_to: https://staticbox.co/mcp
  description: MCP clients connect after the person approves them on a StaticBox page.
  dynamic_client_registration: https://staticbox.co/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://staticbox.co/oauth/authorize
      scopes:
      - browser
      tokenUrl: https://staticbox.co/oauth/token
  name: mcp-oauth
  pkce: S256
  sources:
  - https://staticbox.co/.well-known/oauth-authorization-server
  type: oauth2
slug: staticbox-co-authentication
source_filename: staticbox-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://staticbox.co/agents.md\n- openapi/_original/staticbox-co-openapi.json\n- https://staticbox.co/.well-known/oauth-authorization-server\ndocs: https://staticbox.co/docs\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A StaticBox key (sb_...) from POST /api/start or GET /api/billing/topup\n  sources:\n  - openapi/_original/staticbox-co-openapi.json\n- name: key\n  type: apiKey\n  in: query\n  parameter: key\n  description: The same key as ?key=<key> on any URL. Documented, not declared in the OpenAPI.\n  sources:\n  - https://staticbox.co/agents.md\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://staticbox.co/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://staticbox.co/oauth/authorize\n      tokenUrl: https://staticbox.co/oauth/token\n      scopes:\n      - browser\n  pkce: S256\n  dynamic_client_registration:\
  \ https://staticbox.co/oauth/register\n  description: MCP clients connect after the person approves them on a StaticBox page.\n  sources:\n  - https://staticbox.co/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/staticbox-co/authentication/staticbox-co-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Browser
- Automation
- AI Agents
- Cloud
---
