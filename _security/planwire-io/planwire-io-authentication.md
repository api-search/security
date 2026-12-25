---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: planwire-io-account-api-openapi.yml
  format: yaml
  label: PlanWire Account API
  slug: planwire-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-account-api-openapi.yml
- filename: planwire-io-applications-api-openapi.yml
  format: yaml
  label: PlanWire Applications API
  slug: planwire-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-applications-api-openapi.yml
- filename: planwire-io-councils-api-openapi.yml
  format: yaml
  label: PlanWire Councils API
  slug: planwire-io-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-councils-api-openapi.yml
- filename: planwire-io-system-api-openapi.yml
  format: yaml
  label: PlanWire System API
  slug: planwire-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-system-api-openapi.yml
- filename: planwire-io-webhooks-api-openapi.yml
  format: yaml
  label: PlanWire Webhooks API
  slug: planwire-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PlanWire Authentication
name_suffix: Authentication
oauth_flows: []
overview: PlanWire secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PlanWire
provider_slug: planwire-io
scheme_count: 2
schemes:
- description: API key passed in the X-API-Key header. Docs say "Keep your API key on your server."
  in: header
  key_format_example: pw_live_a1b2c3d4e5f6...
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/planwire-io-openapi.yml
  - https://planwire.io/docs
  type: apiKey
- description: 'Docs: "Pass your API key in the X-API-Key header. You can also use Authorization: Bearer YOUR_KEY." Not declared in the OpenAPI securitySchemes.'
  name: BearerAlternative
  scheme: bearer
  sources:
  - https://planwire.io/docs
  type: http
slug: planwire-io-authentication
source_filename: planwire-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://planwire.io/docs\ndocs: https://planwire.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  key_format_example: pw_live_a1b2c3d4e5f6...\n  description: API key passed in the X-API-Key header. Docs say \"Keep your API key on your server.\"\n  sources:\n  - openapi/planwire-io-openapi.yml\n  - https://planwire.io/docs\n- name: BearerAlternative\n  type: http\n  scheme: bearer\n  description: 'Docs: \"Pass your API key in the X-API-Key header. You can also use Authorization: Bearer YOUR_KEY.\" Not declared in the OpenAPI securitySchemes.'\n  sources:\n  - https://planwire.io/docs\nkey_rotation:\n  operation: POST /v1/account/rotate-key\n  note: Present in the OpenAPI (no operationId). Read from the contract only; not called.\nmcp:\n  env_var: PLANWIRE_API_KEY\n  source: https://planwire.io/mcp\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/planwire-io/authentication/planwire-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Planning Data
- Property Data
- PropTech
- United Kingdom
- Local Government
- Webhooks
- Real Estate
---
