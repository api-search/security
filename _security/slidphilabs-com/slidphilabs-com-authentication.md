---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: slidphilabs-com-auth-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Auth API
  slug: slidphilabs-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-auth-api-openapi.yml
- filename: slidphilabs-com-commerce-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Commerce API
  slug: slidphilabs-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-commerce-api-openapi.yml
- filename: slidphilabs-com-compression-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Compression API
  slug: slidphilabs-com-compression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-compression-api-openapi.yml
- filename: slidphilabs-com-discovery-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Discovery API
  slug: slidphilabs-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-discovery-api-openapi.yml
- filename: slidphilabs-com-home-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Home API
  slug: slidphilabs-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-home-api-openapi.yml
- filename: slidphilabs-com-mcp-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. MCP API
  slug: slidphilabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-mcp-api-openapi.yml
- filename: slidphilabs-com-olympiad-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Olympiad API
  slug: slidphilabs-com-olympiad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-olympiad-api-openapi.yml
- filename: slidphilabs-com-toys-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Toys API
  slug: slidphilabs-com-toys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-toys-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Slid Phi Labs, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slid Phi Labs, Inc. secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Slid Phi Labs, Inc.
provider_slug: slidphilabs-com
scheme_count: 1
schemes:
- description: x402 exact USDC payment proof (Solana mainnet or Base)
  in: header
  name: x402Payment
  parameter: X-PAYMENT
  sources:
  - openapi/slidphilabs-com-openapi.yaml
  type: apiKey
slug: slidphilabs-com-authentication
source_filename: slidphilabs-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/slidphilabs-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: X-PAYMENT\n  description: x402 exact USDC payment proof (Solana mainnet or Base)\n  sources:\n  - openapi/slidphilabs-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/slidphilabs-com/authentication/slidphilabs-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Security
- Transparency
- Open Source
- Developer Tools
---
