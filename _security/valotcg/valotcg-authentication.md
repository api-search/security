---
anonymous_access: false
api_key_in: []
api_specs:
- filename: valotcg-analysis-api-openapi.yml
  format: yaml
  label: Valo.Data Analysis API
  slug: valotcg-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-analysis-api-openapi.yml
- filename: valotcg-cards-api-openapi.yml
  format: yaml
  label: Valo.Data Cards API
  slug: valotcg-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-cards-api-openapi.yml
- filename: valotcg-editions-api-openapi.yml
  format: yaml
  label: Valo.Data Editions API
  slug: valotcg-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-editions-api-openapi.yml
- filename: valotcg-games-api-openapi.yml
  format: yaml
  label: Valo.Data Games API
  slug: valotcg-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-games-api-openapi.yml
- filename: valotcg-sealed-api-openapi.yml
  format: yaml
  label: Valo.Data Sealed API
  slug: valotcg-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-sealed-api-openapi.yml
- filename: valotcg-usage-api-openapi.yml
  format: yaml
  label: Valo.Data Usage API
  slug: valotcg-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-usage-api-openapi.yml
- filename: valotcg-answers-api-openapi.yml
  format: yaml
  label: Valo.Data Answers API
  slug: valotcg-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-answers-api-openapi.yml
- filename: valotcg-scans-api-openapi.yml
  format: yaml
  label: Valo.Data Scans API
  slug: valotcg-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-scans-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Valo.Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valo.Data secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Valo.Data
provider_slug: valotcg
scheme_count: 2
schemes:
- description: '`Authorization: Bearer vd_live_…` (or `vd_test_…`). Keys are shown once at creation.'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/valotcg-analysis-api-openapi.yml
  - openapi/valotcg-answers-api-openapi.yml
  - openapi/valotcg-cards-api-openapi.yml
  - openapi/valotcg-editions-api-openapi.yml
  - openapi/valotcg-games-api-openapi.yml
  - openapi/valotcg-scans-api-openapi.yml
  - openapi/valotcg-sealed-api-openapi.yml
  - openapi/valotcg-usage-api-openapi.yml
  type: http
- applies_to: https://api.valotcg.com/mcp/connect
  authorization_endpoint: https://api.valotcg.com/oauth/authorize
  client_id_metadata_document_supported: true
  flow: authorization_code with PKCE (S256), public clients (token_endpoint_auth_methods none)
  name: ValoIAConnect
  registration_endpoint: https://api.valotcg.com/oauth/register
  scopes:
  - catalog:read
  - collection:read
  - collection:write
  sources:
  - https://api.valotcg.com/.well-known/oauth-authorization-server
  - https://api.valotcg.com/.well-known/oauth-protected-resource
  token_endpoint: https://api.valotcg.com/oauth/token
  type: oauth2
slug: valotcg-authentication
source_filename: valotcg-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://valotcg.com/developers/docs/authentication; https://api.valotcg.com/.well-known/oauth-authorization-server; openapi/valotcg-analysis-api-openapi.yml, openapi/valotcg-answers-api-openapi.yml,\n  openapi/valotcg-cards-api-openapi.yml, openapi/valotcg-editions-api-openapi.yml, openapi/valotcg-games-api-openapi.yml, openapi/valotcg-scans-api-openapi.yml, openapi/valotcg-sealed-api-openapi.yml, openapi/valotcg-usage-api-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer vd_live_…` (or `vd_test_…`). Keys are shown once at creation.'\n  sources:\n  - openapi/valotcg-analysis-api-openapi.yml\n  - openapi/valotcg-answers-api-openapi.yml\n  - openapi/valotcg-cards-api-openapi.yml\n  - openapi/valotcg-editions-api-openapi.yml\n  - openapi/valotcg-games-api-openapi.yml\n  - openapi/valotcg-scans-api-openapi.yml\n  - openapi/valotcg-sealed-api-openapi.yml\n\
  \  - openapi/valotcg-usage-api-openapi.yml\n- name: ValoIAConnect\n  type: oauth2\n  flow: authorization_code with PKCE (S256), public clients (token_endpoint_auth_methods none)\n  applies_to: https://api.valotcg.com/mcp/connect\n  authorization_endpoint: https://api.valotcg.com/oauth/authorize\n  token_endpoint: https://api.valotcg.com/oauth/token\n  registration_endpoint: https://api.valotcg.com/oauth/register\n  client_id_metadata_document_supported: true\n  scopes:\n  - catalog:read\n  - collection:read\n  - collection:write\n  sources:\n  - https://api.valotcg.com/.well-known/oauth-authorization-server\n  - https://api.valotcg.com/.well-known/oauth-protected-resource\ndocs: https://valotcg.com/developers/docs/authentication\nkey_restrictions:\n- expiry date (401 api_key_expired)\n- IP allowlist (403 ip_not_allowed)\n- monthly credit cap (429 key_credit_cap_reached)\nkey_scopes:\n- data:read\n- vision:scan\n"
source_yaml_url: https://artifacts.apis.io/valotcg/authentication/valotcg-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Trading Card Games
- Pricing Data
- Vision
- MCP
- Card Recognition
- Collectibles
---
