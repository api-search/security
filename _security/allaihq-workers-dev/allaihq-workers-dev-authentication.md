---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: allaihq-workers-dev-calculators-api-openapi.yml
  format: yaml
  label: All AI LLC Data API Calculators API
  slug: allaihq-workers-dev-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allaihq-workers-dev/openapi/allaihq-workers-dev-calculators-api-openapi.yml
- filename: allaihq-workers-dev-documents-api-openapi.yml
  format: yaml
  label: All AI LLC Data API Documents API
  slug: allaihq-workers-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allaihq-workers-dev/openapi/allaihq-workers-dev-documents-api-openapi.yml
- filename: allaihq-workers-dev-keys-api-openapi.yml
  format: yaml
  label: All AI LLC Data API Keys API
  slug: allaihq-workers-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allaihq-workers-dev/openapi/allaihq-workers-dev-keys-api-openapi.yml
- filename: allaihq-workers-dev-pricing-api-openapi.yml
  format: yaml
  label: All AI LLC Data API Pricing API
  slug: allaihq-workers-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allaihq-workers-dev/openapi/allaihq-workers-dev-pricing-api-openapi.yml
- filename: allaihq-workers-dev-tools-api-openapi.yml
  format: yaml
  label: All AI LLC Data API Tools API
  slug: allaihq-workers-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allaihq-workers-dev/openapi/allaihq-workers-dev-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: All AI LLC Data API Authentication
name_suffix: Authentication
oauth_flows: []
overview: All AI LLC Data API secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: All AI LLC Data API
provider_slug: allaihq-workers-dev
scheme_count: 2
schemes:
- description: API key (ak_live_...) issued after a one-time credit-pack purchase.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/allaihq-workers-dev-openapi.json
  type: http
- description: Same ak_live_... key as a header.
  in: header
  name: apiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/allaihq-workers-dev-openapi.json
  type: apiKey
slug: allaihq-workers-dev-authentication
source_filename: allaihq-workers-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/allaihq-workers-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key (ak_live_...) issued after a one-time credit-pack purchase.\n  sources:\n  - openapi/allaihq-workers-dev-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Same ak_live_... key as a header.\n  sources:\n  - openapi/allaihq-workers-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/allaihq-workers-dev/authentication/allaihq-workers-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Data API
- Developer Tools
- Agent Tools
---
