---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plancia-io-account-api-openapi.yml
  format: yaml
  label: Plancia Account API
  slug: plancia-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-account-api-openapi.yml
- filename: plancia-io-clips-api-openapi.yml
  format: yaml
  label: Plancia Clips API
  slug: plancia-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-clips-api-openapi.yml
- filename: plancia-io-jobs-api-openapi.yml
  format: yaml
  label: Plancia Jobs API
  slug: plancia-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-jobs-api-openapi.yml
- filename: plancia-io-public-api-openapi.yml
  format: yaml
  label: Plancia Public API
  slug: plancia-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-public-api-openapi.yml
- filename: plancia-io-translation-api-openapi.yml
  format: yaml
  label: Plancia Translation API
  slug: plancia-io-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-translation-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plancia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plancia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plancia
provider_slug: plancia-io
scheme_count: 2
schemes:
- bearerFormat: API key pl_...
  header: 'Authorization: Bearer pl_...'
  name: bearerAuth
  scheme: bearer
  type: http
- header_name: X-Api-Key
  in: header
  name: apiKeyHeader
  type: apiKey
slug: plancia-io-authentication
source_filename: plancia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Plancia authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://plancia.io/sviluppatori/api.md\ndocs: https://plancia.io/sviluppatori/api.md\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key pl_...\n  header: 'Authorization: Bearer pl_...'\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header_name: X-Api-Key\nkey_management:\n  issued_in: account area (Area utente > API)\n  prefix: pl_\n  shown_once: true\n  created_via_api: false\n  note: Keys are created and revoked in the account area, not with API calls; GET /v1/chiavi (listApiKeys) lists keys without returning their value.\nunauthenticated_operations:\n- getPrices\nverbatim: 'Send it in every request, as `Authorization: Bearer pl_...` (keys start with `pl_`) or as `X-Api-Key: $PLANCIA_API_KEY`.'\n"
source_yaml_url: https://artifacts.apis.io/plancia-io/authentication/plancia-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Video
- Video Generation
- Video Translation
- Lip Sync
- Dubbing
- Text to Video
- MCP
- Pay As You Go
---
