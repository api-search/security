---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: autorender-io-files-api-openapi.yml
  format: yaml
  label: Autorender Files API
  slug: autorender-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-files-api-openapi.yml
- filename: autorender-io-folders-api-openapi.yml
  format: yaml
  label: Autorender Folders API
  slug: autorender-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-folders-api-openapi.yml
- filename: autorender-io-sources-api-openapi.yml
  format: yaml
  label: Autorender Sources API
  slug: autorender-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-sources-api-openapi.yml
- filename: autorender-io-uploads-api-openapi.yml
  format: yaml
  label: Autorender Uploads API
  slug: autorender-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorender-io/openapi/autorender-io-uploads-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Autorender Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autorender secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Autorender
provider_slug: autorender-io
scheme_count: 2
schemes:
- description: 'API key for public endpoints. Can also be provided via Authorization: Bearer <key>'
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/autorender-io-openapi.yml
  type: apiKey
- authorization_server_metadata: https://api-mcp.autorender.io/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flows:
  - authorizationCode
  name: mcpOAuth
  pkce: S256
  scopes:
  - mcp:connect
  surface: MCP server https://api-mcp.autorender.io/sse
  type: oauth2
slug: autorender-io-authentication
source_filename: autorender-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.autorender.io/docs/create-an-api-key.md\n- https://www.autorender.io/auth.md\n- openapi/autorender-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'API key for public endpoints. Can also be provided via Authorization: Bearer <key>'\n  sources:\n  - openapi/autorender-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://api-mcp.autorender.io/sse\n  flows:\n  - authorizationCode\n  pkce: S256\n  authorization_server_metadata: https://api-mcp.autorender.io/.well-known/oauth-authorization-server\n  scopes:\n  - mcp:connect\n  dynamic_client_registration: true\ndocs: https://www.autorender.io/docs/create-an-api-key\nkey_types:\n- name: public key\n  env_var: AUTORENDER_PUBLIC_KEY\n  scope: Upload endpoints only; 403 elsewhere\n  revocable: false\n- name: private key\n\
  \  env_var: AUTORENDER_API_KEY\n  scope: Full workspace access\n  revocable: true\n  note: Shown once at creation\n"
source_yaml_url: https://artifacts.apis.io/autorender-io/authentication/autorender-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Media
- Image
- Video
- CDN
- Image Transformation
- Digital Asset Management
- MCP
---
