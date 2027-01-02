---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pigmentalab-io-dev-v1-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 API
  slug: pigmentalab-io-dev-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-api-openapi.yml
- filename: pigmentalab-io-dev-v1-extractor-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Extractor API
  slug: pigmentalab-io-dev-v1-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-extractor-api-openapi.yml
- filename: pigmentalab-io-dev-v1-mas-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Mas API
  slug: pigmentalab-io-dev-v1-mas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-mas-api-openapi.yml
- filename: pigmentalab-io-dev-v1-trabajos-api-openapi.yml
  format: yaml
  label: PigmentaLab Dev V1 Trabajos API
  slug: pigmentalab-io-dev-v1-trabajos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigmentalab-io/openapi/pigmentalab-io-dev-v1-trabajos-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PigmentaLab Authentication
name_suffix: Authentication
oauth_flows: []
overview: PigmentaLab secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PigmentaLab
provider_slug: pigmentalab-io
scheme_count: 3
schemes:
- applies_to: REST API https://api.pigmentalab.io/v1 (Authorization Bearer plb_live_...) and MCP server (X-API-Key or Authorization Bearer)
  description: The person's PigmentaLab API key (plb_live_...), from https://pigmentalab.io/app/api
  key_prefix: plb_live_
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pigmentalab-io-openapi.yml
  - https://pigmentalab.io/auth.md
  type: http
- applies_to: MCP server https://mcp.pigmentalab.io/mcp
  authorization_server_metadata: https://mcp.pigmentalab.io/.well-known/oauth-authorization-server
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://mcp.pigmentalab.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.pigmentalab.io/authorize
      refreshUrl: https://mcp.pigmentalab.io/token
      scopes:
        pigmenta: Access to the person's PigmentaLab account and API credit through the MCP server
      tokenUrl: https://mcp.pigmentalab.io/token
  name: mcpOAuth
  note: Per auth.md, on Allow PigmentaLab creates a revocable API key for the agent in the person's account; access and refresh tokens are tied to it.
  pkce: S256
  protected_resource_metadata: https://mcp.pigmentalab.io/.well-known/oauth-protected-resource/mcp
  resource_indicator: RFC 8707 resource parameter
  revocation_endpoint: https://mcp.pigmentalab.io/revoke
  sources:
  - https://pigmentalab.io/auth.md
  - https://mcp.pigmentalab.io/.well-known/oauth-authorization-server
  type: oauth2
- description: 'MCP clients that cannot send headers: the person creates a personal link at https://mcp.pigmentalab.io/conectar and pastes it as the server URL.'
  name: personalLink
  sources:
  - https://pigmentalab.io/auth.md
  type: other
slug: pigmentalab-io-authentication
source_filename: pigmentalab-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pigmentalab.io/auth.md\ndocs: https://pigmentalab.io/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: The person's PigmentaLab API key (plb_live_...), from https://pigmentalab.io/app/api\n  applies_to: REST API https://api.pigmentalab.io/v1 (Authorization Bearer plb_live_...) and MCP server (X-API-Key or Authorization Bearer)\n  key_prefix: plb_live_\n  sources:\n  - openapi/pigmentalab-io-openapi.yml\n  - https://pigmentalab.io/auth.md\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://mcp.pigmentalab.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.pigmentalab.io/authorize\n      tokenUrl: https://mcp.pigmentalab.io/token\n      refreshUrl: https://mcp.pigmentalab.io/token\n      scopes:\n        pigmenta: Access to the person's PigmentaLab account and API credit through the MCP server\n  pkce:\
  \ S256\n  dynamic_client_registration: https://mcp.pigmentalab.io/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://mcp.pigmentalab.io/revoke\n  resource_indicator: RFC 8707 resource parameter\n  protected_resource_metadata: https://mcp.pigmentalab.io/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://mcp.pigmentalab.io/.well-known/oauth-authorization-server\n  note: \"Per auth.md, on Allow PigmentaLab creates a revocable API key for the agent in the person's account; access and refresh tokens are tied to it.\"\n  sources:\n  - https://pigmentalab.io/auth.md\n  - https://mcp.pigmentalab.io/.well-known/oauth-authorization-server\n- name: personalLink\n  type: other\n  description: \"MCP clients that cannot send headers: the person creates a personal link at https://mcp.pigmentalab.io/conectar and pastes it as the server URL.\"\n  sources:\n  - https://pigmentalab.io/auth.md\nagent_guidance: Never ask the person to paste\
  \ a key into a chat.\n"
source_yaml_url: https://artifacts.apis.io/pigmentalab-io/authentication/pigmentalab-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- DTF Printing
- Textile Printing
- Image Processing
- Background Removal
- Image Upscaling
- Print on Demand
- MCP
- Artificial Intelligence
- Pre-Press
---
