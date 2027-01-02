---
anonymous_access: false
api_key_in: []
api_specs:
- filename: particle-network-particle-network-enhanced-rpc-api-openapi.yml
  format: yaml
  label: Particle Network Particle Network Enhanced RPC API
  slug: particle-network-particle-network-enhanced-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-network/openapi/particle-network-particle-network-enhanced-rpc-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Particle Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Particle Network secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Particle Network
provider_slug: particle-network
scheme_count: 1
schemes:
- name: basicAuth
  scheme: basic
  sources:
  - openapi/evm-openapi.json
  type: http
slug: particle-network-authentication
source_filename: particle-network-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/evm-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/evm-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/particle-network/authentication/particle-network-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Web3
- Blockchain
- Payments
- SDK
---
