---
anonymous_access: false
api_key_in: []
api_specs:
- filename: infrafabric-io-public-api-openapi.yml
  format: yaml
  label: InfraFabric Public API
  slug: infrafabric-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-public-api-openapi.yml
- filename: infrafabric-io-test-requires-key-api-openapi.yml
  format: yaml
  label: InfraFabric Test, requires key API
  slug: infrafabric-io-test-requires-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-test-requires-key-api-openapi.yml
- filename: infrafabric-io-trace-api-openapi.yml
  format: yaml
  label: InfraFabric Trace API
  slug: infrafabric-io-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-trace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: InfraFabric Authentication
name_suffix: Authentication
oauth_flows: []
overview: InfraFabric secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: InfraFabric
provider_slug: infrafabric-io
scheme_count: 1
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/infrafabric-io-if-trace-private-api-openapi.yml
  - openapi/infrafabric-io-if-trace-sandbox-api-openapi.yml
  type: http
slug: infrafabric-io-authentication
source_filename: infrafabric-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/infrafabric-io-if-trace-private-api-openapi.yml, openapi/infrafabric-io-if-trace-sandbox-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/infrafabric-io-if-trace-private-api-openapi.yml\n  - openapi/infrafabric-io-if-trace-sandbox-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/infrafabric-io/authentication/infrafabric-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Governance
- Verification
- Cryptography
- Post-Quantum Cryptography
- Audit Trails
- MCP
- Agents
---
