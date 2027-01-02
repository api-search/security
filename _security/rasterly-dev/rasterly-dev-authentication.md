---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rasterly-dev-keys-api-openapi.yml
  format: yaml
  label: Rasterly Keys API
  slug: rasterly-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-keys-api-openapi.yml
- filename: rasterly-dev-provenance-api-openapi.yml
  format: yaml
  label: Rasterly Provenance API
  slug: rasterly-dev-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-provenance-api-openapi.yml
- filename: rasterly-dev-render-api-openapi.yml
  format: yaml
  label: Rasterly Render API
  slug: rasterly-dev-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-render-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rasterly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rasterly secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Rasterly
provider_slug: rasterly-dev
scheme_count: 1
schemes:
- description: Your rasterly API key. Get one at https://rasterly.dev.
  in: header
  key_format_example: sk_live_...
  mcp_env_var: RASTERLY_API_KEY
  name: ApiKeyAuth
  obtain: POST /v1/keys {email} issues a free-tier key on the spot (keyless operation createKey); also via https://rasterly.dev/toolkit#get-key
  parameter: X-Api-Key
  sources:
  - openapi/rasterly-dev-openapi.yml
  type: apiKey
slug: rasterly-dev-authentication
source_filename: rasterly-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.rasterly.dev/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Your rasterly API key. Get one at https://rasterly.dev.\n  sources:\n  - openapi/rasterly-dev-openapi.yml\n  key_format_example: sk_live_...\n  obtain: POST /v1/keys {email} issues a free-tier key on the spot (keyless operation\n    createKey); also via https://rasterly.dev/toolkit#get-key\n  mcp_env_var: RASTERLY_API_KEY\ndocs: https://rasterly.dev/toolkit\nkeyless:\n- operation: verify\n  note: GET /v1/verify is free and keyless\n- operation: GET /v1/render/:id\n  note: signed URL (sig, exp) minted via POST /v1/templates/:id/sign; no key\n- operation: x402\n  note: agents may pay per call in USDC over x402 instead of a key (https://rasterly.dev/toolkit)\n"
source_yaml_url: https://artifacts.apis.io/rasterly-dev/authentication/rasterly-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Screenshots
- PDF Generation
- Web Scraping
- Markdown
- AI Agents
- Web Crawling
- Data Extraction
---
