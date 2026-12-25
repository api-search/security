---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: liquid-compute-custom-index-api-openapi.yml
  format: yaml
  label: Liquid Compute Custom Index API
  slug: liquid-compute-custom-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-custom-index-api-openapi.yml
- filename: liquid-compute-gpu-market-prices-api-openapi.yml
  format: yaml
  label: Liquid Compute GPU Market Prices API
  slug: liquid-compute-gpu-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-gpu-market-prices-api-openapi.yml
- filename: liquid-compute-health-api-openapi.yml
  format: yaml
  label: Liquid Compute Health API
  slug: liquid-compute-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-health-api-openapi.yml
- filename: liquid-compute-private-transactions-api-openapi.yml
  format: yaml
  label: Liquid Compute Private Transactions API
  slug: liquid-compute-private-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-private-transactions-api-openapi.yml
- filename: liquid-compute-reference-series-api-openapi.yml
  format: yaml
  label: Liquid Compute Reference Series API
  slug: liquid-compute-reference-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-reference-series-api-openapi.yml
- filename: liquid-compute-status-api-openapi.yml
  format: yaml
  label: Liquid Compute Status API
  slug: liquid-compute-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-compute/openapi/liquid-compute-status-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Liquid Compute Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liquid Compute secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Liquid Compute
provider_slug: liquid-compute
scheme_count: 2
schemes:
- applies_to: LiquidCompute API (/v1 routes on https://api.liquidcompute.co)
  description: LiquidCompute API key. Use a limited-tier key in the explorer; treat API keys pasted into any web page as exposed.
  docs_text: Send your LiquidCompute API key in the `X-API-Key` header on every `/v1` request. Missing or invalid keys return `401`. A validation-service failure returns `503`; it is never reported as invalid credentials. Create a new LiquidCompute API key during production onboarding.
  env_var_convention: LIQUIDCOMPUTE_API_KEY (used in the OpenAPI quickstart)
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/liquid-compute-openapi.yml
  - https://docs.liquidcompute.com/llms.txt
  type: apiKey
  unauthenticated: GET /health is public and does not require an API key.
- applies_to: Liquid Compute GPU Test MCP Server (https://api.liquidcompute.co/mcp)
  authorization_servers:
  - https://login.liquidcompute.com/
  bearer_methods_supported:
  - header
  description: OAuth 2.1 sign-in with a Liquid Compute account, scope gpu_tests; the MCP server takes no X-API-Key.
  name: GpuTestMcpOAuth
  note: Authorization server recorded from the protected-resource metadata only; per probe-safety rules no authorization/token endpoints were called.
  protected_resource_metadata: https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp
  protected_resource_metadata_status: 200
  scopes:
  - gpu_tests
  sources:
  - https://docs.liquidcompute.com/llms.txt
  - https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp
  type: oauth2
slug: liquid-compute-authentication
source_filename: liquid-compute-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.liquidcompute.com/llms.txt\ndocs: https://docs.liquidcompute.com/\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to: LiquidCompute API (/v1 routes on https://api.liquidcompute.co)\n  description: LiquidCompute API key. Use a limited-tier key in the explorer; treat API keys\n    pasted into any web page as exposed.\n  docs_text: Send your LiquidCompute API key in the `X-API-Key` header on every `/v1` request. Missing or invalid\n    keys return `401`. A validation-service failure returns `503`; it is never reported as invalid credentials.\n    Create a new LiquidCompute API key during production onboarding.\n  unauthenticated: GET /health is public and does not require an API key.\n  env_var_convention: LIQUIDCOMPUTE_API_KEY (used in the OpenAPI quickstart)\n  sources:\n  - openapi/liquid-compute-openapi.yml\n\
  \  - https://docs.liquidcompute.com/llms.txt\n- name: GpuTestMcpOAuth\n  type: oauth2\n  applies_to: Liquid Compute GPU Test MCP Server (https://api.liquidcompute.co/mcp)\n  description: OAuth 2.1 sign-in with a Liquid Compute account, scope gpu_tests; the MCP server takes no X-API-Key.\n  protected_resource_metadata: https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp\n  protected_resource_metadata_status: 200\n  authorization_servers:\n  - https://login.liquidcompute.com/\n  scopes:\n  - gpu_tests\n  bearer_methods_supported:\n  - header\n  note: Authorization server recorded from the protected-resource metadata only; per probe-safety rules no\n    authorization/token endpoints were called.\n  sources:\n  - https://docs.liquidcompute.com/llms.txt\n  - https://api.liquidcompute.co/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/liquid-compute/authentication/liquid-compute-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- GPU
- Compute
- Market Data
- Price Indices
- Financial Services
- Derivatives
- AI Infrastructure
---
