---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: riskrouter-eu-evidence-api-openapi.yml
  format: yaml
  label: RiskRouter Evidence API
  slug: riskrouter-eu-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-evidence-api-openapi.yml
- filename: riskrouter-eu-keys-api-openapi.yml
  format: yaml
  label: RiskRouter Keys API
  slug: riskrouter-eu-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-keys-api-openapi.yml
- filename: riskrouter-eu-ledger-api-openapi.yml
  format: yaml
  label: RiskRouter Ledger API
  slug: riskrouter-eu-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-ledger-api-openapi.yml
- filename: riskrouter-eu-pricing-api-openapi.yml
  format: yaml
  label: RiskRouter Pricing API
  slug: riskrouter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-pricing-api-openapi.yml
- filename: riskrouter-eu-service-api-openapi.yml
  format: yaml
  label: RiskRouter Service API
  slug: riskrouter-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskrouter-eu/openapi/riskrouter-eu-service-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: RiskRouter Authentication
name_suffix: Authentication
oauth_flows: []
overview: RiskRouter secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RiskRouter
provider_slug: riskrouter-eu
scheme_count: 2
schemes:
- description: A RiskRouter API key, e.g. rr_sandbox_…
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/riskrouter-eu-openapi.json
  type: http
- in: header
  name: headerKey
  parameter: X-RiskRouter-Key
  sources:
  - openapi/riskrouter-eu-openapi.json
  type: apiKey
slug: riskrouter-eu-authentication
source_filename: riskrouter-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/riskrouter-eu-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: A RiskRouter API key, e.g. rr_sandbox_…\n  sources:\n  - openapi/riskrouter-eu-openapi.json\n- name: headerKey\n  type: apiKey\n  in: header\n  parameter: X-RiskRouter-Key\n  sources:\n  - openapi/riskrouter-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/riskrouter-eu/authentication/riskrouter-eu-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Tamper-evident
- Compliance
- Finance
- Artificial Intelligence
---
