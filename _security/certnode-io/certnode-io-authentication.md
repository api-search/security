---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: certnode-io-receipts-api-openapi.yml
  format: yaml
  label: CertNode Receipts API
  slug: certnode-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certnode-io/openapi/certnode-io-receipts-api-openapi.yml
- filename: certnode-io-search-api-openapi.yml
  format: yaml
  label: CertNode Search API
  slug: certnode-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certnode-io/openapi/certnode-io-search-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CertNode Authentication
name_suffix: Authentication
oauth_flows: []
overview: CertNode secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CertNode
provider_slug: certnode-io
scheme_count: 3
schemes:
- applies_to: CertNode Receipt API (https://certnode.io/api) and, as an alternative, the AI Provenance API
  description: API key for authentication. Get your key at /dashboard/api-keys
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/certnode-io-openapi.yml
  - https://certnode.io/docs/quickstart
  type: apiKey
- applies_to: https://certnode.io/api/v1/provenance (POST /sign, GET /receipts/export)
  description: 'AI Provenance API: "Pass your API key as a Bearer token in the Authorization header. Alternative: X-Api-Key header."'
  key_prefixes:
    live: cn_live_
    test: cn_test_
  name: BearerApiKey
  scheme: bearer
  sources:
  - https://certnode.io/docs/provenance/api-reference
  type: http
- description: Dashboard-only endpoints (POST /keys, DELETE /keys/{id}, POST /billing) take a Clerk session, not an API key; GET /receipts/export accepts either.
  name: ClerkSession
  sources:
  - https://certnode.io/docs/provenance/api-reference
  type: session
slug: certnode-io-authentication
source_filename: certnode-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://certnode.io/docs/provenance/api-reference\ndocs: https://certnode.io/docs/provenance/api-reference\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for authentication. Get your key at /dashboard/api-keys\n  applies_to: CertNode Receipt API (https://certnode.io/api) and, as an alternative, the AI Provenance API\n  sources:\n  - openapi/certnode-io-openapi.yml\n  - https://certnode.io/docs/quickstart\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: 'AI Provenance API: \"Pass your API key as a Bearer token in the Authorization header. Alternative: X-Api-Key header.\"'\n  key_prefixes:\n    live: cn_live_\n    test: cn_test_\n  applies_to: https://certnode.io/api/v1/provenance (POST /sign, GET /receipts/export)\n  sources:\n  - https://certnode.io/docs/provenance/api-reference\n\
  - name: ClerkSession\n  type: session\n  description: Dashboard-only endpoints (POST /keys, DELETE /keys/{id}, POST /billing) take a Clerk session, not an API key; GET /receipts/export accepts either.\n  sources:\n  - https://certnode.io/docs/provenance/api-reference\nunauthenticated:\n- POST /verify (AI Provenance) — \"Auth: None (public)\"\n- GET /api/v1/verify/{id} — \"Anyone can independently verify your receipt\" (quickstart)\nkey_management: Keys are created in the dashboard; the full key \"shown ONCE — store immediately, won't be returned again\".\n"
source_yaml_url: https://artifacts.apis.io/certnode-io/authentication/certnode-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Cryptography
- Provenance
- Chargebacks
- Payments
- Timestamping
- AI Agents
- Verification
---
