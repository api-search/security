---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hpp-io-audit-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Audit API
  slug: hpp-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-audit-api-openapi.yml
- filename: hpp-io-images-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Images API
  slug: hpp-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-images-api-openapi.yml
- filename: hpp-io-limits-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Limits API
  slug: hpp-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-limits-api-openapi.yml
- filename: hpp-io-llm-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Llm API
  slug: hpp-io-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-llm-api-openapi.yml
- filename: hpp-io-logs-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Logs API
  slug: hpp-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-logs-api-openapi.yml
- filename: hpp-io-quota-check-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Quota Check API
  slug: hpp-io-quota-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-quota-check-api-openapi.yml
- filename: hpp-io-usage-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Usage API
  slug: hpp-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-usage-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: HPP (House Party Protocol) Authentication
name_suffix: Authentication
oauth_flows: []
overview: HPP (House Party Protocol) secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HPP (House Party Protocol)
provider_slug: hpp-io
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: apikey
  sources:
  - openapi/hpp-io-router-consumer-api-openapi.yml
  type: apiKey
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/hpp-io-router-consumer-api-openapi.yml
  type: http
slug: hpp-io-authentication
source_filename: hpp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/hpp-io-router-consumer-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: apikey\n  sources:\n  - openapi/hpp-io-router-consumer-api-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/hpp-io-router-consumer-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/hpp-io/authentication/hpp-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Blockchain
- Layer 2
- Payments
- x402
- MCP
- Agents
- Account Abstraction
---
