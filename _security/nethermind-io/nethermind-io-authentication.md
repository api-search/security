---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nethermind-io-scans-api-openapi.yml
  format: yaml
  label: Nethermind Scans API
  slug: nethermind-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nethermind-io/openapi/nethermind-io-scans-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nethermind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nethermind secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nethermind
provider_slug: nethermind-io
scheme_count: 1
schemes:
- description: API key for authenticating scan requests
  in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/nethermind-io-auditagent-openapi.yml
  type: apiKey
slug: nethermind-io-authentication
source_filename: nethermind-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/nethermind-io-auditagent-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for authenticating scan requests\n  sources:\n  - openapi/nethermind-io-auditagent-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nethermind-io/authentication/nethermind-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Ethereum
- Blockchain
- Smart Contracts
- Security
- Auditing
- Artificial Intelligence
- MCP
---
