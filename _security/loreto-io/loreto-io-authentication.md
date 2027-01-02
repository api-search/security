---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: loreto-io-admin-api-openapi.yml
  format: yaml
  label: Loreto Admin API
  slug: loreto-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-admin-api-openapi.yml
- filename: loreto-io-developer-portal-api-openapi.yml
  format: yaml
  label: Loreto Developer Portal API
  slug: loreto-io-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-developer-portal-api-openapi.yml
- filename: loreto-io-discovery-api-openapi.yml
  format: yaml
  label: Loreto Discovery API
  slug: loreto-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-discovery-api-openapi.yml
- filename: loreto-io-guide-api-openapi.yml
  format: yaml
  label: Loreto Guide API
  slug: loreto-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-guide-api-openapi.yml
- filename: loreto-io-harness-x402-api-openapi.yml
  format: yaml
  label: Loreto Harness X402 API
  slug: loreto-io-harness-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-harness-x402-api-openapi.yml
- filename: loreto-io-magazine-api-openapi.yml
  format: yaml
  label: Loreto Magazine API
  slug: loreto-io-magazine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-magazine-api-openapi.yml
- filename: loreto-io-manifest-api-openapi.yml
  format: yaml
  label: Loreto Manifest API
  slug: loreto-io-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-manifest-api-openapi.yml
- filename: loreto-io-restaurants-api-openapi.yml
  format: yaml
  label: Loreto Restaurants API
  slug: loreto-io-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-restaurants-api-openapi.yml
- filename: loreto-io-scripts-api-openapi.yml
  format: yaml
  label: Loreto Scripts API
  slug: loreto-io-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-scripts-api-openapi.yml
- filename: loreto-io-skills-api-openapi.yml
  format: yaml
  label: Loreto Skills API
  slug: loreto-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-skills-api-openapi.yml
- filename: loreto-io-tracking-api-openapi.yml
  format: yaml
  label: Loreto Tracking API
  slug: loreto-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-tracking-api-openapi.yml
- filename: loreto-io-webhooks-api-openapi.yml
  format: yaml
  label: Loreto Webhooks API
  slug: loreto-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-webhooks-api-openapi.yml
- filename: loreto-io-x402-demo-api-openapi.yml
  format: yaml
  label: Loreto X402 Demo API
  slug: loreto-io-x402-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-x402-demo-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Loreto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Loreto secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Loreto
provider_slug: loreto-io
scheme_count: 1
schemes:
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/loreto-io-skills-generator-openapi.yml
  type: apiKey
slug: loreto-io-authentication
source_filename: loreto-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/loreto-io-skills-generator-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/loreto-io-skills-generator-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/loreto-io/authentication/loreto-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Agent Skills
- AI Coding Agents
- Claude Code
- MCP
- x402
- Developer Tools
- Restaurant
- Africa
---
