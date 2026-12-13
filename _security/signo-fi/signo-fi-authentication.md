---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signo-fi-account-api-openapi.yml
  format: yaml
  label: Signo Account API
  slug: signo-fi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-account-api-openapi.yml
- filename: signo-fi-agents-api-openapi.yml
  format: yaml
  label: Signo Agents API
  slug: signo-fi-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-agents-api-openapi.yml
- filename: signo-fi-create-an-agent-api-openapi.yml
  format: yaml
  label: Signo Create an agent API
  slug: signo-fi-create-an-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-create-an-agent-api-openapi.yml
- filename: signo-fi-execution-api-openapi.yml
  format: yaml
  label: Signo Execution API
  slug: signo-fi-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-execution-api-openapi.yml
- filename: signo-fi-partner-surfaces-api-openapi.yml
  format: yaml
  label: Signo Partner surfaces API
  slug: signo-fi-partner-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-partner-surfaces-api-openapi.yml
- filename: signo-fi-planning-api-openapi.yml
  format: yaml
  label: Signo Planning API
  slug: signo-fi-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-planning-api-openapi.yml
- filename: signo-fi-positions-api-openapi.yml
  format: yaml
  label: Signo Positions API
  slug: signo-fi-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-positions-api-openapi.yml
- filename: signo-fi-shield-api-openapi.yml
  format: yaml
  label: Signo Shield API
  slug: signo-fi-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-shield-api-openapi.yml
- filename: signo-fi-telegram-api-openapi.yml
  format: yaml
  label: Signo Telegram API
  slug: signo-fi-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-telegram-api-openapi.yml
- filename: signo-fi-webhook-delivery-api-openapi.yml
  format: yaml
  label: Signo Webhook delivery API
  slug: signo-fi-webhook-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-webhook-delivery-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Signo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Signo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Signo
provider_slug: signo-fi
scheme_count: 1
schemes:
- bearerFormat: sg_...
  description: 'A partner API key, presented as `Authorization: Bearer sg_...`. Keys are

    scoped to a partner tenant with a rate-limit tier and authorize metered

    spend — keep them server-side. Request early-access keys via signo.fi.'
  name: PartnerKey
  scheme: bearer
  sources:
  - openapi/signo-fi-openapi.yaml
  type: http
slug: signo-fi-authentication
source_filename: signo-fi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/signo-fi-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: PartnerKey\n  type: http\n  scheme: bearer\n  bearerFormat: sg_...\n  description: |-\n    A partner API key, presented as `Authorization: Bearer sg_...`. Keys are\n    scoped to a partner tenant with a rate-limit tier and authorize metered\n    spend — keep them server-side. Request early-access keys via signo.fi.\n  sources:\n  - openapi/signo-fi-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/signo-fi/authentication/signo-fi-authentication.yml
summary_line: http · 1 scheme
tags:
- DeFi
- Artificial Intelligence
- Monitoring
- Automation
- Finance
---
