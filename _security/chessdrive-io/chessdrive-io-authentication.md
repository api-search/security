---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chessdrive-io-balance-api-openapi.yml
  format: yaml
  label: ChessDrive Balance API
  slug: chessdrive-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-balance-api-openapi.yml
- filename: chessdrive-io-embed-api-openapi.yml
  format: yaml
  label: ChessDrive Embed API
  slug: chessdrive-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-embed-api-openapi.yml
- filename: chessdrive-io-engine-api-openapi.yml
  format: yaml
  label: ChessDrive Engine API
  slug: chessdrive-io-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-engine-api-openapi.yml
- filename: chessdrive-io-generate-api-openapi.yml
  format: yaml
  label: ChessDrive Generate API
  slug: chessdrive-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-generate-api-openapi.yml
- filename: chessdrive-io-models-api-openapi.yml
  format: yaml
  label: ChessDrive Models API
  slug: chessdrive-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-models-api-openapi.yml
- filename: chessdrive-io-search-api-openapi.yml
  format: yaml
  label: ChessDrive Search API
  slug: chessdrive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-search-api-openapi.yml
- filename: chessdrive-io-study-keys-api-openapi.yml
  format: yaml
  label: ChessDrive Study keys API
  slug: chessdrive-io-study-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-study-keys-api-openapi.yml
- filename: chessdrive-io-usage-api-openapi.yml
  format: yaml
  label: ChessDrive Usage API
  slug: chessdrive-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-usage-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ChessDrive Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChessDrive secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ChessDrive
provider_slug: chessdrive-io
scheme_count: 1
schemes:
- description: '`Authorization: Bearer ck_…`. Keys are `ck_` + 43 base62 characters + a 6-character base62 CRC32

    checksum. Shown once at creation. Server-side use only.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/chessdrive-io-openapi.yml
  type: http
slug: chessdrive-io-authentication
source_filename: chessdrive-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://chessdrive.io/docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer ck_…`. Keys are `ck_` + 43 base62 characters + a 6-character base62 CRC32\n\n    checksum. Shown once at creation. Server-side use only.'\n  sources:\n  - openapi/chessdrive-io-openapi.yml\ndocs: https://chessdrive.io/docs/authentication\nkey_format: A key starts with `ck_`, then 43 random characters and a 6-character checksum.\nserver_side_only: true\nadditional_credentials:\n- name: Study key\n  description: A key for one Study page; calls only Engine and Generate, up to $1 a day, and expires after 7 days.\n    Made with POST /v1/study_keys (createStudyKey).\n  docs: https://chessdrive.io/docs/authentication\n- name: Connector OAuth sign-in\n  description: The hosted MCP Connector at https://api.chessdrive.io/mcp is signed in to through the browser (OAuth;\n\
  \    protected-resource metadata lists authorization server https://api.chessdrive.io and scopes_supported offline_access);\n    it also accepts an API key as a bearer token.\n  docs: https://chessdrive.io/docs/mcp\n  evidence: https://api.chessdrive.io/.well-known/oauth-protected-resource (200)\nrefusals:\n- status: 401\n  code: missing_api_key\n- status: 401\n  code: invalid_api_key\n- status: 401\n  code: revoked_api_key\n- status: 401\n  code: expired_api_key\n- status: 401\n  code: disabled_api_key\n- status: 403\n  code: key_not_allowed\n- status: 403\n  code: account_suspended\n"
source_yaml_url: https://artifacts.apis.io/chessdrive-io/authentication/chessdrive-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Chess
- Artificial Intelligence
- LLM
- Embeddings
- Game Analysis
- MCP
- Developer Tools
---
