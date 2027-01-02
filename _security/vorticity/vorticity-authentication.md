---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vorticity-addusertodb-api-openapi.yml
  format: yaml
  label: Vorticity Addusertodb API
  slug: vorticity-addusertodb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-addusertodb-api-openapi.yml
- filename: vorticity-api-key-api-openapi.yml
  format: yaml
  label: Vorticity Api Key API
  slug: vorticity-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-api-key-api-openapi.yml
- filename: vorticity-databank-api-openapi.yml
  format: yaml
  label: Vorticity Databank API
  slug: vorticity-databank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-databank-api-openapi.yml
- filename: vorticity-health-api-openapi.yml
  format: yaml
  label: Vorticity Health API
  slug: vorticity-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-health-api-openapi.yml
- filename: vorticity-info-api-openapi.yml
  format: yaml
  label: Vorticity Info API
  slug: vorticity-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-info-api-openapi.yml
- filename: vorticity-margin-api-openapi.yml
  format: yaml
  label: Vorticity Margin API
  slug: vorticity-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-margin-api-openapi.yml
- filename: vorticity-qrcode-api-openapi.yml
  format: yaml
  label: Vorticity Qrcode API
  slug: vorticity-qrcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-qrcode-api-openapi.yml
- filename: vorticity-retrieve-api-openapi.yml
  format: yaml
  label: Vorticity Retrieve API
  slug: vorticity-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-retrieve-api-openapi.yml
- filename: vorticity-stop-api-openapi.yml
  format: yaml
  label: Vorticity Stop API
  slug: vorticity-stop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-stop-api-openapi.yml
- filename: vorticity-stripe-api-openapi.yml
  format: yaml
  label: Vorticity Stripe API
  slug: vorticity-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-stripe-api-openapi.yml
- filename: vorticity-submit-api-openapi.yml
  format: yaml
  label: Vorticity Submit API
  slug: vorticity-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-submit-api-openapi.yml
- filename: vorticity-var-api-openapi.yml
  format: yaml
  label: Vorticity Var API
  slug: vorticity-var-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vorticity/openapi/vorticity-var-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vorticity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vorticity secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vorticity
provider_slug: vorticity
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/vorticity-asclepius-openapi.yml
  - openapi/vorticity-plutus-openapi.yml
  type: apiKey
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/vorticity-plutus-openapi.yml
  type: http
slug: vorticity-authentication
source_filename: vorticity-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://github.com/VORTICITY-INC/asclepius-docs/blob/main/api-reference/introduction.mdx\n- https://github.com/VORTICITY-INC/plutus-docs/blob/main/essentials/step-by-step/create-account.mdx\n- openapi/vorticity-asclepius-openapi.yml\n- openapi/vorticity-plutus-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/vorticity-asclepius-openapi.yml\n  - openapi/vorticity-plutus-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/vorticity-plutus-openapi.yml\ndocs: https://github.com/VORTICITY-INC/asclepius-docs/blob/main/api-reference/introduction.mdx\nonboarding:\n  asclepius: Access to the Asclepius API requires an API key. You can generate and manage your keys within the Asclepius portal.\n  plutus: Contact Vorticity to begin sign-up; after email verification\
  \ and entering a payment method, a second email delivers the generated API\n    key.\n"
source_yaml_url: https://artifacts.apis.io/vorticity/authentication/vorticity-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Scientific Computing
- Semiconductors
- High Performance Computing
- Simulation
- Risk Management
- Molecular Dynamics
- GPU Computing
---
