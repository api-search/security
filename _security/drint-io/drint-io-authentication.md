---
anonymous_access: false
api_key_in: []
api_specs:
- filename: drint-io-account-api-openapi.yml
  format: yaml
  label: Drint Account API
  slug: drint-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-account-api-openapi.yml
- filename: drint-io-dielines-api-openapi.yml
  format: yaml
  label: Drint Dielines API
  slug: drint-io-dielines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-dielines-api-openapi.yml
- filename: drint-io-mockups-api-openapi.yml
  format: yaml
  label: Drint Mockups API
  slug: drint-io-mockups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-mockups-api-openapi.yml
auth_types:
- http
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Drint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Drint secures its APIs with http, oauth2, and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Drint
provider_slug: drint-io
scheme_count: 3
schemes:
- bearerFormat: drk_…
  description: 'Make a key in Drint → Account → Sign-in & security → API keys. Each key belongs to one space and counts against that space''s plan. The key is shown once: keep it on your server, never in a web page.'
  header: 'Authorization: Bearer $DRINT_KEY'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/drint-io-openapi.yml
  - https://drint.io/developers
  surface: Drint REST API (https://drint.io/api/v1)
  type: http
- authorization_endpoint: https://drint.io/oauth/authorize
  client_id_metadata_document_supported: true
  description: Searching mockups and listing dieline structures work without an account; tools that need the account send the user to drint.io to sign in and click Allow.
  flows:
  - authorization_code
  name: drintMcpOAuth
  pkce: S256
  registration_endpoint: https://drint.io/oauth/register
  revocation_endpoint: https://drint.io/oauth/revoke
  scopes:
  - drint
  - drint.read
  - offline_access
  sources:
  - https://drint.io/.well-known/oauth-authorization-server
  - https://drint.io/.well-known/oauth-protected-resource
  - https://drint.io/help/mcp
  surface: Drint MCP server (https://drint.io/mcp)
  token_endpoint: https://drint.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: 'Embed keys are public: they only work on the domains listed for the key; the frame only opens on those domains (Content-Security-Policy frame-ancestors).'
  in: javascript option (Drint.open key)
  name: embedKey
  prefix: dre_
  sources:
  - https://drint.io/developers
  - https://drint.io/print-shops/custom-website
  surface: Embedded 3D editor (https://drint.io/embed.js)
  type: apiKey
slug: drint-io-authentication
source_filename: drint-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://drint.io/developers\ndocs: https://drint.io/developers\nsummary:\n  types:\n  - http\n  - oauth2\n  - apiKey\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: drk_…\n  surface: Drint REST API (https://drint.io/api/v1)\n  description: 'Make a key in Drint → Account → Sign-in & security → API keys. Each key belongs to one space and counts against that space''s plan. The key is shown once: keep it on your server, never in a web page.'\n  header: 'Authorization: Bearer $DRINT_KEY'\n  sources:\n  - openapi/drint-io-openapi.yml\n  - https://drint.io/developers\n- name: drintMcpOAuth\n  type: oauth2\n  surface: Drint MCP server (https://drint.io/mcp)\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://drint.io/oauth/authorize\n  token_endpoint: https://drint.io/oauth/token\n  registration_endpoint: https://drint.io/oauth/register\n  revocation_endpoint: https://drint.io/oauth/revoke\n\
  \  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - drint\n  - drint.read\n  - offline_access\n  description: Searching mockups and listing dieline structures work without an account; tools that need the account send the user to drint.io to sign in and click Allow.\n  sources:\n  - https://drint.io/.well-known/oauth-authorization-server\n  - https://drint.io/.well-known/oauth-protected-resource\n  - https://drint.io/help/mcp\n- name: embedKey\n  type: apiKey\n  in: javascript option (Drint.open key)\n  prefix: dre_\n  surface: Embedded 3D editor (https://drint.io/embed.js)\n  description: 'Embed keys are public: they only work on the domains listed for the key; the frame only opens on those domains (Content-Security-Policy frame-ancestors).'\n  sources:\n  - https://drint.io/developers\n  - https://drint.io/print-shops/custom-website\n"
source_yaml_url: https://artifacts.apis.io/drint-io/authentication/drint-io-authentication.yml
summary_line: http/oauth2/apiKey · 3 schemes
tags:
- Company
- Packaging Design
- Mockups
- Dielines
- Print
- 3D
- Design Tools
- MCP
- Labeling Compliance
- Print on Demand
---
