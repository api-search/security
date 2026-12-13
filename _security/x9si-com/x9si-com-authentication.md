---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: x9si-com-account-api-openapi.yml
  format: yaml
  label: X9 Account API
  slug: x9si-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-account-api-openapi.yml
- filename: x9si-com-daemon-api-openapi.yml
  format: yaml
  label: X9 Daemon API
  slug: x9si-com-daemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-daemon-api-openapi.yml
- filename: x9si-com-host-api-openapi.yml
  format: yaml
  label: X9 Host API
  slug: x9si-com-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-host-api-openapi.yml
- filename: x9si-com-market-api-openapi.yml
  format: yaml
  label: X9 Market API
  slug: x9si-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-market-api-openapi.yml
- filename: x9si-com-meta-api-openapi.yml
  format: yaml
  label: X9 Meta API
  slug: x9si-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-meta-api-openapi.yml
- filename: x9si-com-money-api-openapi.yml
  format: yaml
  label: X9 Money API
  slug: x9si-com-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-money-api-openapi.yml
- filename: x9si-com-renter-api-openapi.yml
  format: yaml
  label: X9 Renter API
  slug: x9si-com-renter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-renter-api-openapi.yml
- filename: x9si-com-web-api-openapi.yml
  format: yaml
  label: X9 Web API
  slug: x9si-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x9si-com/openapi/x9si-com-web-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: X9 Authentication
name_suffix: Authentication
oauth_flows: []
overview: X9 secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: X9
provider_slug: x9si-com
scheme_count: 2
schemes:
- description: x9k_ API key. Owner key from POST /v1/accounts; capped sub keys from POST /v1/keys; short lived session keys from a passkey login (POST /v1/auth/passkeys/login/verify).
  name: apiKey
  scheme: bearer
  sources:
  - openapi/x9si-com-openapi.json
  type: http
- description: Ed25519 signature over METHOD\nPATH\nTS\nsha256(body) with headers X-X9-Proto, X-X9-Machine, X-X9-Ts.
  in: header
  name: machineSignature
  parameter: X-X9-Sig
  sources:
  - openapi/x9si-com-openapi.json
  type: apiKey
slug: x9si-com-authentication
source_filename: x9si-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/x9si-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: x9k_ API key. Owner key from POST /v1/accounts; capped sub keys from POST /v1/keys;\n    short lived session keys from a passkey login (POST /v1/auth/passkeys/login/verify).\n  sources:\n  - openapi/x9si-com-openapi.json\n- name: machineSignature\n  type: apiKey\n  in: header\n  parameter: X-X9-Sig\n  description: Ed25519 signature over METHOD\\nPATH\\nTS\\nsha256(body) with headers X-X9-Proto,\n    X-X9-Machine, X-X9-Ts.\n  sources:\n  - openapi/x9si-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/x9si-com/authentication/x9si-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- GPU Marketplace
- AI Agents
- Billing
- Developer API
---
