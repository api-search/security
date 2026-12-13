---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zinvyl-com-agent-machine-payment-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Machine Payment API
  slug: zinvyl-com-agent-machine-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-machine-payment-api-openapi.yml
- filename: zinvyl-com-agent-payment-route-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Payment Route API
  slug: zinvyl-com-agent-payment-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-payment-route-api-openapi.yml
- filename: zinvyl-com-network-api-openapi.yml
  format: yaml
  label: Zinvyl Network API
  slug: zinvyl-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-network-api-openapi.yml
- filename: zinvyl-com-order-acceptance-api-openapi.yml
  format: yaml
  label: Zinvyl Order Acceptance API
  slug: zinvyl-com-order-acceptance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-acceptance-api-openapi.yml
- filename: zinvyl-com-order-file-api-openapi.yml
  format: yaml
  label: Zinvyl Order File API
  slug: zinvyl-com-order-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-file-api-openapi.yml
- filename: zinvyl-com-order-files-api-openapi.yml
  format: yaml
  label: Zinvyl Order Files API
  slug: zinvyl-com-order-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-files-api-openapi.yml
- filename: zinvyl-com-order-status-api-openapi.yml
  format: yaml
  label: Zinvyl Order Status API
  slug: zinvyl-com-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-status-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zinvyl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zinvyl secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zinvyl
provider_slug: zinvyl-com
scheme_count: 1
schemes:
- description: Bearer followed by the one-time scoped Zinvyl order token.
  in: header
  name: orderBearer
  parameter: Authorization
  sources:
  - openapi/zinvyl-com-openapi.json
  type: apiKey
slug: zinvyl-com-authentication
source_filename: zinvyl-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zinvyl-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: orderBearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Bearer followed by the one-time scoped Zinvyl order token.\n  sources:\n  - openapi/zinvyl-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zinvyl-com/authentication/zinvyl-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Venture Building
- Business Systems
- Marketplace
- Workflows
- Innovation
---
