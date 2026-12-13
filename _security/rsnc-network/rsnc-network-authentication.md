---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rsnc-network-events-api-openapi.yml
  format: yaml
  label: Resonance Events API
  slug: rsnc-network-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-events-api-openapi.yml
- filename: rsnc-network-gas-relayer-api-openapi.yml
  format: yaml
  label: Resonance Gas Relayer API
  slug: rsnc-network-gas-relayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-gas-relayer-api-openapi.yml
- filename: rsnc-network-health-api-openapi.yml
  format: yaml
  label: Resonance Health API
  slug: rsnc-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-health-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Resonance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Resonance secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Resonance
provider_slug: rsnc-network
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Privy access token from Privy SDK
  name: PrivyAuth
  scheme: bearer
  sources:
  - openapi/rsnc-network-openapi.yml
  type: http
slug: rsnc-network-authentication
source_filename: rsnc-network-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/rsnc-network-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: PrivyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Privy access token from Privy SDK\n  sources:\n  - openapi/rsnc-network-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rsnc-network/authentication/rsnc-network-authentication.yml
summary_line: http · 1 scheme
tags:
- LiveOps
- Avatars
- Blockchain
---
