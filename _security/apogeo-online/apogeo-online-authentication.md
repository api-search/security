---
anonymous_access: true
api_key_in: []
api_specs:
- filename: apogeo-online-account-api-openapi.yml
  format: yaml
  label: Apogeo Account API
  slug: apogeo-online-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-account-api-openapi.yml
- filename: apogeo-online-agentes-api-openapi.yml
  format: yaml
  label: Apogeo Agentes API
  slug: apogeo-online-agentes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-agentes-api-openapi.yml
- filename: apogeo-online-billing-api-openapi.yml
  format: yaml
  label: Apogeo Billing API
  slug: apogeo-online-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-billing-api-openapi.yml
- filename: apogeo-online-comentarios-api-openapi.yml
  format: yaml
  label: Apogeo Comentarios API
  slug: apogeo-online-comentarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-comentarios-api-openapi.yml
- filename: apogeo-online-compartir-api-openapi.yml
  format: yaml
  label: Apogeo Compartir API
  slug: apogeo-online-compartir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-compartir-api-openapi.yml
- filename: apogeo-online-compute-api-openapi.yml
  format: yaml
  label: Apogeo Compute API
  slug: apogeo-online-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-compute-api-openapi.yml
- filename: apogeo-online-descubrimiento-api-openapi.yml
  format: yaml
  label: Apogeo Descubrimiento API
  slug: apogeo-online-descubrimiento-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-descubrimiento-api-openapi.yml
- filename: apogeo-online-floorplans-api-openapi.yml
  format: yaml
  label: Apogeo Floorplans API
  slug: apogeo-online-floorplans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-floorplans-api-openapi.yml
- filename: apogeo-online-geocode-api-openapi.yml
  format: yaml
  label: Apogeo Geocode API
  slug: apogeo-online-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-geocode-api-openapi.yml
- filename: apogeo-online-health-api-openapi.yml
  format: yaml
  label: Apogeo Health API
  slug: apogeo-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-health-api-openapi.yml
- filename: apogeo-online-juego-api-openapi.yml
  format: yaml
  label: Apogeo Juego API
  slug: apogeo-online-juego-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-juego-api-openapi.yml
- filename: apogeo-online-manual-api-openapi.yml
  format: yaml
  label: Apogeo Manual API
  slug: apogeo-online-manual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-manual-api-openapi.yml
- filename: apogeo-online-oauth-api-openapi.yml
  format: yaml
  label: Apogeo OAuth API
  slug: apogeo-online-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-oauth-api-openapi.yml
- filename: apogeo-online-personas-api-openapi.yml
  format: yaml
  label: Apogeo Personas API
  slug: apogeo-online-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-personas-api-openapi.yml
- filename: apogeo-online-profile-api-openapi.yml
  format: yaml
  label: Apogeo Profile API
  slug: apogeo-online-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-profile-api-openapi.yml
- filename: apogeo-online-subjects-api-openapi.yml
  format: yaml
  label: Apogeo Subjects API
  slug: apogeo-online-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-subjects-api-openapi.yml
- filename: apogeo-online-techniques-api-openapi.yml
  format: yaml
  label: Apogeo Techniques API
  slug: apogeo-online-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apogeo-online/openapi/apogeo-online-techniques-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Apogeo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apogeo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Apogeo
provider_slug: apogeo-online
scheme_count: 3
schemes:
- applies_to:
  - https://apogeo.online/mcp
  authorization_endpoint: https://apogeo.online/oauth/authorize
  dynamic_client_registration: true
  evidence: https://apogeo.online/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://apogeo.online/oauth/register
  token_endpoint: https://apogeo.online/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to:
  - https://apogeo.online/mcp
  - https://apogeo.online/agentes/v1/carta
  - https://apogeo.online/agentes/v1/cartas
  evidence: https://apogeo.online/llms.txt
  header: 'Authorization: Bearer apg_…'
  issued_at: https://apogeo.online/conectar
  key_prefix: apg_
  name: personal-api-key
  scheme: bearer
  type: http
- applies_to:
  - https://apogeo.online/mcp/gratis
  - https://apogeo.online/agentes/v1/tecnicas
  - https://apogeo.online/agentes/v1/lugares
  - https://apogeo.online/agentes/v1/ayuda/{technique_id}
  evidence: https://apogeo.online/llms.txt (Public HTTP Endpoints (No Auth Required))
  name: none
  type: none
slug: apogeo-online-authentication
source_filename: apogeo-online-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Apogeo authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://apogeo.online/.well-known/oauth-authorization-server; https://apogeo.online/.well-known/oauth-protected-resource/mcp; https://apogeo.online/llms.txt; https://apogeo.online/skill.md\ndocs: https://apogeo.online/conectar\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://apogeo.online/oauth/authorize\n  token_endpoint: https://apogeo.online/oauth/token\n  registration_endpoint: https://apogeo.online/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  applies_to:\n  - https://apogeo.online/mcp\n  evidence: https://apogeo.online/.well-known/oauth-authorization-server\n- name: personal-api-key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer apg_…'\n  key_prefix: apg_\n  issued_at: https://apogeo.online/conectar\n\
  \  applies_to:\n  - https://apogeo.online/mcp\n  - https://apogeo.online/agentes/v1/carta\n  - https://apogeo.online/agentes/v1/cartas\n  evidence: https://apogeo.online/llms.txt\n- name: none\n  type: none\n  applies_to:\n  - https://apogeo.online/mcp/gratis\n  - https://apogeo.online/agentes/v1/tecnicas\n  - https://apogeo.online/agentes/v1/lugares\n  - https://apogeo.online/agentes/v1/ayuda/{technique_id}\n  evidence: https://apogeo.online/llms.txt (Public HTTP Endpoints (No Auth Required))\nnote: The published OpenAPI declares no securitySchemes; schemes recorded from the provider OAuth metadata and agent docs.\n"
source_yaml_url: https://artifacts.apis.io/apogeo-online/authentication/apogeo-online-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Astrology
- Astronomy
- Ephemeris
- MCP
- AI Agents
- Calculations
- Charts
---
