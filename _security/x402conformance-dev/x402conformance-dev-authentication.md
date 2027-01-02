---
anonymous_access: false
api_key_in: []
api_specs:
- filename: x402conformance-dev-agent-api-openapi.yml
  format: yaml
  label: x402 Conformance Agent API
  slug: x402conformance-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-agent-api-openapi.yml
- filename: x402conformance-dev-authorize-api-openapi.yml
  format: yaml
  label: x402 Conformance Authorize API
  slug: x402conformance-dev-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-authorize-api-openapi.yml
- filename: x402conformance-dev-check-api-openapi.yml
  format: yaml
  label: x402 Conformance Check API
  slug: x402conformance-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-check-api-openapi.yml
- filename: x402conformance-dev-full-run-api-openapi.yml
  format: yaml
  label: x402 Conformance Full Run API
  slug: x402conformance-dev-full-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-full-run-api-openapi.yml
- filename: x402conformance-dev-healthz-api-openapi.yml
  format: yaml
  label: x402 Conformance Healthz API
  slug: x402conformance-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-healthz-api-openapi.yml
- filename: x402conformance-dev-llms-txt-api-openapi.yml
  format: yaml
  label: x402 Conformance Llms.txt API
  slug: x402conformance-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-llms-txt-api-openapi.yml
- filename: x402conformance-dev-mcp-api-openapi.yml
  format: yaml
  label: x402 Conformance MCP API
  slug: x402conformance-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-mcp-api-openapi.yml
- filename: x402conformance-dev-monitor-api-openapi.yml
  format: yaml
  label: x402 Conformance Monitor API
  slug: x402conformance-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-monitor-api-openapi.yml
- filename: x402conformance-dev-oauth-api-openapi.yml
  format: yaml
  label: x402 Conformance OAuth API
  slug: x402conformance-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-oauth-api-openapi.yml
- filename: x402conformance-dev-openapi-json-api-openapi.yml
  format: yaml
  label: x402 Conformance Openapi.json API
  slug: x402conformance-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-openapi-json-api-openapi.yml
- filename: x402conformance-dev-register-api-openapi.yml
  format: yaml
  label: x402 Conformance Register API
  slug: x402conformance-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-register-api-openapi.yml
- filename: x402conformance-dev-stats-api-openapi.yml
  format: yaml
  label: x402 Conformance Stats API
  slug: x402conformance-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-stats-api-openapi.yml
- filename: x402conformance-dev-token-api-openapi.yml
  format: yaml
  label: x402 Conformance Token API
  slug: x402conformance-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-token-api-openapi.yml
- filename: x402conformance-dev-well-known-api-openapi.yml
  format: yaml
  label: x402 Conformance .well Known API
  slug: x402conformance-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: x402 Conformance Authentication
name_suffix: Authentication
oauth_flows: []
overview: x402 Conformance secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: x402 Conformance
provider_slug: x402conformance-dev
scheme_count: 1
schemes:
- description: The 64 hex characters of the seller's own monitor key
  name: monitorKey
  scheme: bearer
  sources:
  - openapi/x402conformance-dev-openapi.yml
  type: http
slug: x402conformance-dev-authentication
source_filename: x402conformance-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/x402conformance-dev-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: monitorKey\n  type: http\n  scheme: bearer\n  description: The 64 hex characters of the seller's own monitor key\n  sources:\n  - openapi/x402conformance-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/x402conformance-dev/authentication/x402conformance-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Agentic Commerce
- Conformance
- HTTP 402
- MCP
- Open Source
- Payments
- Testing
- x402
---
