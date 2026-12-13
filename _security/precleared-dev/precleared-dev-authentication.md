---
anonymous_access: false
api_key_in: []
api_specs:
- filename: precleared-dev-agent-api-openapi.yml
  format: yaml
  label: Precleared Agent API
  slug: precleared-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-agent-api-openapi.yml
- filename: precleared-dev-check-api-openapi.yml
  format: yaml
  label: Precleared Check API
  slug: precleared-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-check-api-openapi.yml
- filename: precleared-dev-checkout-api-openapi.yml
  format: yaml
  label: Precleared Checkout API
  slug: precleared-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-checkout-api-openapi.yml
- filename: precleared-dev-gate-api-openapi.yml
  format: yaml
  label: Precleared Gate API
  slug: precleared-dev-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-gate-api-openapi.yml
- filename: precleared-dev-health-api-openapi.yml
  format: yaml
  label: Precleared Health API
  slug: precleared-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-health-api-openapi.yml
- filename: precleared-dev-hooks-api-openapi.yml
  format: yaml
  label: Precleared Hooks API
  slug: precleared-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-hooks-api-openapi.yml
- filename: precleared-dev-key-api-openapi.yml
  format: yaml
  label: Precleared Key API
  slug: precleared-dev-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-key-api-openapi.yml
- filename: precleared-dev-keys-api-openapi.yml
  format: yaml
  label: Precleared Keys API
  slug: precleared-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-keys-api-openapi.yml
- filename: precleared-dev-pay-api-openapi.yml
  format: yaml
  label: Precleared Pay API
  slug: precleared-dev-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-pay-api-openapi.yml
- filename: precleared-dev-public-key-api-openapi.yml
  format: yaml
  label: Precleared Public Key API
  slug: precleared-dev-public-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-public-key-api-openapi.yml
- filename: precleared-dev-receipt-api-openapi.yml
  format: yaml
  label: Precleared Receipt API
  slug: precleared-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-receipt-api-openapi.yml
- filename: precleared-dev-rules-api-openapi.yml
  format: yaml
  label: Precleared Rules API
  slug: precleared-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precleared-dev/openapi/precleared-dev-rules-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Precleared Authentication
name_suffix: Authentication
oauth_flows: []
overview: Precleared secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Precleared
provider_slug: precleared-dev
scheme_count: 1
schemes:
- description: Optional API key, pc_live_...
  name: bearer
  scheme: bearer
  sources:
  - openapi/precleared-dev-openapi.json
  type: http
slug: precleared-dev-authentication
source_filename: precleared-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/precleared-dev-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Optional API key, pc_live_...\n  sources:\n  - openapi/precleared-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/precleared-dev/authentication/precleared-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Compliance
- Email
- Marketing
- Legal
---
