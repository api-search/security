---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mapsdata-io-authentication-api-openapi.yml
  format: yaml
  label: Mapsdata Authentication API
  slug: mapsdata-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-authentication-api-openapi.yml
- filename: mapsdata-io-billing-api-openapi.yml
  format: yaml
  label: Mapsdata Billing API
  slug: mapsdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-billing-api-openapi.yml
- filename: mapsdata-io-businesses-api-openapi.yml
  format: yaml
  label: Mapsdata Businesses API
  slug: mapsdata-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-businesses-api-openapi.yml
- filename: mapsdata-io-categories-api-openapi.yml
  format: yaml
  label: Mapsdata Categories API
  slug: mapsdata-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-categories-api-openapi.yml
- filename: mapsdata-io-config-api-openapi.yml
  format: yaml
  label: Mapsdata Config API
  slug: mapsdata-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-config-api-openapi.yml
- filename: mapsdata-io-developer-api-openapi.yml
  format: yaml
  label: Mapsdata Developer API
  slug: mapsdata-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-developer-api-openapi.yml
- filename: mapsdata-io-feedback-api-openapi.yml
  format: yaml
  label: Mapsdata Feedback API
  slug: mapsdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-feedback-api-openapi.yml
- filename: mapsdata-io-health-api-openapi.yml
  format: yaml
  label: Mapsdata Health API
  slug: mapsdata-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-health-api-openapi.yml
- filename: mapsdata-io-lead-lists-api-openapi.yml
  format: yaml
  label: Mapsdata Lead Lists API
  slug: mapsdata-io-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-lead-lists-api-openapi.yml
- filename: mapsdata-io-locations-api-openapi.yml
  format: yaml
  label: Mapsdata Locations API
  slug: mapsdata-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-locations-api-openapi.yml
- filename: mapsdata-io-mcp-oauth-api-openapi.yml
  format: yaml
  label: Mapsdata MCP OAUTH API
  slug: mapsdata-io-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-mcp-oauth-api-openapi.yml
- filename: mapsdata-io-public-api-api-openapi.yml
  format: yaml
  label: Mapsdata Public API
  slug: mapsdata-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-public-api-api-openapi.yml
- filename: mapsdata-io-webhooks-api-openapi.yml
  format: yaml
  label: Mapsdata Webhooks API
  slug: mapsdata-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-webhooks-api-openapi.yml
- filename: mapsdata-io-workspace-api-openapi.yml
  format: yaml
  label: Mapsdata Workspace API
  slug: mapsdata-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-workspace-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mapsdata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mapsdata declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Mapsdata
provider_slug: mapsdata-io
scheme_count: 2
schemes:
- description: All public API endpoints require a Mapsdata API key in the x-api-key request header. Keys are created, revealed, renamed and revoked in Integrations; revocation takes effect on the next request.
  in: header
  key_prefix: md_live_
  name: ApiKeyAuth
  parameter: x-api-key
  surface: REST /api/v1
  type: apiKey
- authorization_endpoint: https://www.mapsdata.io/authorize
  description: OAuth 2.1 authorization-code flow with PKCE, dynamic client registration, refresh-token rotation, protected-resource metadata, and token revocation (per MCP docs).
  evidence:
  - https://www.mapsdata.io/.well-known/oauth-authorization-server
  - https://www.mapsdata.io/docs/mcp-server
  flows:
  - authorization_code
  name: MCP OAuth
  pkce: S256
  registration_endpoint: https://www.mapsdata.io/register
  revocation_endpoint: https://www.mapsdata.io/revoke
  surface: MCP https://www.mapsdata.io/mcp
  token_endpoint: https://www.mapsdata.io/token
  type: oauth2
slug: mapsdata-io-authentication
source_filename: mapsdata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Mapsdata authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.mapsdata.io/docs/authentication\ndocs: https://www.mapsdata.io/docs/authentication\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  key_prefix: md_live_\n  surface: REST /api/v1\n  description: All public API endpoints require a Mapsdata API key in the x-api-key request header. Keys are created, revealed, renamed and revoked in Integrations; revocation takes effect on the next request.\n- name: MCP OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  surface: MCP https://www.mapsdata.io/mcp\n  authorization_endpoint: https://www.mapsdata.io/authorize\n  token_endpoint: https://www.mapsdata.io/token\n  registration_endpoint: https://www.mapsdata.io/register\n  revocation_endpoint: https://www.mapsdata.io/revoke\n  description: OAuth 2.1 authorization-code flow with PKCE, dynamic client registration, refresh-token rotation, protected-resource\
  \ metadata, and token revocation (per MCP docs).\n  evidence:\n  - https://www.mapsdata.io/.well-known/oauth-authorization-server\n  - https://www.mapsdata.io/docs/mcp-server\nerrors:\n- status: 401\n  meaning: The header is missing, the key is invalid or revoked, or its owner no longer exists.\n- status: 404\n  meaning: The authenticated account does not own the requested job, or the wrong endpoint family was used.\n- status: 429\n  meaning: The account exceeded its shared request or active-job limit.\n- status: 503\n  meaning: The production rate-limit service is unavailable. Retry later.\n"
source_yaml_url: https://artifacts.apis.io/mapsdata-io/authentication/mapsdata-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Google Maps
- Lead Generation
- Data Enrichment
- Local Business Data
- Sales Prospecting
- MCP
---
