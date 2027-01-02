---
anonymous_access: true
api_key_in: []
api_specs:
- filename: neomundi-io-discovery-api-openapi.yml
  format: yaml
  label: NeoMundi Discovery API
  slug: neomundi-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-discovery-api-openapi.yml
- filename: neomundi-io-evidence-api-openapi.yml
  format: yaml
  label: NeoMundi Evidence API
  slug: neomundi-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-evidence-api-openapi.yml
- filename: neomundi-io-exports-api-openapi.yml
  format: yaml
  label: NeoMundi Exports API
  slug: neomundi-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-exports-api-openapi.yml
- filename: neomundi-io-measurement-api-openapi.yml
  format: yaml
  label: NeoMundi Measurement API
  slug: neomundi-io-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-measurement-api-openapi.yml
- filename: neomundi-io-operations-api-openapi.yml
  format: yaml
  label: NeoMundi Operations API
  slug: neomundi-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomundi-io/openapi/neomundi-io-operations-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: NeoMundi Authentication
name_suffix: Authentication
oauth_flows: []
overview: NeoMundi secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: NeoMundi
provider_slug: neomundi-io
scheme_count: 2
schemes:
- applies_to:
  - POST /v1/govern
  - POST /v1/govern/stream
  - POST /v1/rgc/contracts/{request_id}
  header: X-API-Key
  in: header
  name: X-API-Key
  obtain: Self-service key after creating an account and verifying email at https://controltower.neomundi.io/welcome (trial includes 500 free observations).
  type: apiKey
- applies_to:
  - GET /v1/rgc/verify/{request_id}
  - GET /v1/rgc/jwks
  - GET /v1/rgc/schema
  name: none
  note: Public verification of issued evidence needs no key ("Verify this record yourself, no key needed").
  type: none
slug: neomundi-io-authentication
source_filename: neomundi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: NeoMundi authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md\ndocs: https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/API_INTEGRATION_GUIDE.md\nschemes:\n- name: X-API-Key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: [\"POST /v1/govern\", \"POST /v1/govern/stream\", \"POST /v1/rgc/contracts/{request_id}\"]\n  obtain: Self-service key after creating an account and verifying email at https://controltower.neomundi.io/welcome (trial includes 500 free observations).\n- name: none\n  type: none\n  applies_to: [\"GET /v1/rgc/verify/{request_id}\", \"GET /v1/rgc/jwks\", \"GET /v1/rgc/schema\"]\n  note: Public verification of issued evidence needs no key (\"Verify this record yourself, no key needed\").\n"
source_yaml_url: https://artifacts.apis.io/neomundi-io/authentication/neomundi-io-authentication.yml
summary_line: apiKey · header X-API-Key · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Observability
- AI Governance
- LLM Evaluation
- Measurements
- Provenance
---
