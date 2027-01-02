---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: leadbase-io-operations-api-openapi.yml
  format: yaml
  label: Leadbase Operations API
  slug: leadbase-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadbase-io/openapi/leadbase-io-operations-api-openapi.yml
auth_types:
- apiKey
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Leadbase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leadbase secures its APIs with apiKey and openIdConnect across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Leadbase
provider_slug: leadbase-io
scheme_count: 2
schemes:
- in: header
  name: leadbaseApiKey
  parameter: x-api-key
  sources:
  - openapi/leadbase-io-openapi.yml
  type: apiKey
- name: leadbaseOAuth
  openIdConnectUrl: https://www.leadbase.io/api/auth/.well-known/openid-configuration
  sources:
  - openapi/leadbase-io-openapi.yml
  type: openIdConnect
slug: leadbase-io-authentication
source_filename: leadbase-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.leadbase.io/docs/api/authentication\n- openapi/leadbase-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - openIdConnect\n  api_key_in:\n  - header\nschemes:\n- name: leadbaseApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/leadbase-io-openapi.yml\n- name: leadbaseOAuth\n  type: openIdConnect\n  openIdConnectUrl: https://www.leadbase.io/api/auth/.well-known/openid-configuration\n  sources:\n  - openapi/leadbase-io-openapi.yml\ndocs: https://www.leadbase.io/docs/api/authentication\nnotes: 'Workspace-scoped API keys created in Connect AI & API; sent as x-api-key or Authorization: Bearer. OAuth tokens are audience-bound to https://www.leadbase.io/api or https://www.leadbase.io/api/mcp. Agent registration (dynamic client registration, PKCE, device authorization) documented at https://www.leadbase.io/auth.md.'\n"
source_yaml_url: https://artifacts.apis.io/leadbase-io/authentication/leadbase-io-authentication.yml
summary_line: apiKey/openIdConnect · 2 schemes
tags:
- Company
- Lead Generation
- B2B Data
- Data Enrichment
- Sales Intelligence
- MCP
- AI Agents
- Prospecting
---
