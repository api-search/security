---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1in8b-life-1in8b-engine-api-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion 1in8b Engine API
  slug: 1in8b-life-1in8b-engine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-1in8b-engine-api-api-openapi.yml
- filename: 1in8b-life-causes-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Causes API
  slug: 1in8b-life-causes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-causes-api-openapi.yml
- filename: 1in8b-life-countries-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Countries API
  slug: 1in8b-life-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-countries-api-openapi.yml
- filename: 1in8b-life-groups-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Groups API
  slug: 1in8b-life-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-groups-api-openapi.yml
- filename: 1in8b-life-jobs-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Jobs API
  slug: 1in8b-life-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-jobs-api-openapi.yml
- filename: 1in8b-life-life-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Life API
  slug: 1in8b-life-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-life-api-openapi.yml
- filename: 1in8b-life-lineage-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Lineage API
  slug: 1in8b-life-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-lineage-api-openapi.yml
- filename: 1in8b-life-live-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Live API
  slug: 1in8b-life-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-live-api-openapi.yml
- filename: 1in8b-life-person-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Person API
  slug: 1in8b-life-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-person-api-openapi.yml
- filename: 1in8b-life-simulate-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Simulate API
  slug: 1in8b-life-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-simulate-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 1 in 8 Billion Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1 in 8 Billion secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 1 in 8 Billion
provider_slug: 1in8b-life
scheme_count: 2
schemes:
- description: k8b_ and 32 hexadecimal characters; keep it on your server
  name: key
  note: 'Send it as Authorization: Bearer k8b_… . A free key is issued by emailing api@1in8b.life; catalog endpoints need no key.'
  scheme: bearer
  sources:
  - openapi/1in8b-life-openapi.yml
  - https://1in8b.life/en/api/
  type: http
- applies_to: https://1in8b.life/mcp
  authorization_endpoint: https://1in8b.life/oauth/authorize
  dynamic_client_registration: https://1in8b.life/oauth/register
  flows:
  - authorization_code
  name: mcp-oauth
  note: OAuth 2.1 with PKCE (S256) for public clients, Dynamic Client Registration and Client ID Metadata Documents; access tokens last an hour, refresh tokens 90 days. The user pastes their API key once on a 1in8b.life page.
  pkce: S256
  scopes:
  - engine
  sources:
  - https://1in8b.life/.well-known/oauth-authorization-server
  - https://1in8b.life/en/api/#mcp
  token_endpoint: https://1in8b.life/oauth/token
  type: oauth2
slug: 1in8b-life-authentication
source_filename: 1in8b-life-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://1in8b.life/en/api/#keys\ndocs: https://1in8b.life/en/api/#keys\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  description: k8b_ and 32 hexadecimal characters; keep it on your server\n  sources:\n  - openapi/1in8b-life-openapi.yml\n  - https://1in8b.life/en/api/\n  note: 'Send it as Authorization: Bearer k8b_… . A free key is issued by emailing api@1in8b.life; catalog endpoints need no key.'\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://1in8b.life/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: https://1in8b.life/oauth/register\n  authorization_endpoint: https://1in8b.life/oauth/authorize\n  token_endpoint: https://1in8b.life/oauth/token\n  scopes:\n  - engine\n  note: OAuth 2.1 with PKCE (S256) for public clients, Dynamic Client Registration and Client ID Metadata Documents; access tokens last an hour, refresh tokens\
  \ 90 days. The user pastes their API key once on a 1in8b.life page.\n  sources:\n  - https://1in8b.life/.well-known/oauth-authorization-server\n  - https://1in8b.life/en/api/#mcp\n"
source_yaml_url: https://artifacts.apis.io/1in8b-life/authentication/1in8b-life-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Simulation
- Games
- Demographics
- Education
- Research
- Statistics
- MCP
---
