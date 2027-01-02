---
anonymous_access: false
api_key_in: []
api_specs:
- filename: figment-so-account-api-openapi.yml
  format: yaml
  label: Figment Account API
  slug: figment-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-account-api-openapi.yml
- filename: figment-so-accounts-api-openapi.yml
  format: yaml
  label: Figment Accounts API
  slug: figment-so-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-accounts-api-openapi.yml
- filename: figment-so-credit-api-openapi.yml
  format: yaml
  label: Figment Credit API
  slug: figment-so-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-credit-api-openapi.yml
- filename: figment-so-feedback-api-openapi.yml
  format: yaml
  label: Figment Feedback API
  slug: figment-so-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-feedback-api-openapi.yml
- filename: figment-so-macs-api-openapi.yml
  format: yaml
  label: Figment Macs API
  slug: figment-so-macs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-macs-api-openapi.yml
- filename: figment-so-offer-api-openapi.yml
  format: yaml
  label: Figment Offer API
  slug: figment-so-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-offer-api-openapi.yml
- filename: figment-so-ssh-keys-api-openapi.yml
  format: yaml
  label: Figment Ssh Keys API
  slug: figment-so-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figment-so/openapi/figment-so-ssh-keys-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Figment Authentication
name_suffix: Authentication
oauth_flows: []
overview: Figment secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Figment
provider_slug: figment-so
scheme_count: 1
schemes:
- description: The api_key from POST /accounts.
  name: agentKey
  scheme: bearer
  sources:
  - openapi/figment-so-openapi.json
  type: http
slug: figment-so-authentication
source_filename: figment-so-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/figment-so-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  description: The api_key from POST /accounts.\n  sources:\n  - openapi/figment-so-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/figment-so/authentication/figment-so-authentication.yml
summary_line: http · 1 scheme
tags:
- Cloud
- macOS
- Virtual Machines
- iOS CI
- AI Agents
---
