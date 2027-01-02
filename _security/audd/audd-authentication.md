---
anonymous_access: false
api_key_in: []
api_specs:
- filename: audd-account-api-oauth-api-openapi.yml
  format: yaml
  label: AudD Account API (OAuth)
  slug: audd-account-api-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-account-api-oauth-api-openapi.yml
- filename: audd-recognition-api-openapi.yml
  format: yaml
  label: AudD Recognition API
  slug: audd-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-recognition-api-openapi.yml
- filename: audd-agent-payments-api-openapi.yml
  format: yaml
  label: AudD Agent payments API
  slug: audd-agent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-agent-payments-api-openapi.yml
- filename: audd-custom-catalog-api-openapi.yml
  format: yaml
  label: AudD Custom catalog API
  slug: audd-custom-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-custom-catalog-api-openapi.yml
- filename: audd-streams-api-openapi.yml
  format: yaml
  label: AudD Streams API
  slug: audd-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-streams-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: AudD Authentication
name_suffix: Authentication
oauth_flows: []
overview: AudD declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: AudD
provider_slug: audd
scheme_count: 4
schemes:
- description: 'AudD authentication uses the `api_token` parameter sent either as a

    multipart/form-data field (POST) or as a query parameter (GET/POST).

    OpenAPI 3.1 has no first-class scheme for "auth in request body"; this

    entry documents the parameter for code generators that recognize it.'
  in: header
  name: api_token_form
  parameter: api_token
  sources:
  - openapi/audd-account-api-oauth-api-openapi.yml
  - openapi/audd-agent-payments-api-openapi.yml
  - openapi/audd-custom-catalog-api-openapi.yml
  - openapi/audd-recognition-api-openapi.yml
  - openapi/audd-streams-api-openapi.yml
  type: apiKey
- description: api_token sent as a query parameter (works on every endpoint).
  in: query
  name: api_token_query
  parameter: api_token
  sources:
  - openapi/audd-account-api-oauth-api-openapi.yml
  - openapi/audd-agent-payments-api-openapi.yml
  - openapi/audd-custom-catalog-api-openapi.yml
  - openapi/audd-recognition-api-openapi.yml
  - openapi/audd-streams-api-openapi.yml
  type: apiKey
- description: 'An agent key (agt_...) from the sign-up endpoint, sent only as Authorization: Bearer. How agents sign up and pay: https://audd.io/auth.md'
  name: agent_key
  scheme: bearer
  sources:
  - openapi/audd-account-api-oauth-api-openapi.yml
  - openapi/audd-agent-payments-api-openapi.yml
  - openapi/audd-custom-catalog-api-openapi.yml
  - openapi/audd-recognition-api-openapi.yml
  - openapi/audd-streams-api-openapi.yml
  type: http
- description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/) and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization '
  flows:
  - authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize
    flow: authorizationCode
    scopes: 10
    tokenUrl: https://dashboard-api.audd.io/oauth2/token
  name: oauth2
  sources:
  - openapi/audd-account-api-oauth-api-openapi.yml
  - openapi/audd-agent-payments-api-openapi.yml
  - openapi/audd-custom-catalog-api-openapi.yml
  - openapi/audd-recognition-api-openapi.yml
  - openapi/audd-streams-api-openapi.yml
  type: oauth2
slug: audd-authentication
source_filename: audd-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: searched\nsource: https://audd.io/auth.md; openapi/audd-account-api-oauth-api-openapi.yml, openapi/audd-agent-payments-api-openapi.yml, openapi/audd-custom-catalog-api-openapi.yml,\n  openapi/audd-recognition-api-openapi.yml, openapi/audd-streams-api-openapi.yml\nschemes:\n- name: api_token_form\n  type: apiKey\n  in: header\n  parameter: api_token\n  description: 'AudD authentication uses the `api_token` parameter sent either as a\n\n    multipart/form-data field (POST) or as a query parameter (GET/POST).\n\n    OpenAPI 3.1 has no first-class scheme for \"auth in request body\"; this\n\n    entry documents the parameter for code generators that recognize it.'\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- name: api_token_query\n  type: apiKey\n\
  \  in: query\n  parameter: api_token\n  description: api_token sent as a query parameter (works on every endpoint).\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- name: agent_key\n  type: http\n  scheme: bearer\n  description: 'An agent key (agt_...) from the sign-up endpoint, sent only as Authorization: Bearer. How agents sign up and pay: https://audd.io/auth.md'\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://dashboard.audd.io/api/oauth2/authorize\n    tokenUrl: https://dashboard-api.audd.io/oauth2/token\n\
  \    scopes: 10\n  description: 'OAuth 2.1 access token of an AudD account, sent as Authorization: Bearer. Authorization code flow with PKCE (S256) and\n    refresh tokens; dynamic client registration and client ID metadata documents are supported. Accepted by the account API (https://dashboard-api.audd.io/v1/)\n    and the MCP server (https://mcp.audd.io); not by the recognition API on api.audd.io, which takes an api_token. Authorization '\n  sources:\n  - openapi/audd-account-api-oauth-api-openapi.yml\n  - openapi/audd-agent-payments-api-openapi.yml\n  - openapi/audd-custom-catalog-api-openapi.yml\n  - openapi/audd-recognition-api-openapi.yml\n  - openapi/audd-streams-api-openapi.yml\ndocs: https://audd.io/auth.md\nnote: 'api_token as a POST form field or query parameter on api.audd.io / enterprise.audd.io (public token `test`: 10 requests/day,\n  standard endpoint only) | agent keys (agt_) sent as Authorization: Bearer on /agent endpoints, obtained by anonymous registration\n  on https://dashboard-api.audd.io\
  \ | OAuth 2.1 (authorization code + PKCE S256, refresh tokens, dynamic client registration and client\n  ID metadata documents) for the account API https://dashboard-api.audd.io/v1/ and the MCP server https://mcp.audd.io'\n"
source_yaml_url: https://artifacts.apis.io/audd/authentication/audd-authentication.yml
summary_line: 4 schemes
tags:
- Music
- Music Recognition
- Audio
- Fingerprinting
- Audio Identification
- Content Analysis
- Copyright Protection
- Stream Monitoring
- AI Agents
- MCP
- Agentic Commerce
---
