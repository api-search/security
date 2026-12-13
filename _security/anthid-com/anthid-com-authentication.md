---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: anthid-com-account-manual-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Manual Controls API
  slug: anthid-com-account-manual-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-manual-controls-api-openapi.yml
- filename: anthid-com-account-risk-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Risk Controls API
  slug: anthid-com-account-risk-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-risk-controls-api-openapi.yml
- filename: anthid-com-account-time-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Time Controls API
  slug: anthid-com-account-time-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-time-controls-api-openapi.yml
- filename: anthid-com-control-evaluation-api-openapi.yml
  format: yaml
  label: anthid-com Control Evaluation API
  slug: anthid-com-control-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-control-evaluation-api-openapi.yml
- filename: anthid-com-effective-controls-api-openapi.yml
  format: yaml
  label: anthid-com Effective Controls API
  slug: anthid-com-effective-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-effective-controls-api-openapi.yml
- filename: anthid-com-organization-controls-api-openapi.yml
  format: yaml
  label: anthid-com Organization Controls API
  slug: anthid-com-organization-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-organization-controls-api-openapi.yml
- filename: anthid-com-symbol-manual-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Manual Controls API
  slug: anthid-com-symbol-manual-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-manual-controls-api-openapi.yml
- filename: anthid-com-symbol-risk-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Risk Controls API
  slug: anthid-com-symbol-risk-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-risk-controls-api-openapi.yml
- filename: anthid-com-symbol-time-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Time Controls API
  slug: anthid-com-symbol-time-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-time-controls-api-openapi.yml
- filename: anthid-com-accounts-api-openapi.yml
  format: yaml
  label: anthid-com Accounts API
  slug: anthid-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-accounts-api-openapi.yml
- filename: anthid-com-billing-api-openapi.yml
  format: yaml
  label: anthid-com Billing API
  slug: anthid-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-billing-api-openapi.yml
- filename: anthid-com-broker-credentials-api-openapi.yml
  format: yaml
  label: anthid-com Broker Credentials API
  slug: anthid-com-broker-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-broker-credentials-api-openapi.yml
- filename: anthid-com-connections-api-openapi.yml
  format: yaml
  label: anthid-com Connections API
  slug: anthid-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-connections-api-openapi.yml
- filename: anthid-com-instruments-api-openapi.yml
  format: yaml
  label: anthid-com Instruments API
  slug: anthid-com-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-instruments-api-openapi.yml
- filename: anthid-com-intents-api-openapi.yml
  format: yaml
  label: anthid-com Intents API
  slug: anthid-com-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-intents-api-openapi.yml
- filename: anthid-com-ledger-api-openapi.yml
  format: yaml
  label: anthid-com Ledger API
  slug: anthid-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-ledger-api-openapi.yml
- filename: anthid-com-organizations-api-openapi.yml
  format: yaml
  label: anthid-com Organizations API
  slug: anthid-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-organizations-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: anthid-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: anthid-com secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: anthid-com
provider_slug: anthid-com
scheme_count: 2
schemes:
- in: header
  name: apiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/controls.json
  type: apiKey
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/controls.json
  type: http
slug: anthid-com-authentication
source_filename: anthid-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-01'\nmethod: derived\nsource: openapi/controls.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/controls.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/controls.json\n"
source_yaml_url: https://artifacts.apis.io/anthid-com/authentication/anthid-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
---
