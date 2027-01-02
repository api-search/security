---
anonymous_access: true
api_key_in: []
api_specs:
- filename: iquota-io-api-de-venta-api-openapi.yml
  format: yaml
  label: iQuota API de venta API
  slug: iquota-io-api-de-venta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-api-de-venta-api-openapi.yml
- filename: iquota-io-barometro-api-openapi.yml
  format: yaml
  label: iQuota Barometro API
  slug: iquota-io-barometro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-barometro-api-openapi.yml
- filename: iquota-io-en-api-openapi.yml
  format: yaml
  label: iQuota En API
  slug: iquota-io-en-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-en-api-openapi.yml
- filename: iquota-io-opentravel-ota-xml-api-openapi.yml
  format: yaml
  label: iQuota OpenTravel (OTA XML) API
  slug: iquota-io-opentravel-ota-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-opentravel-ota-xml-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: iQuota Authentication
name_suffix: Authentication
oauth_flows: []
overview: iQuota declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: iQuota
provider_slug: iquota-io
scheme_count: 3
schemes:
- applies_to:
  - REST Sales API (/api/v1/*)
  - OpenTravel /ota/v1
  description: 'Autenticación: cabecera X-API-Key con la clave del cliente (se crea en la extranet → Clientes API).'
  environments: 'sandbox key (instant, /developers form) and live key (on request) — "same code, same endpoints: you only swap the key"'
  evidence: https://iquota.io/openapi.json info.description; declared as a header parameter on each operation, not as a securityScheme
  in: header
  name: X-API-Key
  parameter: X-API-Key
  type: apiKey
- applies_to:
  - MCP https://iquota.io/mcp
  - A2A https://iquota.io/a2a
  description: No account or authentication is needed.
  evidence: https://iquota.io/ai
  name: none
  type: none
- applies_to:
  - https://iquota.io/connect/mcp
  authorization_endpoint: https://iquota.io/oauth/authorize
  evidence: https://iquota.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2 (MCP connector)
  pkce: S256
  registration_endpoint: https://iquota.io/oauth/register
  scopes:
  - hotels
  token_endpoint: https://iquota.io/oauth/token
  type: oauth2
slug: iquota-io-authentication
source_filename: iquota-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://iquota.io/developers\n- https://iquota.io/openapi.json\n- https://iquota.io/.well-known/oauth-authorization-server\n- https://iquota.io/ai\nsummary: REST Sales API and OTA XML use a per-partner API key in the X-API-Key header, created in the extranet (sandbox key\n  self-serve on /developers, live key on request). The MCP server and A2A service are anonymous; an OAuth 2.0 authorization-code\n  + PKCE variant of the MCP connector exists at /connect/mcp.\nschemes:\n- name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to:\n  - REST Sales API (/api/v1/*)\n  - OpenTravel /ota/v1\n  description: 'Autenticación: cabecera X-API-Key con la clave del cliente (se crea en la extranet → Clientes API).'\n  evidence: https://iquota.io/openapi.json info.description; declared as a header parameter on each operation, not as a securityScheme\n  environments: 'sandbox key (instant, /developers form) and\
  \ live key (on request) — \"same code, same endpoints: you only\n    swap the key\"'\n- name: none\n  type: none\n  applies_to:\n  - MCP https://iquota.io/mcp\n  - A2A https://iquota.io/a2a\n  description: No account or authentication is needed.\n  evidence: https://iquota.io/ai\n- name: oauth2 (MCP connector)\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://iquota.io/oauth/authorize\n  token_endpoint: https://iquota.io/oauth/token\n  registration_endpoint: https://iquota.io/oauth/register\n  scopes:\n  - hotels\n  applies_to:\n  - https://iquota.io/connect/mcp\n  evidence: https://iquota.io/.well-known/oauth-authorization-server\ndocs: https://iquota.io/developers\n"
source_yaml_url: https://artifacts.apis.io/iquota-io/authentication/iquota-io-authentication.yml
summary_line: 3 schemes
tags:
- Hotel Distribution
- AI Booking
- Direct Booking
- Travel
- MCP
- A2A
- Open Travel
- Hospitality
---
