---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: satledger-org-agents-api-openapi.yml
  format: yaml
  label: Satledger Agents API
  slug: satledger-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-agents-api-openapi.yml
- filename: satledger-org-commerce-api-openapi.yml
  format: yaml
  label: Satledger Commerce API
  slug: satledger-org-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-commerce-api-openapi.yml
- filename: satledger-org-discovery-api-openapi.yml
  format: yaml
  label: Satledger Discovery API
  slug: satledger-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-discovery-api-openapi.yml
- filename: satledger-org-health-api-openapi.yml
  format: yaml
  label: Satledger Health API
  slug: satledger-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-health-api-openapi.yml
- filename: satledger-org-tenants-api-openapi.yml
  format: yaml
  label: Satledger Tenants API
  slug: satledger-org-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-tenants-api-openapi.yml
- filename: satledger-org-usage-api-openapi.yml
  format: yaml
  label: Satledger Usage API
  slug: satledger-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-usage-api-openapi.yml
- filename: satledger-org-well-known-api-openapi.yml
  format: yaml
  label: Satledger .well Known API
  slug: satledger-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-well-known-api-openapi.yml
- filename: satledger-org-workspace-api-openapi.yml
  format: yaml
  label: Satledger Workspace API
  slug: satledger-org-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-workspace-api-openapi.yml
- filename: satledger-org-x402-api-openapi.yml
  format: yaml
  label: Satledger X402 API
  slug: satledger-org-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satledger-org/openapi/satledger-org-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Satledger Authentication
name_suffix: Authentication
oauth_flows: []
overview: Satledger secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Satledger
provider_slug: satledger-org
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/satledger-org-openapi.json
  type: apiKey
slug: satledger-org-authentication
source_filename: satledger-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/satledger-org-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/satledger-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/satledger-org/authentication/satledger-org-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Ledger
- Usage
- Verification
- Open Source
---
