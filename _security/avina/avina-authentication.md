---
anonymous_access: false
api_key_in: []
api_specs:
- filename: avina-account-api-openapi.yml
  format: yaml
  label: Avina Account API
  slug: avina-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-account-api-openapi.yml
- filename: avina-answers-api-openapi.yml
  format: yaml
  label: Avina Answers API
  slug: avina-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-answers-api-openapi.yml
- filename: avina-company-search-api-openapi.yml
  format: yaml
  label: Avina Company search API
  slug: avina-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-company-search-api-openapi.yml
- filename: avina-enrichment-api-openapi.yml
  format: yaml
  label: Avina Enrichment API
  slug: avina-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-enrichment-api-openapi.yml
- filename: avina-people-search-api-openapi.yml
  format: yaml
  label: Avina People search API
  slug: avina-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-people-search-api-openapi.yml
- filename: avina-personas-api-openapi.yml
  format: yaml
  label: Avina Personas API
  slug: avina-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-personas-api-openapi.yml
- filename: avina-workspaces-api-openapi.yml
  format: yaml
  label: Avina Workspaces API
  slug: avina-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-workspaces-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Avina Authentication
name_suffix: Authentication
oauth_flows: []
overview: Avina declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Avina
provider_slug: avina
scheme_count: 3
schemes:
- applies_to:
  - Avina API
  - Avina Data API
  format: 'Authorization: Bearer <api key>'
  header: Authorization
  in: header
  issuance: Workspace admins create and revoke keys in the dashboard under Settings → API Keys; a key is shown once.
  name: apiKey
  notes:
  - A key acts for its whole workspace; no header or parameter can select a different workspace.
  - After a key is revoked, it can keep working for up to 60 seconds.
  - Keep keys on servers, never in browser or mobile code.
  - Data API access is beta and granted by request; prepaid Data API billing must be enabled before starting searches, enrichment runs or answers (403 permission_denied otherwise).
  scheme: bearer
  type: http
- applies_to:
  - Avina remote MCP server https://api.avina.io/mcp
  description: '"Auth: OAuth (Avina / WorkOS login — no API keys to copy)"; no scopes are documented.'
  name: mcpOAuth
  source: https://docs.avina.io/integrations/claude-mcp
  type: oauth2
- applies_to:
  - Avina Web SDK (browser tracker)
  description: An SDK key set as data-mesh-sdk on the script tag, copied from Settings → Web Tracking; traffic is accepted only from domains added under Domain Validation.
  name: webSdkKey
  source: https://docs.avina.io/sdk-reference/introduction
  type: public-key
slug: avina-authentication
source_filename: avina-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://docs.avina.io/api-reference/introduction\ndocs: https://docs.avina.io/api-reference/introduction\ndocs_pages:\n- https://docs.avina.io/api-reference/introduction\n- https://docs.data.avina.io/api-reference/introduction#authentication\n- https://docs.data.avina.io/get-access\n- https://docs.avina.io/integrations/claude-mcp\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <api key>'\n  applies_to:\n  - Avina API\n  - Avina Data API\n  issuance: Workspace admins create and revoke keys in the dashboard under Settings → API Keys; a key is shown once.\n  notes:\n  - A key acts for its whole workspace; no header or parameter can select a different workspace.\n  - After a key is revoked, it can keep working for up to 60 seconds.\n  - Keep keys on servers, never in browser or mobile code.\n  - Data API access is beta and granted by request; prepaid\
  \ Data API billing must be enabled before starting searches,\n    enrichment runs or answers (403 permission_denied otherwise).\n- name: mcpOAuth\n  type: oauth2\n  applies_to:\n  - Avina remote MCP server https://api.avina.io/mcp\n  description: '\"Auth: OAuth (Avina / WorkOS login — no API keys to copy)\"; no scopes are documented.'\n  source: https://docs.avina.io/integrations/claude-mcp\n- name: webSdkKey\n  type: public-key\n  applies_to:\n  - Avina Web SDK (browser tracker)\n  description: An SDK key set as data-mesh-sdk on the script tag, copied from Settings → Web Tracking; traffic is\n    accepted only from domains added under Domain Validation.\n  source: https://docs.avina.io/sdk-reference/introduction\n"
source_yaml_url: https://artifacts.apis.io/avina/authentication/avina-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Sales Intelligence
- Buying Signals
- Go-To-Market
- B2B Data
- Lead Generation
- Artificial Intelligence
- Sales
---
